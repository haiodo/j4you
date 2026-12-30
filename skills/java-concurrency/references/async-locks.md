# Java Concurrency - CompletableFuture, Locks and Context

Examples 3, 6-9 and the version-gate proof. Executors, queues and the bug -> fix table: `executors.md`. Rules: `../SKILL.md`.

Compiled with `javac --release N -Xlint:all` on JDK 26 (N as labeled); each block is a complete file.

## 3. CompletableFuture: explicit executor, timeouts, handle/exceptionally

### 3a. Composing two calls with a deadline

`supplyAsync(fn)` without an executor runs on `commonPool()`, starving parallel streams. Both stages get `ioPool`; one `orTimeout` cancels both inputs when it fires.

```java
import java.io.IOException;
import java.io.UncheckedIOException;
import java.time.Duration;
import java.util.Optional;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.CancellationException;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

final class ProfileService implements AutoCloseable {
    record User(String id, String name) {}
    record Orders(String userId, int count) {}
    record Profile(User user, Orders orders) {}

    interface UserClient { User fetch(String userId) throws IOException, InterruptedException; }
    interface OrdersClient { Orders fetch(String userId) throws IOException, InterruptedException; }

    @FunctionalInterface
    interface IoCall<T> { T call() throws IOException, InterruptedException; }

    private static final System.Logger LOG = System.getLogger(ProfileService.class.getName());

    private final UserClient users;
    private final OrdersClient orders;
    // Bounded queue + default AbortPolicy: a full queue rejects new work instead of growing without limit.
    private final ThreadPoolExecutor ioPool = new ThreadPoolExecutor(
            8, 8, 0L, TimeUnit.MILLISECONDS,
            new ArrayBlockingQueue<>(100),
            runnable -> new Thread(runnable, "profile-io"));

    ProfileService(UserClient users, OrdersClient orders) {
        this.users = users;
        this.orders = orders;
    }

    // Checked I/O inside a CompletableFuture stage: wrap once, keep interruption visible.
    private static <T> T await(IoCall<T> call) {
        try {
            return call.call();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CancellationException("interrupted while calling downstream");
        }
    }

    CompletableFuture<Profile> profile(String userId, Duration timeout) {
        CompletableFuture<User> user =
                CompletableFuture.supplyAsync(() -> await(() -> users.fetch(userId)), ioPool);
        CompletableFuture<Orders> ordersFuture =
                CompletableFuture.supplyAsync(() -> await(() -> orders.fetch(userId)), ioPool);
        CompletableFuture<Profile> combined = user.thenCombine(ordersFuture, Profile::new)
                .orTimeout(timeout.toMillis(), TimeUnit.MILLISECONDS);
        // orTimeout does not stop the supplier tasks: cancel them so a queued one never starts.
        // cancel(true) on a CompletableFuture does NOT interrupt a running supplier; its client timeout does.
        combined.whenComplete((profile, failure) -> {
            if (failure != null) {
                user.cancel(true);
                ordersFuture.cancel(true);
            }
        });
        return combined;
    }

    // exceptionally: runs only on failure and maps it to a fallback value.
    CompletableFuture<String> displayName(String userId, Duration timeout) {
        return profile(userId, timeout)
                .thenApply(profile -> profile.user().name())
                .exceptionally(failure -> {
                    LOG.log(System.Logger.Level.WARNING, "name lookup failed for " + userId, unwrap(failure));
                    return "unknown";
                });
    }

    // handle: runs on both outcomes; log the failure before returning empty.
    CompletableFuture<Optional<Profile>> findProfile(String userId, Duration timeout) {
        return profile(userId, timeout)
                .handle((profile, failure) -> {
                    if (failure != null) {
                        LOG.log(System.Logger.Level.WARNING, "profile lookup failed for " + userId, unwrap(failure));
                        return Optional.empty();
                    }
                    return Optional.of(profile);
                });
    }

    static Throwable unwrap(Throwable failure) {
        Throwable cause = failure;
        while ((cause instanceof CompletionException || cause instanceof UncheckedIOException)
                && cause.getCause() != null) {
            cause = cause.getCause();
        }
        return cause;
    }

    @Override public void close() {
        ioPool.shutdownNow();
        try {
            if (!ioPool.awaitTermination(5, TimeUnit.SECONDS)) {
                LOG.log(System.Logger.Level.WARNING, "profile calls still running at shutdown");
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

Notes:
- `orTimeout` does not stop suppliers. `CompletableFuture.cancel(true)` ignores `mayInterruptIfRunning`: it completes with `CancellationException`, keeps a running supplier on its thread, and skips only a queued task; client timeouts bound running calls. Real interruption: `ExecutorService.submit` + `Future.cancel(true)`. `whenComplete` cancels `user`/`ordersFuture`.
- `supplyAsync` errors arrive wrapped in `CompletionException`; `cancel` gives plain `CancellationException`: unwrap first. `handle` sees `(value, failure)`.
- `join()` on a cancelled future throws `CancellationException` with no cause; a full `ioPool` queue throws `RejectedExecutionException` from `supplyAsync`.

### 3b. Fan-out with allOf: per-call exceptionally, one deadline, cancel stragglers

`allOf` completes only after ALL futures finish; it reports failure then, never cancels others. Per-call `exceptionally` makes it complete normally; one `get(timeout)` is the deadline; stored futures are cancelled when it fires. `cancel` skips queued tasks, never interrupts running ones. Fail-fast needs a separate aggregator.

```java
import java.io.IOException;
import java.io.UncheckedIOException;
import java.time.Duration;
import java.util.List;
import java.util.Objects;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.CancellationException;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

final class QuoteFanOut implements AutoCloseable {
    record Quote(String supplier, long priceCents) {}
    interface Supplier { String name(); Quote quote(String sku) throws IOException, InterruptedException; }

    @FunctionalInterface
    interface IoCall<T> { T call() throws IOException, InterruptedException; }

    private static final System.Logger LOG = System.getLogger(QuoteFanOut.class.getName());

    // Bounded queue + default AbortPolicy: a full queue rejects new work instead of growing without limit.
    private final ExecutorService ioPool = new ThreadPoolExecutor(
            8, 8, 0L, TimeUnit.MILLISECONDS,
            new ArrayBlockingQueue<>(100),
            runnable -> new Thread(runnable, "quote-io"));

    private static <T> T await(IoCall<T> call) {
        try {
            return call.call();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CancellationException("interrupted while calling downstream");
        }
    }

    private static Throwable unwrap(Throwable failure) {
        Throwable cause = failure;
        while ((cause instanceof CompletionException || cause instanceof UncheckedIOException)
                && cause.getCause() != null) {
            cause = cause.getCause();
        }
        return cause;
    }

    List<Quote> quotes(List<Supplier> suppliers, String sku, Duration timeout) {
        List<CompletableFuture<Quote>> calls = suppliers.stream()
                .map(supplier -> CompletableFuture.supplyAsync(() -> await(() -> supplier.quote(sku)), ioPool))
                .toList();
        List<CompletableFuture<Quote>> handled = calls.stream()
                .map(call -> call.exceptionally(failure -> {
                    Throwable cause = unwrap(failure);   // supplyAsync stages wrap their error in CompletionException
                    if (!(cause instanceof CancellationException)) {
                        LOG.log(System.Logger.Level.WARNING, "supplier failed for " + sku, cause);
                    }
                    return null;                        // one failed supplier does not fail the fan-out
                }))
                .toList();
        try {
            // allOf completes only after every future finishes; get(timeout) is the single deadline.
            CompletableFuture.allOf(handled.toArray(CompletableFuture<?>[]::new))
                    .get(timeout.toMillis(), TimeUnit.MILLISECONDS);
        } catch (TimeoutException e) {
            // cancel() completes the future and skips a queued task; it does NOT interrupt a running supplier.
            calls.forEach(call -> call.cancel(true));
            LOG.log(System.Logger.Level.WARNING, "quote fan-out timed out for " + sku);
        } catch (ExecutionException e) {
            LOG.log(System.Logger.Level.WARNING, "quote fan-out failed for " + sku, e.getCause());
        } catch (InterruptedException e) {
            calls.forEach(call -> call.cancel(true));
            Thread.currentThread().interrupt();
            return List.of();
        }
        return handled.stream()
                .map(CompletableFuture::join)          // already done: null for a failed or cancelled supplier
                .filter(Objects::nonNull)
                .toList();
    }

    @Override public void close() {
        ioPool.shutdownNow();
        try {
            if (!ioPool.awaitTermination(5, TimeUnit.SECONDS)) {
                LOG.log(System.Logger.Level.WARNING, "quote calls still running at shutdown");
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

Notes:
- Cancel raw `calls`, not `handled`: cancelling a dependent does not cancel its upstream. `cancel(true)` never interrupts a running supplier; a queued task never starts; client timeouts stay the bound.
- Unwrap `failure` first: `supplyAsync` wraps errors in `CompletionException`, `cancel` gives plain `CancellationException`; else cancelled calls log as failures.
- `allOf` waits for all; with `exceptionally` returning null, `handled` never fails. `join()` returns null for skipped suppliers. `anyOf`: first completed, even exceptionally, no cancellation.

## 6. Atomic cache and lazy holder

`computeIfAbsent` for cheap loads, a `CompletableFuture` map for slow loads, holder idiom, double-checked locking with `volatile`.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;

final class AtomicCache {
    // 1) Cheap, side-effect-free load: computeIfAbsent is atomic and runs the mapping function at most once.
    //    The mapping function must not block, take locks or touch the same map: other keys in the bin wait for it.
    private final ConcurrentHashMap<String, Integer> portByService = new ConcurrentHashMap<>();

    int port(String service) {
        return portByService.computeIfAbsent(service, AtomicCache::readPort);
    }

    private static int readPort(String service) {
        return service.hashCode() & 0xFFFF;         // stands in for a cheap lookup
    }

    // 2) Slow load: cache the future, not the value. The slow call runs outside the map lock and only once.
    private final ConcurrentHashMap<String, CompletableFuture<String>> blobs = new ConcurrentHashMap<>();

    CompletableFuture<String> blob(String key) {
        CompletableFuture<String> created = new CompletableFuture<>();
        CompletableFuture<String> existing = blobs.putIfAbsent(key, created);
        if (existing != null) return existing;
        try {
            created.complete(loadSlowly(key));
        } catch (RuntimeException | Error e) {
            blobs.remove(key, created);             // remove first: no waiter can observe a failure that is still cached
            created.completeExceptionally(e);
            if (e instanceof Error) throw (Error) e; // Errors (OOM, StackOverflow) propagate to the caller
        }
        return created;
    }

    private static String loadSlowly(String key) {
        return key;                                 // stands in for a blocking call
    }

    // 3) Static lazy singleton: holder-class idiom, no lock on the hot path, initialized once by the JVM.
    private static final class ConfigHolder {
        static final Config INSTANCE = Config.load();
    }

    static Config config() {
        return ConfigHolder.INSTANCE;
    }

    // 4) Instance lazy field: double-checked locking is only correct with a volatile field.
    private volatile Expensive expensive;

    Expensive expensive() {
        Expensive value = expensive;
        if (value == null) {
            synchronized (this) {
                value = expensive;
                if (value == null) {
                    value = new Expensive();
                    expensive = value;
                }
            }
        }
        return value;
    }

    static final class Config {
        static Config load() { return new Config(); }
    }

    static final class Expensive {}
}
```

Notes:
- `blob()` removes the entry before `completeExceptionally`, so no waiter retries a cached failure; it rethrows `Error` (not swallowed, no stuck entry) and wraps checked exceptions.
- `computeIfAbsent` holds the bin lock while mapping: no slow calls, no map re-entry (`IllegalStateException: Recursive update`), no other locks. BAD: `containsKey` + `put`.
- `StableValue` (25) / `LazyConstant` (26+) are preview; use holder idiom or `computeIfAbsent`.

## 7. ReentrantLock: tryLock with a deadline, lock order, alien calls outside

Timed withdraw, timed transfer in a total lock order, listener notified after unlock.

```java
import java.time.Duration;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.locks.ReentrantLock;

final class LockedAccount {
    private static final System.Logger LOG = System.getLogger(LockedAccount.class.getName());
    private static final AtomicLong NEXT_ORDER = new AtomicLong();

    private final ReentrantLock lock = new ReentrantLock();
    private final long id;
    private final long order = NEXT_ORDER.incrementAndGet();   // unique tie-breaker for accounts with equal ids
    private volatile Runnable listener = () -> { };
    private long balanceCents;

    LockedAccount(long id, long balanceCents) {
        this.id = id;
        this.balanceCents = balanceCents;
    }

    boolean withdraw(long amountCents, Duration timeout) throws InterruptedException {
        if (amountCents <= 0) throw new IllegalArgumentException("amountCents must be positive");
        if (!lock.tryLock(timeout.toMillis(), TimeUnit.MILLISECONDS)) {
            return false;                           // lock not acquired: never unlock on this path
        }
        boolean changed;
        try {
            changed = balanceCents >= amountCents;
            if (changed) balanceCents -= amountCents;
        } finally {
            lock.unlock();                          // same path that acquired the lock releases it
        }
        if (changed) {
            try {
                listener.run();                     // alien code runs after unlock
            } catch (RuntimeException e) {
                LOG.log(System.Logger.Level.WARNING, "balance listener failed", e);
            }
        }
        return changed;
    }

    // Two locks: one global order (id, then the per-instance order for equal ids), otherwise a transfer can deadlock.
    static boolean transfer(LockedAccount from, LockedAccount to, long amountCents, Duration timeout)
            throws InterruptedException {
        if (amountCents <= 0) throw new IllegalArgumentException("amountCents must be positive");
        LockedAccount first = firstOf(from, to);
        LockedAccount second = firstOf(to, from);
        long deadline = System.nanoTime() + timeout.toNanos();
        if (!first.lock.tryLock(timeout.toNanos(), TimeUnit.NANOSECONDS)) return false;
        try {
            long remaining = deadline - System.nanoTime();
            if (remaining <= 0) return false;       // deadline passed; tryLock(<= 0) would still take a free lock
            if (!second.lock.tryLock(remaining, TimeUnit.NANOSECONDS)) return false;
            try {
                if (from.balanceCents < amountCents) return false;
                from.balanceCents -= amountCents;
                to.balanceCents += amountCents;
                return true;
            } finally {
                second.lock.unlock();
            }
        } finally {
            first.lock.unlock();
        }
    }

    private static LockedAccount firstOf(LockedAccount left, LockedAccount right) {
        if (left.id != right.id) return left.id < right.id ? left : right;
        return left.order <= right.order ? left : right;
    }

    void onChanged(Runnable next) {
        listener = next;
    }
}
```

Notes:
- BAD: `unlock()` not in `finally`; `unlock()` after a failed `tryLock()` throws `IllegalMonitorStateException`.
- BAD: blocking inside `synchronized` on a virtual thread pins the carrier on 21-23; fixed in 24 (JEP 491). `ReentrantLock` is safe on 21-23 too; runtime JDK decides.
- `tryLock` tries once without waiting first, so `remaining <= 0` still takes a free lock: keep the explicit check before the second lock.
- `withdraw` and `transfer` reject `amountCents <= 0` before locking; negative amounts would credit `withdraw` or debit `to`.
- Equal ids: `firstOf` orders by `id`, then by unique per-instance `order`; total order, no deadlock.
- `from == to` reenters and moves zero; a timed failure returns false, not an exception.

## 8. Check-then-act and thread-safety review fixes

Each BAD/GOOD pair is a review finding you can paste.

```java
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicInteger;

final class ReviewFixes {
    record User(String id, String email) {}
    record Config(int timeoutMs, List<String> hosts) {
        Config {
            hosts = List.copyOf(hosts);             // immutable snapshot: safe to share without locks
        }
        static Config defaults() { return new Config(1000, List.of()); }
    }

    // BAD: check-then-act. A ConcurrentHashMap does not make two calls atomic.
    // if (!users.containsKey(id)) users.put(id, user);

    private final ConcurrentHashMap<String, User> users = new ConcurrentHashMap<>();

    // GOOD: putIfAbsent returns null only for the thread that inserted.
    boolean register(String id, User user) {
        return users.putIfAbsent(id, user) == null;
    }

    // GOOD: computeIfAbsent when the mapping is cheap and has no side effects.
    User registerOrGet(String id, User candidate) {
        return users.computeIfAbsent(id, key -> candidate);
    }

    // BAD: read-check-write on a shared field. if (active < MAX_ACTIVE) active++;
    private static final int MAX_ACTIVE = 8;
    private final AtomicInteger active = new AtomicInteger();

    // GOOD: compareAndSet loop; updateAndGet alone cannot tell whether the cap was reached.
    boolean tryAcquireSlot() {
        while (true) {
            int current = active.get();
            if (current >= MAX_ACTIVE) return false;
            if (active.compareAndSet(current, current + 1)) return true;
        }
    }

    void releaseSlot() {
        active.decrementAndGet();
    }

    // BAD: private boolean running = true; while (running) { ... }  // may loop forever; no visibility guarantee
    private final AtomicBoolean running = new AtomicBoolean(true);

    void stop() {
        running.set(false);
    }

    void runUntilStopped() {
        while (running.get()) {
            work();
        }
    }

    void work() {
        // ...
    }

    // BAD: private Config config = Config.defaults();  // non-volatile: readers may never see reconfigure()
    // GOOD: volatile publishes the new reference; record fields are final, so a Config is never seen half-built.
    private volatile Config config = Config.defaults();

    Config config() {
        return config;
    }

    void reconfigure(Config next) {
        config = next;                              // one volatile write publishes the whole immutable record
    }
}
```

Notes:
- Record components are `final`: no half-built `Config`; `volatile` gives visibility of the new reference.
- Check-then-act also hides in `contains` + `add`, `get(k) == null`, `size() > 0` + `remove(0)`. `if (seen.add(item))` processes once. List each field's guard.

## 9. Context: ThreadLocal (17/21) and ScopedValue (25)

### 9a. ThreadLocal on pooled threads (Java 17+)

```java
final class ThreadLocalRequest {
    record RequestContext(String userId) {}
    interface Handler { void handle(); }

    private static final ThreadLocal<RequestContext> CURRENT = new ThreadLocal<>();

    // GOOD (17/21): every set() on a pooled thread is paired with remove() in finally.
    static void handle(RequestContext context, Handler handler) {
        CURRENT.set(context);
        try {
            handler.handle();
        } finally {
            CURRENT.remove();                       // pooled thread would otherwise reuse the value for the next request
        }
    }

    static RequestContext current() {
        RequestContext context = CURRENT.get();
        if (context == null) throw new IllegalStateException("no request context bound");
        return context;
    }
}
```

- Missing `remove()` leaks the value into the next request; `InheritableThreadLocal` is unreliable with executors. MDC, Spring Security, transaction context still need `ThreadLocal`: propagate explicitly.

### 9b. ScopedValue (Java 25 final)

```java
import java.util.concurrent.ExecutorService;

final class Context25 {
    record RequestContext(String userId) {}
    interface Handler { void handle(); }

    static final ScopedValue<RequestContext> CURRENT_USER = ScopedValue.newInstance();

    // GOOD (25): immutable, lifetime bounded by run/call, automatically unbound afterwards.
    static void handle(RequestContext context, Handler handler) {
        ScopedValue.where(CURRENT_USER, context).run(handler::handle);
    }

    static RequestContext currentUser() {
        if (!CURRENT_USER.isBound()) throw new IllegalStateException("no user bound");
        return CURRENT_USER.get();                  // get() without a binding throws NoSuchElementException
    }

    // Bindings are NOT inherited by executor tasks, only by preview StructuredTaskScope forks.
    static void handleAsync(RequestContext context, ExecutorService executor, Handler handler) {
        executor.submit(() -> {
            // BAD here: currentUser() throws IllegalStateException, the executor thread has no binding.
            ScopedValue.where(CURRENT_USER, context).run(handler::handle);   // rebind inside the task
        });
    }
}
```

- Final in 25 (JEP 506); preview 21-24 (`javac --release 21`: `ScopedValue is a preview API and is disabled by default`). `call` replaces `run` for values or checked exceptions.
- Not inherited by executor tasks (only preview `StructuredTaskScope` forks): rebind inside. Not a drop-in for MDC, SecurityContext or transaction context.

## Version gates: how this was proved

Compiled with JDK 26 `javac` and `-Xlint:all`:

| Snippet | `--release 17` | `--release 21` | `--release 25` |
|---|---|---|---|
| FanOut21 (`executors.md`) | fails: `cannot find symbol ... newVirtualThreadPerTaskExecutor()` | compiles | compiles |
| FanOut17, ProducerConsumer, GracefulShutdown (`executors.md`); ProfileService, QuoteFanOut, AtomicCache, LockedAccount, ReviewFixes, ThreadLocalRequest | compiles | compiles | compiles |
| Context25 | fails: `cannot find symbol ... ScopedValue` | fails: preview API disabled | compiles |

`--release` rejects newer APIs at compile time; pinning is decided by the runtime JDK.

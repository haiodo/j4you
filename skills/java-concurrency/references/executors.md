# Java Concurrency - Executors and Queues

Worked examples 1, 2, 4, 5 and the common bug -> fix table. `CompletableFuture`, caches, locks and context (examples 3, 6-9) and the version-gate proof are in `async-locks.md`; rules and checklist: `../SKILL.md`.

Every snippet below was compiled with `javac --release N -Xlint:all` on JDK 26, with N = 17 or 21 as labeled in the heading. Each example is a complete file. `FanOut21` fails under `--release 17`; the other three compile on 17, 21 and 25.

## Common bug -> fix

| Bug | Fix | Example |
|---|---|---|
| `catch (InterruptedException e) { }` | restore `Thread.currentThread().interrupt()`, then rethrow or translate | SKILL rule 1 |
| Timeout per future in a loop: `for (var f : futures) f.get(2, SECONDS)` | one `invokeAll(calls, timeout, unit)` for the whole batch | 1, 2 |
| `newFixedThreadPool(50)` in a field, never closed | long-lived field + `shutdownNow()` + bounded `awaitTermination` in `close()` | 1, 2, 5 |
| `try (var ex = newVirtualThreadPerTaskExecutor())` around a request | `close()` calls `shutdown()` and waits; it does not interrupt, so bound the caller with a long-lived executor + `invokeAll(timeout)`, or shut down with `shutdownNow()` + bounded await | 1 |
| `newFixedThreadPool` for request load (unbounded queue) | `ThreadPoolExecutor` + bounded `ArrayBlockingQueue` + rejection policy (plus `Semaphore` in 2) | 2, 3a, 3b |
| `if (!map.containsKey(k)) map.put(k, v)` | `computeIfAbsent`, `putIfAbsent`, or a `CompletableFuture` cache | 6 |
| Slow load inside `computeIfAbsent` | cache the `CompletableFuture`, not the value; load outside the map lock | 6 |
| `if (count < MAX) count++` | `compareAndSet` loop or `updateAndGet` | 8 |
| Non-volatile `boolean running` read in a loop | `AtomicBoolean`, or a `volatile` field with an immutable value | 8 |
| Mutable config object shared between threads | immutable `record` snapshot in a `volatile` field | 8 |
| Blocking HTTP/JDBC inside `synchronized` on virtual threads (JDK 21-23) | `ReentrantLock`, I/O outside the lock | 7 |
| `unlock()` not in `finally`, or after a failed `tryLock()` | unlock only on the path that acquired, in `finally` | 7 |
| `lock(from); lock(to)` in a transfer | acquire in one global order (id, then a unique per-instance order), with one deadline; reject `amountCents <= 0` | 7 |
| Listener called while holding a lock | copy state, unlock, then notify | 7 |
| `supplyAsync(() -> blockingCall())` | pass an explicit executor (virtual threads on 21+, bounded pool on 17) | 3a, 3b |
| `CompletableFuture.cancel(true)` to stop a running call | it never interrupts: the future completes with `CancellationException`, the supplier keeps running; use `ExecutorService.submit` + `Future.cancel(true)`, or client timeouts | 3a, 3b |
| `allOf(...)` treated as fail-fast, or `join()` per future with no timeout | `allOf` waits for all; per-call `exceptionally` + one `get(timeout)` + cancel stored futures | 3b |
| `join()`/`get()` caught only as `CompletionException`/`ExecutionException` | a cancelled future throws `CancellationException` directly; handle it separately | 3b, SKILL rule 9 |
| `parallelStream()` over HTTP or JDBC | virtual threads (21+) or bounded pool (17); `parallelStream` is CPU-only | SKILL rule 8 |
| Shared `SimpleDateFormat` | `DateTimeFormatter` (immutable, thread-safe) | SKILL rule 8 |
| `ThreadLocal.set` on a pooled thread without `remove()` | `remove()` in `finally`; `ScopedValue` on 25 | 9 |
| Unbounded `LinkedBlockingQueue` between producer and consumer | bounded `ArrayBlockingQueue`; `put` blocks as backpressure | 4 |
| Poison pill is a sentinel job value (e.g. `"STOP"`) | private sentinel object or sealed task type, compared by identity | 4 |
| Consumer dies on the first bad job, or never stops | catch `RuntimeException` per job; poison pill per consumer or `shutdownNow()` | 4 |
| Periodic task throws once and never runs again | try/catch inside the periodic task | 5 |
| `ScopedValue.get()` inside an executor task | bindings are not inherited; rebind inside the task | 9 |

## 1. Blocking I/O fan-out with virtual threads (Java 21+)

Latency-bound request calling N suppliers with one deadline. The executor is a long-lived field: `ExecutorService.close()` (19+) only calls `shutdown()` and waits for tasks; it never interrupts, so even interrupt-responsive tasks delay it for their full duration. `invokeAll(timeout)` cancels stragglers at the deadline (interrupting them), and `close()` uses `shutdownNow()` plus a bounded `awaitTermination` at application exit.

```java
import java.time.Duration;
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;

final class FanOut21 implements AutoCloseable {
    record Quote(String supplier, long priceCents) {}
    interface Supplier { Quote quote(String sku) throws Exception; }

    private static final System.Logger LOG = System.getLogger(FanOut21.class.getName());

    private final List<Supplier> suppliers;
    private final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor(); // long-lived, shut down once at exit

    FanOut21(List<Supplier> suppliers) { this.suppliers = List.copyOf(suppliers); }

    // One deadline for the whole fan-out; invokeAll interrupts whatever has not finished.
    List<Quote> quotes(String sku, Duration timeout) throws InterruptedException {
        List<Callable<Quote>> calls = suppliers.stream()
                .<Callable<Quote>>map(supplier -> () -> supplier.quote(sku))
                .toList();
        List<Future<Quote>> futures = executor.invokeAll(calls, timeout.toMillis(), TimeUnit.MILLISECONDS);
        return futures.stream()
                .filter(future -> future.state() == Future.State.SUCCESS)   // Future.state(): Java 19+
                .map(Future::resultNow)
                .toList();
    }

    @Override public void close() {
        executor.shutdownNow();                                 // interrupt stragglers; close() alone only shuts down and waits
        try {
            if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
                LOG.log(System.Logger.Level.WARNING, "supplier calls still running at shutdown");
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();                 // AutoCloseable.close() should not throw it
        }
    }
}
```

Notes:
- `quotes()` bounds the caller. Cancelled calls that ignore interrupts keep running; give every client its own connect/read timeout (`HttpClient.newBuilder().connectTimeout(...)`, `HttpRequest.timeout(...)`, JDBC `setQueryTimeout`).
- `quote()` declares `throws Exception`; a real client throwing `IOException` is handled the same way.
- `quotes()` returns only `SUCCESS` futures: failed and cancelled calls are dropped silently. If the caller must see failures, check `future.state() == Future.State.FAILED` and log `future.exceptionNow()`.
- `Executors.newVirtualThreadPerTaskExecutor()` is final in 21 (preview in 19-20, JEP 444). Do not wrap a request in `try (var executor = ...)`: `close()` calls `shutdown()` and waits for every task without interrupting, so it is not a timeout mechanism. Use a long-lived executor + `invokeAll(timeout)` for the caller's deadline, and `shutdownNow()` + bounded `awaitTermination` at shutdown.
- Spring Boot 3.2+: `spring.threads.virtual.enabled=true` gives the same executor to MVC and `@Async` without hand-rolled code.

## 2. Same fan-out on Java 17: bounded platform pool + Semaphore

No virtual threads, no `Future.state()`. Fixed threads plus a bounded queue bound the pool; the `Semaphore` caps concurrent calls to the fragile downstream. `invokeAll` still gives one deadline.

```java
import java.time.Duration;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;
import java.util.concurrent.Semaphore;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

final class FanOut17 implements AutoCloseable {
    record Quote(String supplier, long priceCents) {}
    interface Supplier { Quote quote(String sku) throws Exception; }

    private static final System.Logger LOG = System.getLogger(FanOut17.class.getName());

    private final List<Supplier> suppliers;
    private final Semaphore downstreamPermits;      // caps concurrent calls to the fragile downstream
    private final ThreadPoolExecutor executor;      // fixed platform threads + bounded queue (default AbortPolicy rejects when full)

    FanOut17(List<Supplier> suppliers, int poolSize, int queueCapacity, int maxDownstreamCalls) {
        this.suppliers = List.copyOf(suppliers);
        this.downstreamPermits = new Semaphore(maxDownstreamCalls);
        this.executor = new ThreadPoolExecutor(
                poolSize, poolSize,
                0L, TimeUnit.MILLISECONDS,
                new ArrayBlockingQueue<>(queueCapacity),
                runnable -> new Thread(runnable, "quote-io"));
    }

    // One deadline for the whole fan-out; invokeAll interrupts whatever has not finished.
    List<Quote> quotes(String sku, Duration timeout) throws InterruptedException {
        List<Callable<Quote>> calls = suppliers.stream()
                .<Callable<Quote>>map(supplier -> () -> {
                    downstreamPermits.acquire();
                    try {
                        return supplier.quote(sku);
                    } finally {
                        downstreamPermits.release();
                    }
                })
                .toList();
        List<Future<Quote>> futures = executor.invokeAll(calls, timeout.toMillis(), TimeUnit.MILLISECONDS);
        List<Quote> quotes = new ArrayList<>();
        for (Future<Quote> future : futures) {
            if (future.isCancelled()) continue;
            try {
                quotes.add(future.get());               // invokeAll returned: every task is already done
            } catch (ExecutionException e) {
                LOG.log(System.Logger.Level.WARNING, "supplier failed for " + sku, e.getCause());
            }
        }
        return List.copyOf(quotes);
    }

    @Override public void close() {
        executor.shutdownNow();                         // interrupt stragglers
        try {
            if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
                LOG.log(System.Logger.Level.WARNING, "quote calls still running at shutdown");
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

Notes:
- `invokeAll` returns only when all tasks are done or the timeout elapsed; by then `future.get()` cannot block, it only reports the outcome. `isCancelled()` filters the stragglers; `ExecutionException` carries the supplier failure.
- `quotes()` throws `InterruptedException` and `RejectedExecutionException` (queue full) to the caller. Handle both at the request boundary; do not swallow them.
- Pool size is a capacity decision, not a guess: match it to the downstream's connection pool or CPU count for CPU work. `Semaphore` permits must be less than or equal to what the downstream can take.
- Use a named `ThreadFactory`; unnamed `pool-N-thread-M` names make thread dumps and logs useless.
- `invokeAll` cancels unfinished tasks by interrupting them; a task that ignores interrupts keeps its pool thread, so the client timeouts still decide when the downstream call ends.

## 4. Producer-consumer with BlockingQueue

Bounded queue for backpressure; one poison pill per consumer for a graceful drain; `shutdownNow()` for an abrupt stop. `wait`/`notify` on an `ArrayList` is the BAD version of this.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.function.Consumer;

final class ProducerConsumer implements AutoCloseable {
    private static final System.Logger LOG = System.getLogger(ProducerConsumer.class.getName());
    private static final Object POISON = new Object();   // private sentinel: no job value can collide with it

    private final BlockingQueue<Object> queue = new ArrayBlockingQueue<>(200);
    private final Consumer<String> handler;
    private final int consumerCount;
    private final ExecutorService consumers;

    ProducerConsumer(Consumer<String> handler, int consumerCount) {
        this.handler = handler;
        this.consumerCount = consumerCount;
        this.consumers = Executors.newFixedThreadPool(
                consumerCount, runnable -> new Thread(runnable, "jobs-consumer"));
    }

    void start() {
        for (int worker = 0; worker < consumerCount; worker++) {
            consumers.submit(this::consume);
        }
    }

    // Blocks while the queue is full: that is the backpressure. Bounded queue: no OOM from a fast producer.
    void enqueue(String job) throws InterruptedException {
        queue.put(job);
    }

    // Graceful drain: one poison pill per consumer, queued after every real job.
    void stop() throws InterruptedException {
        for (int worker = 0; worker < consumerCount; worker++) {
            queue.put(POISON);
        }
    }

    private void consume() {
        try {
            while (true) {
                Object item = queue.take();         // shutdownNow() interrupts this wait
                if (item == POISON) return;         // identity, so a job whose text is "STOP" is still a job
                String job = (String) item;         // enqueue() and stop() are the only producers
                try {
                    handler.accept(job);
                } catch (RuntimeException e) {
                    LOG.log(System.Logger.Level.WARNING, "job failed: " + job, e);   // one bad job does not kill the consumer
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();     // close() asked consumers to stop
        }
    }

    @Override public void close() {
        consumers.shutdownNow();                    // interrupt consumers blocked in take() or in an interruptible handler
        try {
            if (!consumers.awaitTermination(5, TimeUnit.SECONDS)) {
                LOG.log(System.Logger.Level.WARNING, "consumers still running after shutdown");
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

Notes:
- If a job can block forever, `take()` blocks too; use `poll(1, SECONDS)` and check the stop flag. On Java 21+ run consumers on virtual threads if their handler does blocking I/O.
- `stop()` blocks when the queue is full; consumers drain it, so it unblocks. Call `stop()` only when no producer will add work after the pills, or consumers may process a pill before later jobs.
- The pill is a private `Object` sentinel compared with `==`. A real job whose text is `"STOP"` (or any other string) is still processed as a job.
- If a handler ignores interrupts, `close()` waits 5s and logs; the thread keeps running. Do not call `close()` from a request thread.

## 5. Graceful shutdown of long-lived executors

Shut down the scheduler first, then drain workers, then interrupt stragglers after a deadline. A shutdown hook runs the same `close()` so Ctrl-C and SIGTERM behave like a test calling `close()`.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

final class GracefulShutdown implements AutoCloseable {
    private static final System.Logger LOG = System.getLogger(GracefulShutdown.class.getName());

    private final ExecutorService workers =
            Executors.newFixedThreadPool(4, namedFactory("worker"));
    private final ScheduledExecutorService scheduler =
            Executors.newSingleThreadScheduledExecutor(namedFactory("scheduler"));

    void start() {
        scheduler.scheduleWithFixedDelay(() -> {
            try {
                refreshCache();
            } catch (RuntimeException e) {
                // A thrown exception silently cancels all future runs of a periodic task.
                LOG.log(System.Logger.Level.WARNING, "cache refresh failed", e);
            }
        }, 0, 30, TimeUnit.SECONDS);

        Runtime.getRuntime().addShutdownHook(new Thread(this::close, "worker-pool-shutdown"));
    }

    void refreshCache() {
        // ...
    }

    private static ThreadFactory namedFactory(String prefix) {
        AtomicInteger sequence = new AtomicInteger();
        return runnable -> {
            Thread thread = new Thread(runnable, prefix + "-" + sequence.incrementAndGet());
            thread.setDaemon(false);
            return thread;
        };
    }

    @Override public void close() {
        scheduler.shutdown();                       // stop scheduling; a running tick may finish
        workers.shutdown();                         // no new tasks; queued tasks still run
        try {
            if (!workers.awaitTermination(10, TimeUnit.SECONDS)) {
                workers.shutdownNow();              // deadline passed: interrupt stragglers
                if (!workers.awaitTermination(5, TimeUnit.SECONDS)) {
                    LOG.log(System.Logger.Level.WARNING, "workers ignored shutdown");
                }
            }
            if (!scheduler.awaitTermination(5, TimeUnit.SECONDS)) {
                scheduler.shutdownNow();
            }
        } catch (InterruptedException e) {
            workers.shutdownNow();
            scheduler.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }
}
```

Notes:
- `shutdown()` drains queued tasks and waits; `shutdownNow()` interrupts running tasks and returns the queued ones. The two-stage pattern gives queued work a chance to finish, then forces stragglers.
- `close()` can be called twice (hook plus try-with-resources): both `shutdown()` calls are idempotent, and `awaitTermination` returns immediately the second time.
- On Java 19+, `try (var workers = Executors.newFixedThreadPool(...))` only calls `shutdown()` and waits without a deadline; it never interrupts, so a stuck task keeps `close()` blocked forever. Keep this pattern when shutdown must be bounded.
- For Spring, `ThreadPoolTaskExecutor.setWaitForTasksToCompleteOnShutdown(true)` + `setAwaitTerminationSeconds(10)` is the equivalent; do not leave the default (immediate shutdown) for workers that write data.

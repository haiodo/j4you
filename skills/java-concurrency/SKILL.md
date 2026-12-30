---
name: java-concurrency
description: Java concurrency for 17/21/25. Use for thread safety, race conditions, deadlocks, virtual threads, CompletableFuture, executor, async, synchronized, locks, @Async - writing, fixing or reviewing shared state.
user-invocable: true
license: MIT
metadata:
  version: "1.0.0"
  sources:
    - Effective Modern Java (emj-SKILL.md, emj-modern-java.md, emj-effective-java.md); decebals/concurrency-review.md, corrected against emj; JEPs 444, 491, 505, 506, 543
---

# Java Concurrency

## Step 0 - Baseline

`pom.xml` (`maven.compiler.release`, `<release>`, `java.version`) or Gradle (`options.release`, toolchain). Release > toolchain. Unknown: assume **17**, state it. Preview needs `--enable-preview`.

| Release | Concurrency API available |
|---|---|
| 17 | No virtual threads (preview 19-20, final 21, JEP 444); `ExecutorService` is `AutoCloseable` only from 19 |
| 19 | `ExecutorService` is `AutoCloseable`; `Future.state()`, `resultNow()`, `exceptionNow()` |
| 21 | Virtual threads: `Executors.newVirtualThreadPerTaskExecutor()`, `Thread.ofVirtual()`; pattern switch, record patterns |
| 24 | `synchronized` stops pinning virtual threads (JEP 491) |
| 25 | `ScopedValue` final (JEP 506); `close()` waits for cancelled `invokeAll` tasks too |
| preview to 27 | `StructuredTaskScope` (final targeted 28), `StableValue`/`LazyConstant`: never without `--enable-preview` |

## Decision table

| Workload | Java 17 | Java 21+ |
|---|---|---|
| CPU-bound | `ForkJoinPool` or fixed pool sized to cores | same |
| Blocking I/O fan-out | bounded pool + `Semaphore`; `invokeAll(calls, timeout, unit)` | `newVirtualThreadPerTaskExecutor()`, one virtual thread per task, NEVER pooled; `Semaphore` for scarce downstream; `invokeAll` deadline |
| One-off async | `CompletableFuture` + explicit executor | same, virtual-thread executor for blocking |
| Delayed/periodic | `ScheduledExecutorService` | same |
| Per-request context | `ThreadLocal`, `remove()` in `finally` | `ScopedValue` 25; `ThreadLocal` 21-24; not inherited by executor tasks |

## Hard rules

### 1. Interrupts

```java
try { Thread.sleep(500); } catch (InterruptedException e) { }   // BAD: flag cleared
try { Thread.sleep(500); } catch (InterruptedException e) {     // GOOD
    Thread.currentThread().interrupt();
    throw new IllegalStateException("interrupted", e);
}
```

MUST declare `throws InterruptedException` or restore the flag and translate. NEVER swallow it.

### 2. Timeouts

```java
for (Future<Price> f : futures) prices.add(f.get(2, TimeUnit.SECONDS));   // BAD: N x 2s
List<Future<Price>> futures = executor.invokeAll(calls, timeout.toMillis(), TimeUnit.MILLISECONDS); // GOOD: one deadline
```

- Other waits take a timeout: `orTimeout`, `completeOnTimeout`, `tryLock`, `poll`, `await`.
- `orTimeout`/`completeOnTimeout` do NOT stop the task; give clients their own read/query timeouts, or cancelled tasks that ignore interrupts keep running.

### 3. Executor lifecycle

```java
ExecutorService pool = Executors.newFixedThreadPool(50);         // BAD: never closed, unbounded queue
executor.shutdownNow();                                          // GOOD: long-lived field, closed at exit
if (!executor.awaitTermination(5, SECONDS)) log.warn("still running");
```

- `close()` (19+) calls `shutdown()` and waits; it does NOT interrupt, so try-with-resources is no timeout (even interrupt-responsive tasks delay it for their full duration). Deadline-bound fan-out: long-lived executor + `invokeAll(timeout)` (executors, 1).
- Stop work now: `shutdownNow()` (interrupts running tasks) + bounded `awaitTermination`; on 17 `ExecutorService` is not `AutoCloseable`. NEVER `newFixedThreadPool`/`newCachedThreadPool` for request load: `ThreadPoolExecutor` + bounded queue + rejection policy.

### 4. Bounded concurrency

- BAD: thread per request; `release()` not in `finally`. GOOD: virtual threads one per task (NEVER pool); cap a fragile downstream: `permits.acquire(); try { return client.call(); } finally { permits.release(); }`
- Platform pool: thread count is the limit; unbounded submission is an OOM bug.

### 5. Check-then-act

```java
if (!cache.containsKey(key)) cache.put(key, load(key));           // BAD: race
if (count < MAX) count++;                                         // BAD: lost updates
cache.computeIfAbsent(key, missingKey -> cheapLoad(missingKey));  // GOOD
map.putIfAbsent(key, value);
if (seen.add(item)) handle(item);
count.updateAndGet(current -> current < MAX ? current + 1 : current);
```

- `ConcurrentHashMap` does NOT make `containsKey` + `put` safe. Mapping functions MUST be short, non-blocking, no map re-entry, no other locks; slow load -> `CompletableFuture` cache (async-locks, 6).

### 6. Visibility

```java
private boolean running = true;                                   // BAD: may never see false
private volatile boolean running = true;                          // GOOD: one writer, many readers
```

- Shared state MUST be `final`, `volatile`, atomic, lock-guarded, immutable, or in a concurrent collection; `final` is safe only if `this` does not escape.
- Double-checked locking needs `volatile`; prefer holder idiom or `computeIfAbsent`.

### 7. Locks

```java
synchronized (this) { return http.send(request); }                         // BAD: pins carrier on 21-23
lock.lock(); try { return http.send(request); } finally { lock.unlock(); } // GOOD: ReentrantLock, unlock in finally
```

- On runtime JDK 21-23, NEVER block in `synchronized` on a virtual thread: use `ReentrantLock` (fixed in 24).
- `unlock()` MUST be in `finally`, only after a successful `lock()`/`tryLock()`.
- NEVER alien code (callbacks, listeners, overridable methods) under a lock: copy, unlock, call out. Two locks: one global order.
- NEVER `Thread.stop`/`suspend`/`resume`: cancel via interruption or a stop flag.

### 8. Collections

| Need | Use | Never |
|---|---|---|
| counter | `AtomicLong`, `LongAdder` | `count++` |
| shared map/cache | `ConcurrentHashMap` + atomic ops | `HashMap`, `Hashtable` |
| producer-consumer | bounded `BlockingQueue` | `ArrayList`, `wait`/`notify` |

`CopyOnWriteArrayList` copies the array on every write: rare writes only. `SimpleDateFormat`, shared `RandomGenerator` are not thread-safe: use `DateTimeFormatter`, `ThreadLocalRandom`. NEVER `parallelStream()` for blocking work: it holds `commonPool()` (cores - 1 threads).

### 9. CompletableFuture

- `supplyAsync`/`runAsync` without an executor use `commonPool()`: pass one for blocking work.
- `exceptionally` recovers on failure only; `handle` sees both; `whenComplete` observes; `thenApply` skips on failure. Unhandled errors stay silent until `join()`/`get()`.
- `join()` throws `CompletionException`, `get()` `ExecutionException`; unwrap with `getCause()`. A cancelled future throws `CancellationException` directly (no cause): handle it separately.
- `allOf` waits for ALL futures, then reports the first failure; it does NOT cancel the rest.
- `orTimeout`/`completeOnTimeout` do not stop the task.

### 10. Virtual threads (21+)

- For blocking tasks; no gain on CPU. NEVER pool; NEVER cache expensive objects in `ThreadLocal`.
- Daemon threads: keep a platform thread waiting, or results are lost at JVM exit.
- MDC, SecurityContext, transaction context stay `ThreadLocal`s: NOT inherited by executor tasks; propagate explicitly.

### 11. Context

- `ThreadLocal` (17/21): every `set()` on a pooled thread MUST have `remove()` in `finally`, or the value leaks into the next request.
- `ScopedValue` (final in 25; preview 21-24): `ScopedValue.where(CURRENT_USER, user).run(service::handle);` immutable, auto-unbound; unbound `get()` throws `NoSuchElementException`.
- NOT inherited by executor tasks, including virtual threads; only preview `StructuredTaskScope` forks inherit it: rebind inside the task. MDC, SecurityContext, transaction context still need `ThreadLocal`.

### 12. Producer-consumer

- Bounded `BlockingQueue`; unbounded = OOM; `poll(n, unit)` when a producer can die. Stop consumers with poison pills or `shutdownNow()`; catch `RuntimeException` in the loop so one bad job does not kill a consumer (executors, 4).

### 13. Scheduling

- `ScheduledExecutorService` with a named `ThreadFactory` (NEVER `Timer`); a periodic task MUST catch exceptions or future runs stop silently.

### 14. Spring @Async

- Needs a configured `TaskExecutor` bean (Boot's default queue is unbounded; or `spring.threads.virtual.enabled=true`); self-calls run synchronously; MUST be public, not final/private.
- `SecurityContext`, MDC, transaction context are not propagated by default: `TaskDecorator` or `DelegatingSecurityContextAsyncTaskExecutor`.

## Review checklist

1. Shared mutable fields `final`, `volatile`, atomic, or under one lock?
2. No `containsKey` + `put`, `if (x < max) x++`, or read-modify-write outside an atomic op?
3. Every `catch (InterruptedException)` rethrows or restores the flag?
4. Every wait has a timeout; one deadline per fan-out, not per future?
5. No blocking `supplyAsync`/`runAsync` on `commonPool()`; explicit executor everywhere?
6. No executor unclosed, per-call try-with-resources as timeout, or unbounded queue for request load?
7. No blocking or alien code under a lock; no blocking in `synchronized` on virtual threads on 21-23; `unlock()` in `finally` after a successful lock; one lock order?
8. No `Thread.stop`/`suspend`/`resume`; collections concurrent or confined; no shared `SimpleDateFormat`/`RandomGenerator`; no blocking `parallelStream()`?
9. `ThreadLocal.set` paired with `remove()`; virtual threads not pooled; scarce downstream capped with `Semaphore`; producer-consumer bounded and awaited?
10. `@Async` public, via proxy, executor configured, context propagated; gates held; clients have their own timeouts?

## References

Load `references/executors.md` (bug -> fix table, fan-out 21+/17, queue, shutdown) and `references/async-locks.md` (`CompletableFuture`, cache, locks, context, version gates).

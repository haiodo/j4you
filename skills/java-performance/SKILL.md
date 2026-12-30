---
name: java-performance
description: 'JVM performance for Java 17, 21, 25 LTS: measure with JMH, JFR, async-profiler, GC logs, heap dumps; pick and tune GC (G1, ZGC, Shenandoah, Parallel, Serial); heap and memory flags in containers; hot-path smells; startup and warmup. Use for "performance", "make it faster", "benchmark", "microbenchmark", "JMH", "GC", "garbage collector", "G1", "ZGC", "Shenandoah", "Parallel GC", "heap", "Xmx", "JVM flags", "profiling", "JFR", "async-profiler", "flamegraph", "allocation", "latency", "throughput", "heap dump", "memory leak", "startup", "startup time", "warmup". Not for concurrency APIs (java-concurrency), build config (java-build-quality), frameworks (java-spring, java-quarkus), native/FFM (java-native).'
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  sources: "OpenJDK JEPs 439, 474, 490, 519, 521, 523, 534, 535; OpenJDK GC Tuning Guide and JMH 1.37 docs; async-profiler 4.6 docs; Java Performance 2nd ed. (Oaks, 2021); verified on Temurin 21 and 26 (Dec 2026)"
---

# Java Performance (17 / 21 / 25 LTS)

Measure, find the bottleneck, change one thing, measure again.

## Core stance

- Measure first: no micro-optimization without profiler or benchmark evidence.
- Define the metric: latency (p50, p99, max), throughput, allocation rate, retained heap/RSS, startup.
- Baseline on the same hardware, JDK, flags, load; one change at a time; keep the benchmark in the repo.
- Realistic load (data size, concurrency, warmup): a microbenchmark is not a load test. Readability wins unless numbers say otherwise.

## Step 0 - Detect baseline and runtime

Read build files for `release` (17/21/25), deployment files (Dockerfile, k8s limits), existing `src/jmh`, `jmh-core`, JFR/GC log flags, APM; then:

```bash
java -version
java -XX:+PrintFlagsFinal -version | grep -E 'Use.*GC|MaxHeapSize|InitialHeapSize|MaxRAMPercentage'
```

| Check | Where |
|---|---|
| JDK release, vendor | `java -version`; Shenandoah is not in Oracle builds |
| CPU, memory limit | `nproc`, cgroup limit, `-XX:ActiveProcessorCount` |
| Heap, GC flags | `-Xmx`, `-Xms`, `MaxRAMPercentage`, `UseContainerSupport` (default on), `Use*GC` rows |

No deployment info: assume G1, max heap 25% of RAM. Say so.

## Step 1 - Workflow

1. Reproduce: slow operation, inputs, load; save evidence (trace, GC log, thread dump, recording).
2. Measure with the tool for the symptom; numbers, not impressions.
3. Identify the bottleneck: CPU vs allocation/GC vs lock vs IO/DB wait; confirm in the profile.
4. Change one thing (code, flag, heap or GC), smallest fix for the cause.
5. Re-measure the same way; compare with baseline; record numbers, flags, JDK, reason in the PR.

| Symptom | First tool |
|---|---|
| CPU high, no slow endpoint | JFR `profile`, async-profiler `cpu` |
| High allocation, frequent GC | `-prof gc`, async-profiler `alloc`, GC logs |
| Long pauses, bad p99 | GC logs, JFR `GCPhasePause` |
| Blocked threads, low CPU | `Thread.print`, JFR `ThreadPark`, async-profiler `lock`/`wall` |
| Heap grows to OOM | heap dump + MAT, `GC.class_histogram` |
| RSS grows, heap flat | `VM.native_memory`, `pmap` |
| Slow startup | `-Xlog:class+load`, JFR, CDS/AppCDS |

## Step 2 - Benchmark with JMH

Never use a `System.nanoTime()` loop in `main` or a JUnit timing test: no JIT warmup, dead code elimination, constant folding, reordering.

- JMH 1.37: `jmh-core` + `jmh-generator-annprocess`, run via `org.openjdk.jmh.Main` (setup in `references/jmh.md`).
- `@State(Scope.Thread)` per-thread data; `Scope.Benchmark` shared state (measures contention).
- Return the result or feed `Blackhole`; read inputs from `@State` fields or `@Param` so the JIT cannot fold or hoist them.
- `@Param` for inputs; `@Threads` for concurrency; `@Fork(1)`+ isolates runs; `@BenchmarkMode` and `@OutputTimeUnit` match the question.
- `-prof gc` for allocation (`gc.alloc.rate.norm` B/op). Defaults: 5 warmup + 5 measurement iterations of 10 s, 5 forks, Throughput, seconds; use `-f 3` or defaults for final numbers.
- Benchmark the real operation (algorithm, collection, IO shape), not one tiny method whose cost is inlined away in real use.
- Compare only same JDK, flags, machine, shape; check Error before declaring a win.

## Step 3 - Choose the GC

| Situation | Collector and flag |
|---|---|
| Small heap (<100 MB), single CPU, tiny container, short-lived CLI | Serial: `-XX:+UseSerialGC` (smallest footprint, stop-the-world) |
| Batch/throughput, no pause goal | Parallel: `-XX:+UseParallelGC` (good throughput, longer pauses) |
| General service (default) | G1: default on 17-26 server, all 27+ (JEP 523) |
| p99 <10 ms, large heap, spare cores | ZGC: `-XX:+UseZGC` (sub-ms pauses; headroom and CPU; single-gen in 17) |
| Low pauses, non-Oracle build (Temurin, Corretto, Zulu, SapMachine, Red Hat) | Shenandoah: `-XX:+UseShenandoahGC` (25+ generational: `ShenandoahGCMode=generational`) |
| Testing only | Epsilon: `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC` (no GC) |

Version gates:

| Release | Changes |
|---|---|
| 17 | G1 default (server), Serial on small/single CPU; single-gen ZGC, Shenandoah |
| 21 | Generational ZGC opt-in: `-XX:+ZGenerational` (JEP 439) |
| 23 | Generational ZGC default with `-XX:+UseZGC` (JEP 474) |
| 24 | Non-generational ZGC removed (JEP 490); `-XX:-ZGenerational` warns, ignored |
| 25 | Generational Shenandoah product, opt-in (JEP 521), single-gen default; compact headers product, off (JEP 519) |
| 26 | `-XX:ZGenerational` expired on tested Temurin 26 |
| 27 | G1 default everywhere (JEP 523); compact headers default (JEP 534); `MaxRAM` obsolete |
| 28 planned | Generational Shenandoah default (JEP 535); single-gen deprecated |

Change one collector or flag at a time; confirm in GC logs or JFR; fix allocation before tuning flags. Details: `references/gc-tuning.md`.

## Step 4 - Heap and memory

- Services: `-Xms` equal to `-Xmx` (stable footprint, no resize pauses). Containers: `-XX:MaxRAMPercentage` (default 25) or `-Xmx`; no `-XX:MaxRAM` (obsolete).
- Heap is not RSS: metaspace, code cache, direct buffers, thread stacks (`-Xss`), native libraries live outside `-Xmx`; budget 20-30% extra or the container OOM-kills the process. Limits: `-XX:MaxDirectMemorySize` (default max heap), `-XX:MaxMetaspaceSize` (unbounded by default), `-Xss` (1 MB Linux, 2 MB macOS).
- Avoid tiny heaps and swap: heap holds 2-3x live set. Allocation rate matters more than heap size (`-prof gc`, async-profiler `alloc`).
- G1 humongous objects (over half a region; region 1-32 MB) go straight to old gen; no giant buffers per request.
- Object headers: 12 bytes with compressed oops (<~32 GB heap), 16 bytes above; JDK 27 defaults to 8-byte compact headers.
- No `System.gc()`, no finalizers (`finalize()` deprecated; use `Cleaner` or try-with-resources).

## Step 5 - Profile before optimizing

- **JFR** (~1-2% overhead with `profile`): `-XX:StartFlightRecording=filename=app.jfr,settings=profile,dumponexit=true` or `jcmd <pid> JFR.start duration=60s filename=app.jfr settings=profile`; read with `jfr summary`, `jfr print --events jdk.ExecutionSample`, `jfr view hot-methods` or `jfr view safepoints` (21+).
- **async-profiler** 4.6: `asprof -d 30 -e cpu -f cpu.html <pid>`. Events `cpu`, `alloc`, `wall`, `lock`, `nativemem`; `-o collapsed` for flamegraph scripts; `-t` per thread; `-e alloc --live` for retained objects. No safepoint bias. In a flamegraph, frame width is the share of samples; read hot paths down from the wide frames.
- **Heap dump**: `jcmd <pid> GC.heap_dump /tmp/heap.hprof` or `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`; analyze in Eclipse MAT.
- **Quick checks**: `jcmd <pid> Thread.print` (or `jstack <pid>`), `GC.class_histogram`, `GC.heap_info`; `jstat -gc <pid> 1s`; `-XX:NativeMemoryTracking=summary` + `jcmd <pid> VM.native_memory summary` (`baseline`, `diff`); GC logs `-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=10m`.

Production: bound the duration, one tool at a time, no live heap dump without checking cost and disk. Details: `references/profiling.md`.

## Step 6 - Code-level smells (fix only with evidence)

| Smell | Why it costs, fix |
|---|---|
| `Pattern.compile`, `str.matches`, `replaceAll` in a loop | recompiles regex; `static final Pattern` + `matcher(...)` |
| String concat in a loop (`s += x`) | quadratic copying; `StringBuilder`, `String.join`, `Collectors.joining` |
| Boxing in hot loops/streams | allocations; primitives, `IntStream`, primitive arrays |
| `new BigDecimal` or `toString` in loops and log args | allocation, formatting; reuse constants, `BigDecimal.valueOf`, no math in logs |
| Unbuffered or tiny IO; gzip without buffer | syscall per call; `BufferedInputStream`/`BufferedOutputStream`, batched writes |
| Unbounded collections or caches | retained heap, OOM; bounded `LinkedHashMap` or Caffeine, size and TTL limits |
| N+1 queries, per-row calls | round trips; batch or join fetch; see `java-spring` |
| Parallel streams around blocking IO | blocks common fork-join pool; see `java-concurrency` |
| Streams vs loops in a hot path | usually inlined; readability first, measure |
| `HashMap`/`HashSet` without size | rehash at 0.75 load factor; `new HashMap<>(expected * 4 / 3 + 1)`, or `HashMap.newHashMap(n)` on 19+ |
| `ArrayList` without size | array copies; `new ArrayList<>(expected)` |
| Shared `SimpleDateFormat` | not thread-safe; use `DateTimeFormatter` |
| Java serialization in hot path | slow, allocates, unsafe; explicit JSON or binary format |
| Expensive `toString()` in log calls | built when level is off; `log.debug("x={}", x)`; guard `isDebugEnabled()` |
| `String.format`/`MessageFormat` in loops | parsing, allocation; concat, `StringBuilder`, precomputed format |

## Do not optimize

- Cold paths: startup one-offs, error handling, admin endpoints, rarely called getters.
- Code dominated by IO or a database: fix queries and round trips first.
- Timing tests in unit tests or `main`; first 1000 calls (JIT warmup); micro-tricks without evidence; differences inside the Error column or under ~5-10% noise.

## Checklist

- [ ] Metric, baseline, realistic load defined; same setup before and after.
- [ ] JDK release, vendor, GC, heap flags, container limits checked.
- [ ] Bottleneck confirmed by JFR, async-profiler, GC log, heap dump, or JMH.
- [ ] One change at a time; numbers recorded; benchmark kept in repo.
- [ ] Heap flags fit the container (`-Xms = -Xmx` or RAMPercentage, off-heap headroom).
- [ ] GC matches the latency/throughput goal and JDK; no `System.gc()`, finalizers, unbounded caches.
- [ ] Profiling bounded in time and overhead.

## References and related skills

| Load | When |
|---|---|
| `references/jmh.md` | JMH setup, examples, pitfalls, profilers, CI |
| `references/gc-tuning.md` | Collectors, heap flags, GC logs, jcmd |
| `references/profiling.md` | JFR, async-profiler, heap dumps, NMT, flamegraphs |

Related: `java-concurrency`, `java-build-quality`, `java-spring`, `java-quarkus`, `java-native`.

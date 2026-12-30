# Profiling reference (JFR, async-profiler, heap dumps)

Pick the tool by the question. Measure one thing at a time, bound the run, and store the recording next to the change that fixed the problem.

## Choosing the tool

| Question | Tool | Typical overhead |
|---|---|---|
| Where is CPU time going in production? | JFR `profile` recording, async-profiler `cpu` | Low; sampling |
| Where are the allocations and who allocates? | async-profiler `alloc`, JFR `ObjectAllocationSample`, JMH `-prof gc` | Moderate to low |
| Why do threads wait: locks, park, IO? | async-profiler `lock` or `wall`, JFR `ThreadPark`, thread dumps | Low |
| Which objects hold the heap, is there a leak? | Heap dump + Eclipse MAT, `GC.class_histogram` | High; stop-the-world |
| Is memory outside the heap growing? | NativeMemoryTracking (`VM.native_memory`) | Low to moderate |
| Are safepoints or GC pauses the cause? | GC logs, JFR `GCPhasePause`, `-Xlog:safepoint` | Low |
| Does end-to-end latency meet the SLO under load? | Load test with production-like heap and data | External |

## JFR (JDK Flight Recorder)

JFR is built into every OpenJDK JDK since 11. It records JVM and application events into a `.jfr` file with low overhead. Default settings target very low overhead; `profile` adds stack traces, allocation sampling, and more events, and costs more. Verify overhead on the target workload.

### Start and control

```bash
# At process start: bounded, or dump on exit
java -XX:StartFlightRecording=filename=/tmp/app.jfr,settings=profile,duration=60s -jar app.jar
java -XX:StartFlightRecording=filename=/tmp/app.jfr,settings=profile,dumponexit=true -jar app.jar

# On demand on a running JVM
jcmd <pid> JFR.start name=load settings=profile filename=/tmp/load.jfr duration=60s
jcmd <pid> JFR.check name=load
jcmd <pid> JFR.dump name=load filename=/tmp/load-now.jfr
jcmd <pid> JFR.stop name=load

# Ring buffer in memory, dump only when needed
jcmd <pid> JFR.start name=ring settings=profile maxsize=256M disk=false
jcmd <pid> JFR.dump name=ring filename=/tmp/snapshot.jfr
```

`-XX:StartFlightRecording` and `jcmd JFR.start` share options: `name`, `settings` (`default` or `profile`), `filename`, `duration`, `maxage`, `maxsize`, `dumponexit`, `disk`. `JFR.check` shows running recordings (`verbose=true` adds event settings). Duration-limited recordings stop on their own.

### Read a recording

```bash
jfr summary /tmp/app.jfr
jfr print --events jdk.ExecutionSample --stack-depth 20 /tmp/app.jfr | head -60
jfr print --events jdk.ObjectAllocationSample --stack-depth 10 /tmp/app.jfr | head -60
jfr view hot-methods /tmp/app.jfr
jfr view gc-pauses /tmp/app.jfr
jfr view allocation-by-site /tmp/app.jfr
jfr view all-views /tmp/app.jfr    # list available views
```

`jfr view` and its built-in views exist on JDK 21+. On JDK 17 use `jfr summary` and `jfr print`, or open the file in JDK Mission Control (JMC). Verified view names on 21 include `hot-methods`, `gc-pauses`, `gc`, `gc-configuration`, `gc-cpu-time`, `safepoints`, `tlabs`, `native-memory-committed`, `jvm-flags`, `cpu-load`.

### Key events

| Event | Meaning | Use |
|---|---|---|
| `jdk.ExecutionSample` | Java stack sample of a running thread | CPU hot spots, flamegraph input |
| `jdk.NativeMethodSample` | Sample in native or VM code | native/JNI time, GC/JIT threads |
| `jdk.ObjectAllocationSample` | Sampled allocation with class and stack | allocation rate and sites (replaces TLAB events for most work) |
| `jdk.GCPhasePause` | Stop-the-world GC pause phase | pause durations, causes |
| `jdk.GCHeapSummary` | Heap usage before and after a collection | live set growth, leak suspicion |
| `jdk.GarbageCollection` | One collection: cause, name, pause | pause summary |
| `jdk.ThreadPark` | Thread parked (waiting) with duration | pool starvation, lock-style waits, `sleep` |
| `jdk.JavaMonitorEnter` | Contended `synchronized` entry with duration | monitor contention |
| `jdk.SocketRead` / `jdk.SocketWrite` | Blocking socket IO with duration | slow downstream or client |
| `jdk.FileRead` / `jdk.FileWrite` | Blocking file IO | disk stalls |
| `jdk.Compilation` / `jdk.Deoptimization` | JIT activity | warmup, code cache churn |

Frames in `ExecutionSample` are top-down: the first frame is the currently executing method. JFR samples Java threads at safepoints by default; async-profiler samples without that bias, so use async-profiler when a sample looks suspiciously flat or a tight loop is missing.

## async-profiler

Async-profiler is a low-overhead sampling profiler that avoids the safepoint bias of `jstack`-style samples. Stable version at the time of writing: 4.6. Download the archive for the OS and architecture, unpack outside the repo (for example `/opt/async-profiler`), and use `bin/asprof`.

### Attach to a running JVM

```bash
asprof -d 30 -e cpu -f /tmp/cpu.html <pid>
asprof -e alloc --alloc 512k -d 30 -f /tmp/alloc.html <pid>
asprof -e alloc --live -d 30 -f /tmp/retained.html <pid>
asprof -e lock -d 20 -f /tmp/lock.html <pid>
asprof -e wall -d 20 -t -f /tmp/wall.html <pid>
asprof -d 30 -e cpu -o collapsed -f /tmp/cpu.collapsed <pid>
asprof list <pid>
```

Options that matter:

- `-e` / `--event`: `cpu`, `alloc` (heap allocations), `lock` (contended locks), `wall` (wall clock, includes blocking and idle), `nativemem`, a Java method name, or a `perf list` event such as `cache-misses`.
- `-d N`: run for N seconds and stop; otherwise profiling runs until `asprof stop <pid>`.
- `-f FILE`: output file. `-o FMT`: `flamegraph` (for `.html`), `collapsed` (semicolon-separated stacks), `tree`, `text`, `jfr`, `otlp`.
- `-i`: sampling interval (`5ms`, `500us`). `-t`: per-thread view. `-j N`: stack depth (default 2048).
- `--alloc N`: allocation sampling interval in bytes (`512k`). `--live`: with `alloc`, keep only objects still alive at the end (leak candidates).
- `asprof list <pid>`: list available events.

### Start as an agent (from process start)

```bash
java -agentpath:/opt/async-profiler/lib/libasyncProfiler.so=start,event=cpu,timeout=60,file=/tmp/cpu.html -jar app.jar
asprof stop <pid>
asprof status <pid>
asprof dump <pid>
```

The agent form is useful when the problem happens during startup or when attaching is not allowed. On Linux the library file is `libasyncProfiler.so`; on macOS `libasyncProfiler.dylib`. Check the archive layout for the exact path.

### perf and containers

- CPU sampling on Linux prefers `perf_events`: it needs `/proc/sys/kernel/perf_event_paranoid` at 1 or lower for unprivileged sampling, or `CAP_PERFMON`/root. In restricted containers use `-e itimer` (timer-based, still samples Java and native stacks).
- `alloc`, `lock`, `wall`, and `nativemem` do not depend on perf_events.
- If attach fails inside a container, run the profiler from the host against the container PID, or start the JVM with the agent.

### Use from JMH

JMH 1.37 has an async-profiler integration. Options are separated by `;`:

```bash
java -jar target/benchmarks.jar 'StringConcatBenchmark' \
  '-prof async:libPath=/opt/async-profiler/lib/libasyncProfiler.so;event=cpu;output=flamegraph;dir=/tmp'
java -jar target/benchmarks.jar 'StringConcatBenchmark' \
  '-prof async:libPath=/opt/async-profiler/lib/libasyncProfiler.so;event=alloc;output=text'
```

Quote the `-prof` argument: `;` is a shell command separator, and an unquoted value splits the command.

## Reading flamegraphs

A flamegraph stacks sampled call stacks:

- **Width is proportion of samples**, not time spent in one call order. The widest frames are where the profiler saw the most samples.
- **The y-axis is stack depth.** Callers are below, callees above. The top edge shows the method that was actually running (on CPU for `cpu`, allocating for `alloc`, blocked for `wall`).
- **A wide frame with nothing above it** is self time in that method. A wide frame with narrow frames above it is a method whose callees take the time; look at the children.
- **x position is not time.** Frames are sorted to group identical stacks; do not read left-to-right as a timeline.
- Look for wide plateaus and repeated patterns (`java.util.regex`, `StringBuilder.append`, `HashMap.resize`, `BigDecimal`), then confirm with the `collapsed` output or the code.
- In allocation flamegraphs the width is allocated bytes, not CPU. A small CPU share with a huge alloc width means GC pressure.
- Before/after: same workload, event, and duration; compare widths of the frames you changed.
- Native frames from `libjvm.so` (GC, JIT, safepoints) appear in `cpu` profiles too; ignore GC/JIT threads for application CPU.

## Thread dumps, locks, and quick checks

```bash
jcmd <pid> Thread.print
jcmd <pid> Thread.print -l        # with ownable synchronizers (ReentrantLock)
jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json
jcmd <pid> GC.class_histogram | head -30
jcmd <pid> GC.heap_info
jstat -gcutil <pid> 1s 30
```

- Take 3 to 5 thread dumps 5 seconds apart during the slow period. One dump is a snapshot and often misleading.
- `RUNNABLE` in a tight loop: CPU bound. Many `BLOCKED` on one monitor: lock contention. `WAITING` / `TIMED_WAITING` in `park` or `epollWait`: idle threads or blocked IO. Pool threads all waiting on a `Future.get()`: downstream latency or pool exhaustion.
- `Thread.print` shows `java.lang.Thread.State` and, for monitors, `waiting to lock <0x...>` plus the owner `locked <0x...>`. Match the address to find the owner stack.
- `GC.class_histogram` forces a full GC before counting (pause cost). Use it for a quick look; use a heap dump for real analysis.
- `jstat -gcutil <pid> 1s` shows Eden, Survivor, Old, Metaspace percentages, GC counts, and time. A steady rise in Old after each GC is a leak signal.

## Heap dumps and memory leaks

```bash
# Dump on OutOfMemoryError, keep the file outside the container
java -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps -jar app.jar

# On demand; requests a full GC first and dumps live objects
jcmd <pid> GC.heap_dump /tmp/heap.hprof

# Dump all objects without a full GC (larger, includes garbage)
jcmd <pid> GC.heap_dump -all /tmp/heap-all.hprof

# Gzipped dump
jcmd <pid> GC.heap_dump -gz=1 /tmp/heap.hprof.gz
```

A heap dump pauses or slows the JVM and is as large as the live heap. Check free disk space first, and prefer a replica or a maintenance window for production.

Analyze with Eclipse MAT: run Leak Suspects, then the Dominator Tree. Shallow size is the object itself; retained size is everything collected if the object goes away. Look for a few objects retaining most of the heap: unbounded caches, growing lists or maps, class loader leaks, listeners never removed. Compare two dumps taken hours apart to see growth. `jhat` was removed in JDK 9; use MAT, VisualVM, or IntelliJ's heap dump viewer.

A Java heap leak: old generation after each full GC grows over hours, ending in `OutOfMemoryError: Java heap space`. A large but bounded, stable cache is not a leak. A leak outside the heap shows rising RSS with a flat heap; use NMT below.

## Native memory tracking (NMT)

NMT accounts for memory used by the JVM outside the Java heap:

```bash
java -XX:NativeMemoryTracking=summary -jar app.jar
jcmd <pid> VM.native_memory summary
jcmd <pid> VM.native_memory baseline
# ... reproduce the problem or wait ...
jcmd <pid> VM.native_memory summary.diff
jcmd <pid> VM.native_memory detail.diff
```

Categories in the summary: `Java Heap`, `Class` (metaspace), `Thread` (thread stacks), `Code` (code cache), `GC`, `Compiler`, `Internal`, `Other`, `Symbol`, `Arena Chunk`. Direct buffers and native allocations often show up under `Other` or `Internal`. `summary` has small overhead and can stay on; `detail` tracks callsites and costs more; `baseline`/`diff` isolate growth over a window.

Compare NMT committed total against container RSS. If RSS grows and NMT shows a growing category, you have a native leak (direct buffers, thread creation, class loaders, JNI). If RSS grows and NMT is flat, check glibc malloc arenas or other processes in the container (`pmap -x <pid>`).

## Deciding the bottleneck

| Signature | Likely bottleneck | Confirm with |
|---|---|---|
| CPU near the limit, throughput flat, latency rises | CPU-bound hot code | JFR `ExecutionSample`, async-profiler `cpu` |
| CPU moderate, GC logs show frequent young GC, allocation rate high | Allocation and GC | `-prof gc`, async-profiler `alloc`, JFR `ObjectAllocationSample` |
| CPU low, threads parked or blocked, latency spikes | Lock contention or pool starvation | `Thread.print` x3, JFR `ThreadPark`, async-profiler `lock` or `wall` |
| Threads in `SocketRead` / `FileRead`, low CPU | IO or downstream dependency | JFR `SocketRead`, async-profiler `wall`, APM traces |
| Heap grows after full GC, Old keeps climbing | Memory leak or cache without bounds | heap dump, MAT dominator tree, `jstat -gcutil` |
| RSS grows, heap flat | Off-heap or native leak | NMT diff, direct buffer metrics, `pmap` |
| Pauses seen only in GC logs, CPU low | GC pause or heap sizing | GC logs, JFR `GCPhasePause` |
| All threads runnable, flat profile | Memory bandwidth or a safepoint-biased sample | async-profiler `cpu`, `perf stat` |

Confirm before changing code: a wide frame in a flamegraph is evidence, a guess is not.

## Safe production profiling

- Bound every capture: `-d 30` for async-profiler, `duration=60s` for JFR, a fixed number of thread dumps.
- Start with the lowest-overhead tool: JFR `default` or `profile`, or async-profiler `cpu` at the default interval. Add `alloc`, `lock`, or NMT `detail` only when the question requires it.
- One tool at a time; do not stack async-profiler agent, JFR `profile`, and NMT `detail` on a latency-critical instance without measuring overhead first.
- Check disk before heap dumps. `-XX:+HeapDumpOnOutOfMemoryError` with a mounted `/dumps` path saves evidence after an OOM kill.
- Heap dump and `GC.class_histogram` cause a full GC pause; run them on one replica, not on all instances at once.
- Keep artifacts with timestamp, PID, host, JDK build, flags, and load description, outside git.
- Profile during a load test, not on an idle JVM.

## Load test vs microbenchmark

| | Load test | Microbenchmark (JMH) |
|---|---|---|
| Question | Does the service meet SLO under expected load? | Which of two code shapes is faster or allocates less? |
| Setup | Service with production-like heap, GC, threads, data, dependencies | One method in an isolated forked JVM |
| Metrics | Throughput, p50/p99/p99.9 latency, error rate, GC pauses, CPU, RSS | ns/op or ops/s, `gc.alloc.rate.norm`, Error column |
| Warmup | Ramp-up until JIT and caches reach steady state | JMH warmup iterations |
| Noise source | Data, dependencies, GC, neighbor services | JIT decisions, DCE, folding, CPU frequency |
| Use for GC flags | Yes; measure pauses and throughput together | No; heap size and GC flags distort results |

Rules: validate a fix with a load test on realistic heap and flags, then narrow a hot method with JMH. Do not tune GC flags on a JMH benchmark, and do not present a JMH result as proof that a service is faster. Record latency percentiles, not only averages; the mean hides the GC tail.

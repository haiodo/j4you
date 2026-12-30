# GC selection and tuning (Java 17 / 21 / 25 LTS)

Tune the collector last. Most "GC problems" are allocation problems, an undersized heap, or a container limit that does not match the heap flags. Change one flag at a time and keep GC logs from before and after.

Flags and defaults below were checked against Temurin 21.0.12.1 and Temurin 26.0.2.1 (`-XX:+PrintFlagsFinal`) and OpenJDK JEPs in Dec 2026. Defaults are ergonomic: confirm them on the target JVM.

## Collectors at a glance

| Collector | Goal | Flag | JDK gates | Availability |
|---|---|---|---|---|
| G1 | Balanced pause and throughput; region-based | `-XX:+UseG1GC` | Default on server-class machines 17-26, everywhere 27+ (JEP 523) | All OpenJDK builds |
| Parallel | Maximum throughput, stop-the-world, generational | `-XX:+UseParallelGC` | All releases | All builds |
| Serial | Smallest footprint, simple stop-the-world | `-XX:+UseSerialGC` | All releases; default on small or single-CPU machines through 26 | All builds |
| ZGC | Sub-ms pauses, concurrent, region-based | `-XX:+UseZGC` | 17: single-generation only. 21: generational opt-in (`-XX:+ZGenerational`). 23: generational default (JEP 474). 24+: generational only (JEP 490) | All OpenJDK builds, 64-bit Linux/macOS/Windows |
| Shenandoah | Low pauses, concurrent compaction, region-based | `-XX:+UseShenandoahGC` | Single-gen default through 27; generational experimental in 24 (`-XX:+UnlockExperimentalVMOptions -XX:ShenandoahGCMode=generational`), product in 25 (JEP 521), default planned in 28 (JEP 535) | NOT in Oracle builds; present in Red Hat, Temurin, Corretto, Zulu, SapMachine builds |
| Epsilon | No-op GC for testing and short-lived jobs that never allocate much | `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC` | All releases (experimental) | All builds |

## Selection flow

1. Is this a tiny process (CLI, small heap under ~100 MB, single CPU, short lifetime)? Use Serial (`-XX:+UseSerialGC`). It has the smallest footprint and fast startup. JDK 27 defaults to G1 everywhere anyway; pick Serial explicitly when footprint matters.
2. Is it a batch or throughput job with no pause requirement and no user-facing latency? Use Parallel (`-XX:+UseParallelGC`) if default G1 does not meet throughput; otherwise keep G1.
3. Is it a normal service? Keep G1. Tune heap size first, then `-XX:MaxGCPauseMillis` if pauses miss the SLO, then region size.
4. Need p99 under 10 ms, a large heap, spare CPU cores? Try ZGC (`-XX:+UseZGC`). On 17 it is single-generation: expect more CPU and heap headroom; on 21+ use generational ZGC.
5. Is the vendor not Oracle, and G1/ZGC both fail the pause goal? Try Shenandoah. On 25+ try `-XX:ShenandoahGCMode=generational`; single-generation works everywhere it is available.
6. Never choose Epsilon in production.

Signals that you picked wrong: long young pauses after heap sizing (collector too stop-the-world heavy); GC CPU is a large share of total CPU with ZGC or Shenandoah (not enough CPU for concurrent work); full GCs after every allocation burst (heap too small or leak); throughput far below the Parallel run on a batch job (G1's pause goal costs throughput).

## Version timeline

| Release | GC and memory changes |
|---|---|
| 17 | G1 default on server-class machines, Serial default on small or single CPU; ZGC single-generation; Shenandoah single-generation |
| 21 | Generational ZGC opt-in: `-XX:+UseZGC -XX:+ZGenerational` (JEP 439) |
| 23 | Generational ZGC becomes the default mode of ZGC (JEP 474); non-generational deprecated |
| 24 | Non-generational ZGC removed (JEP 490). `-XX:+UseZGC` alone is generational; `-XX:-ZGenerational` prints an obsolete-option warning and is ignored. Generational Shenandoah experimental (JEP 404): `-XX:+UnlockExperimentalVMOptions -XX:ShenandoahGCMode=generational` |
| 25 | Generational Shenandoah becomes a product feature (JEP 521): no unlock needed, default mode stays single-generation (`satb`). Compact object headers product feature, off by default (JEP 519) |
| 26 | On tested Temurin 26, `-XX:ZGenerational` expired: startup fails with `Unrecognized VM option 'ZGenerational'`. Default `-XX:InitialRAMPercentage` is 0 (JDK-8371986), so initial heap equals `MinHeapSize` unless `-Xms` or `InitialRAMPercentage` is set. Remove old flags when upgrading |
| 27 | G1 is the default collector in all environments (JEP 523); compact object headers on by default (JEP 534), `-XX:-UseCompactObjectHeaders` restores the old layout; `-XX:MaxRAM` obsolete/deprecated, use `-Xmx` or `-XX:MaxRAMPercentage` |
| 28 (planned) | Generational Shenandoah becomes the default (JEP 535); single-generation deprecated |

## Heap and memory flags

| Flag | Default (verified) | Use |
|---|---|---|
| `-Xms` | Ergonomic: about 1/64 of RAM on 17-25; `MinHeapSize` on 26+ unless set | Set equal to `-Xmx` on services: stable footprint, no resize pauses |
| `-Xmx` | Ergonomic, about 1/4 of RAM; 25% of container limit | Explicit memory ceiling for the Java heap |
| `-XX:MaxRAMPercentage` | 25.0 | Container-friendly heap ceiling as a percent of the container limit |
| `-XX:InitialRAMPercentage` | 1.5625 on 17-25; 0 on 26+ (JDK-8371986) | Initial heap as a percent of the limit; on 26+ 0 means `MinHeapSize` unless set. Match MaxRAMPercentage to avoid resizing |
| `-XX:+UseContainerSupport` | On | Container awareness (cgroup CPU and memory). Leave on; verify it is not disabled by legacy flags |
| `-XX:ActiveProcessorCount=N` | Ergonomic from cgroup quota | Overrides detected CPU count; sets GC and fork-join thread counts |
| `-Xss` | 2048 kB on macOS, 1024 kB on Linux x64 (platform-dependent) | Thread stack size; lowers RSS if you have many threads and shallow stacks |
| `-XX:MaxMetaspaceSize` | Unlimited | Cap class metadata; set only when you monitor it, otherwise class loader leaks fail as OutOfMemoryError instead of filling disk or RAM |
| `-XX:MaxDirectMemorySize` | 0, meaning equal to max heap | Cap `ByteBuffer.allocateDirect` memory; set when using Netty or direct buffers |
| `-XX:SoftMaxHeapSize` | Equal to max heap | G1 tries to keep heap below it and grows to `-Xmx` only under pressure |
| `-XX:MaxRAM` | Deprecated in 26, obsolete in 27 | Do not use; `-Xmx` or `-XX:MaxRAMPercentage` replace it |

### Container sizing rules

- `-Xmx` or `MaxRAMPercentage` sets only the Java heap; metaspace, code cache, thread stacks, direct buffers, GC structures, and native libraries live outside it. Budget 20 to 30% of the limit for non-heap memory, more with many threads or direct buffers.
- Do not set the container limit equal to `-Xmx`: the kernel kills the process (OOMKilled) with no Java stack trace.
- Default MaxRAMPercentage is 25%: a 4 GB container gets a 1 GB heap, often too small for a service with many live objects. Raise it explicitly (for example 65 to 75) or set `-Xmx` after checking the non-heap budget.
- On 26+ the initial heap is `MinHeapSize` by default (JDK-8371986): `-XX:MaxRAMPercentage` alone grows from there. Set `-Xms = -Xmx` or `-XX:InitialRAMPercentage` equal to MaxRAMPercentage.
- `-Xms = -Xmx` inside a container is fine as long as the limit covers heap plus overhead.
- Verify with `jcmd <pid> VM.flags` and `jcmd <pid> GC.heap_info` in the running container.
- Direct buffers and metaspace are invisible to heap logs; when RSS exceeds the heap, check NMT (`references/profiling.md`).

## G1 tuning

G1 is the safe default. Tune in this order:

1. **Heap size.** Give the service enough heap to hold the live set with 2 to 3x headroom. A heap near the live set fills with promotion and causes full GCs no flag can hide.
2. **`-XX:MaxGCPauseMillis=N`** (default 200). This is a pause target, not a guarantee. Lowering it to 50 ms makes G1 use a smaller young generation and collect more often: pauses drop, throughput can drop. Change it only when logs show the target is missed, and verify throughput.
3. **`-XX:G1HeapRegionSize=N`** (ergonomic, 1 to 32 MB, power of two). Objects larger than half the region are humongous and allocated directly in old generation. Set it larger (for example 16m or 32m) only when logs or profiles show many humongous allocations; it makes region granularity coarser.
4. **`-XX:ParallelGCThreads=N`** (ergonomic, near the CPU count). Stop-the-world workers. Reduce in containers when the CPU is shared.
5. **`-XX:ConcGCThreads=N`** (ergonomic, typically about a quarter of `ParallelGCThreads`). Concurrent marking threads. Raise only when logs show concurrent cycles not finishing before the heap fills.
6. **`-XX:InitiatingHeapOccupancyPercent=N`** (default 45). Old-gen occupancy where concurrent marking starts, in percent. G1 adapts it at runtime; setting it explicitly fixes the value and disables adaptation. Tune only if logs show marking too late (to-space exhausted) or too early (wasted concurrent cycles).
7. **`-XX:G1ReservePercent=N`** (default 10). Heap space kept spare to avoid evacuation failures. Raise (to 15 or 20) if logs show `Evacuation Failure` or `to-space exhausted`; more reserve means less usable heap.
8. **`-XX:+UseStringDeduplication`** (default off). Deduplicates String contents during young collections. Since JDK 18 it works with G1, Serial, Parallel, and ZGC (JDK-8272609, JDK-8267185, JDK-8267186); Shenandoah has its own. Epsilon disables it: "String Deduplication disabled: not supported by selected GC". Enable when a heap histogram or dump shows duplicate strings; costs CPU and a background thread.

Do not set Xmn, NewRatio, SurvivorRatio, or explicit young sizes with G1; it sizes generations itself and these flags conflict with pause goals.

## ZGC tuning

- Enable with `-XX:+UseZGC`. On 21 add `-XX:+ZGenerational` for generational mode; on 23+ generational is the default. Never set `-XX:ZGenerational` on 24+ (obsolete warning) or 26+ (startup failure).
- ZGC pauses are dominated by root scanning, not heap size. There is no pause-time target flag; do not copy G1 pause flags onto ZGC.
- Heap headroom matters most. ZGC works on a heap comfortably larger than the live set (often 2x or more for allocation headroom); with a tight heap it allocates stalls and pauses balloon. Set `-Xmx` generously.
- ZGC needs CPU cores for concurrent collection; on 1 or 2 CPUs concurrent work competes with the application and throughput drops. It fits multi-core services with a latency SLO, not tiny containers.
- Workers are sized ergonomically (`ConcGCThreads`, `ParallelGCThreads`); reduce `-XX:ConcGCThreads` if ZGC steals CPU from the application.
- `-XX:+ZProactive` (default on), `-XX:+ZUncommit` (default on), `-XX:ZUncommitDelay` (default 300 s) control proactive cycles and returning memory to the OS.
- On 17, ZGC is single-generation: every cycle touches the whole heap, so CPU and heap overhead are higher than on 21+ generational ZGC; budget for it or upgrade.

## Shenandoah

- Available only in OpenJDK builds that include it (Red Hat, Temurin, Corretto, Zulu, SapMachine). Oracle JDK fails with `Unrecognized VM option 'UseShenandoahGC'`; confirm with `java -XX:+UseShenandoahGC -version` before rollout.
- Single-generation (default): `-XX:+UseShenandoahGC`. Generational: `-XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational` on 25+ (product feature, not default in 25; default planned in 28, JEP 535); on 24 it is experimental and needs `-XX:+UnlockExperimentalVMOptions`.
- Like ZGC it trades CPU for low pauses and needs heap headroom. Measure before choosing it over G1.

## Serial and Parallel

- Serial (`-XX:+UseSerialGC`): one thread does all GC work. Smallest footprint, lowest overhead on single-CPU or tiny-heap processes. Pauses grow with heap size; do not use it for multi-hundred-MB multi-core services.
- Parallel (`-XX:+UseParallelGC`): multiple threads, stop-the-world, no concurrent phases. Best throughput on many batch workloads. Pauses can reach hundreds of milliseconds on large heaps; if you have a p99 SLO, use G1 or ZGC.
- `-XX:ParallelGCThreads=N` controls workers for both. Fewer workers means longer pauses with less CPU contention.

## Epsilon

`-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC` disables collection; the JVM throws OutOfMemoryError when the heap fills. Use for allocation-free microbenchmarks or test processes. Never in production.

## GC logging

Use unified logging (JDK 9+; `-XX:+PrintGCDetails` and `-XX:+PrintGC` no longer exist):

```bash
-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=10m
-Xlog:gc*:stdout:time,uptime,level,tags
-Xlog:gc:file=gc-basic.log:time,uptime
-Xlog:gc+heap=debug,gc+age=trace:file=gc-detail.log:time,uptime
```

The first form rotates 5 files of 10 MB and is safe in production. `gc` logs pause lines only; `gc*` adds phases, heap, ergonomics, age, metaspace, safepoints. Use `gc+heap=debug` for G1 regions and humongous objects, `gc+age=trace` for promotion age thresholds. Verify logging tags on the target JDK; names differ slightly between releases.

## Reading GC logs

Pause line anatomy (G1):

```
[0.123s][info][gc] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 24M->4M(256M) 5.123ms
```

- `GC(0)`: collection number.
- `Pause Young (Normal) (G1 Evacuation Pause)`: type and cause. `(Normal)` is a young collection; `(Concurrent Start)` starts concurrent marking; `Pause Full` is a full stop-the-world collection; `(Mixed)` collects old regions.
- `24M->4M(256M)`: heap used before, after, and committed capacity. `5.123ms`: pause duration.

What to look for:

| Signal in log | Meaning | Action |
|---|---|---|
| Frequent `Pause Young` and rising `->` after value | Promotion rate high or heap too small | Lower allocation, increase heap |
| `Pause Full` or `Pause Young (... Evacuation Failure)` | Heap cannot evacuate; live set near heap size | Increase heap, reduce live set; check for leaks with heap dump |
| `to-space exhausted` | Survivor/old space ran out during evacuation | Increase heap or `-XX:G1ReservePercent`, check allocation rate and humongous objects |
| Many humongous regions in `gc+heap=debug` | Objects larger than half a region | Fix large allocations; raise `-XX:G1HeapRegionSize` if unavoidable |
| Long pauses with flat GC times | Not GC: safepoints, swap, CPU starvation, nested container limits | Check safepoints, OS metrics, container limits |
| `Allocation Failure` (Parallel, Serial) | Allocation triggered GC | Check heap size and allocation rate |
| `Promotion failed` (Parallel, Serial) | Old generation full during young collection | Increase heap or reduce live set |
| ZGC or Shenandoah cycles long, high GC CPU | Not enough headroom or CPU for concurrent collection | Increase heap or CPU, or choose G1 |

Judge pauses by percentiles over a load window (p50, p99, max), not one log line; for SLOs read JFR `jdk.GCPhasePause` or logs across the load-test window.

## Diagnostic commands

| Command | What it shows |
|---|---|
| `jcmd <pid> VM.flags` | Final JVM flags including ergonomic choices (`-XX:MaxHeapSize`, `-XX:+UseG1GC`) |
| `jcmd <pid> VM.info` | JVM version, CPU, heap summary, threads, class counts |
| `jcmd <pid> GC.heap_info` | Heap region usage, committed/used, region size |
| `jcmd <pid> GC.class_histogram` | Live objects by class (forces a full GC first) |
| `jcmd <pid> GC.heap_dump /tmp/heap.hprof` | Heap dump for MAT; pauses the JVM, writes a large file |
| `jcmd <pid> Thread.print` | Thread dump with stacks and lock state |
| `jcmd <pid> VM.native_memory summary` | Off-heap memory by category (needs NMT enabled) |
| `jstat -gc <pid> 1s` | Eden, Survivor, Old usage, GC counts and times per second |
| `jcmd <pid> JFR.start` / `JFR.dump` / `JFR.stop` | On-demand JFR recording for GC pause and allocation events |

## Common mistakes

- Tuning flags before measuring. Start with GC logs plus JFR; most gains come from heap size or fewer allocations.
- Leaving `-Xmx` at the 25% container default for a service with a large live set, then blaming G1.
- Setting `-Xmx` equal to the container memory limit and getting OOMKilled from off-heap memory.
- Not setting `-Xms = -Xmx` on a latency-sensitive service: heap resizing adds pauses and unpredictable RSS.
- Running Parallel or Serial GC on a latency-sensitive multi-core service.
- Running ZGC or Shenandoah on a 1 to 2 CPU container or a heap barely above the live set; concurrent GC needs CPU and headroom.
- Raising ZGC heap to gain speed when the real problem is CPU starvation or a lock.
- Copying old flags: `-XX:+PrintGCDetails` (gone), `-XX:MaxRAM` (obsolete), `-XX:+UseConcMarkSweepGC` (removed in 14), `-XX:ZGenerational` on 26+ (expired).
- `System.gc()` and `finalize()` finalizers: both add pauses and hide leaks.
- Treating a leak as a GC tuning problem: if old-gen usage after full GC rises over hours, take a heap dump and compare retained sets.
- Changing several flags or the JDK build between measurements.

## JFR GC events and views

Use JFR when you need pause percentiles and allocation context, not just pause text:

```bash
java -XX:StartFlightRecording=filename=app.jfr,settings=profile,dumponexit=true -jar app.jar
jfr summary app.jfr
jfr view gc-pauses app.jfr
jfr view gc-configuration app.jfr
jfr view gc-cpu-time app.jfr
jfr view gc app.jfr
jfr print --events jdk.GCPhasePause app.jfr
```

Useful events in a `profile` recording: `jdk.GCPhasePause` (pause phases with durations), `jdk.GCPhaseConcurrent` (concurrent phases), `jdk.GCHeapSummary` (heap before and after), `jdk.GarbageCollection` (cause, name, pause), `jdk.GCConfiguration` (collector in use), `jdk.GCCPUTime` (GC CPU time), `jdk.ObjectAllocationSample` (allocation sites with stacks). `jfr view` exists on JDK 21+; on 17 use `jfr print --events` and JDK Mission Control.

Reading order for a pause problem: `jfr view gc-configuration` (collector), `jfr view gc-pauses` (distribution, longest pauses), `jfr print --events jdk.GCPhasePause` (dominant phase), `jfr view gc` (cause, heap before/after). If pauses are fine but CPU is high, use allocation and execution samples (`references/profiling.md`).

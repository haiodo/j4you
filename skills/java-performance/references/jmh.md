# JMH reference (1.37)

JMH is the only supported way to microbenchmark JVM code in this repo. Latest GA is 1.37 (`jmh-core`, `jmh-generator-annprocess`).

## When to use JMH, and when not

Use it for: comparing two implementations of a pure function, collection or stream shape, allocation cost of a hot path, regex or string handling, serialization format cost, a single JDK method.

Do not use it for: end-to-end latency or throughput under load, DB or HTTP calls, GC flag comparisons (use a load test with production-like heap), startup time (measure process start or use `-Xlog:class+load`). A JMH number from a single method does not prove a service is faster.

Never time code with `System.nanoTime()` in `main` or in a JUnit test. See Pitfalls.

## Maven setup

Put the benchmark code in `src/jmh/java` and add a profile so normal builds do not pay for it. `jmh-generator-annprocess` must run during compilation; it generates `META-INF/BenchmarkList` and the harness classes.

```xml
<profile>
  <id>jmh</id>
  <dependencies>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-core</artifactId>
      <version>1.37</version>
    </dependency>
    <dependency>
      <groupId>org.openjdk.jmh</groupId>
      <artifactId>jmh-generator-annprocess</artifactId>
      <version>1.37</version>
      <scope>provided</scope>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.6.2</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
              <finalName>benchmarks</finalName>
              <transformers>
                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                  <mainClass>org.openjdk.jmh.Main</mainClass>
                </transformer>
              </transformers>
              <filters>
                <filter>
                  <artifact>*:*</artifact>
                  <excludes>
                    <exclude>META-INF/*.SF</exclude>
                    <exclude>META-INF/*.DSA</exclude>
                    <exclude>META-INF/*.RSA</exclude>
                  </excludes>
                </filter>
              </filters>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</profile>
```

If the project configures `maven-compiler-plugin` with `annotationProcessorPaths`, add `jmh-generator-annprocess:1.37` there too, or annotation processing will not find JMH's processor. Do not set `<proc>none</proc>` for the jmh compilation.

Build and run:

```bash
mvn -q -Pjmh -DskipTests package
java -jar target/benchmarks.jar -prof gc
java -jar target/benchmarks.jar 'StringConcatBenchmark' -p size=10,100 -f 3
```

Without the shade plugin, compile and run through exec-maven-plugin 3.8.0 (annotation processing still must run):

```bash
mvn -q -Pjmh compile exec:java \
  -Dexec.mainClass=org.openjdk.jmh.Main \
  -Dexec.args="-prof gc StringConcatBenchmark"
```

No build tool at all (what was used to verify this file):

```bash
M2=~/.m2/repository
CP=$M2/org/openjdk/jmh/jmh-core/1.37/jmh-core-1.37.jar:$M2/net/sf/jopt-simple/jopt-simple/5.0.4/jopt-simple-5.0.4.jar:$M2/org/apache/commons/commons-math3/3.6.1/commons-math3-3.6.1.jar
javac --release 17 -cp "$CP" \
  -processorpath "$CP:$M2/org/openjdk/jmh/jmh-generator-annprocess/1.37/jmh-generator-annprocess-1.37.jar" \
  -d out src/bench/StringConcatBenchmark.java
java -cp "out:$CP" org.openjdk.jmh.Main -prof gc
```

## Gradle setup

With the JMH plugin (`me.champeau.jmh` 0.7.4, uses JMH 1.37 by default, sources in `src/jmh/java`, tasks `jmh` and `jmhJar`):

```groovy
plugins {
    id 'me.champeau.jmh' version '0.7.4'
}

// Pin JMH explicitly if the plugin default lags.
dependencies {
    jmh 'org.openjdk.jmh:jmh-core:1.37'
    jmh 'org.openjdk.jmh:jmh-generator-annprocess:1.37'
}

jmh {
    profilers = ['gc']
    fork = 3
}
```

```bash
./gradlew jmh
./gradlew jmhJar && java -jar build/libs/*-jmh.jar -prof gc
```

Manual Gradle setup without the plugin:

```groovy
sourceSets {
    jmh { java.srcDir 'src/jmh/java' }
}

configurations {
    jmhImplementation.extendsFrom implementation
    jmhAnnotationProcessor
}

dependencies {
    jmhImplementation 'org.openjdk.jmh:jmh-core:1.37'
    jmhAnnotationProcessor 'org.openjdk.jmh:jmh-generator-annprocess:1.37'
}

tasks.register('jmh', JavaExec) {
    classpath = sourceSets.jmh.runtimeClasspath
    mainClass = 'org.openjdk.jmh.Main'
}
```

The Gradle snippets were not executed while writing this reference; the Maven-equivalent jars and the plain `javac` path were.

## Complete example (compiled and run on Temurin 21, `--release 17`, JMH 1.37)

```java
package bench;

import java.util.concurrent.TimeUnit;
import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.infra.Blackhole;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 1, time = 1)
@Measurement(iterations = 1, time = 1)
@Fork(1)
@State(Scope.Thread)
public class StringConcatBenchmark {

    @Param({"10", "100"})
    int size;

    String[] parts;

    @Setup
    public void setup() {
        parts = new String[size];
        for (int i = 0; i < size; i++) {
            parts[i] = "part-" + i;
        }
    }

    @Benchmark
    public String plusInLoop() {
        String result = "";
        for (String part : parts) {
            result = result + part;
        }
        return result;
    }

    @Benchmark
    public String builderInLoop() {
        StringBuilder sb = new StringBuilder();
        for (String part : parts) {
            sb.append(part);
        }
        return sb.toString();
    }
}
```

Run with `-prof gc -prof stack`. Raw output lines from the verification run look like this (one iteration, so `Cnt` and `Error` were empty):

```
Benchmark                                     (size)  Mode  Cnt  Score   Error  Units
StringConcatBenchmark.plusInLoop                  10  avgt       72.044          ns/op
StringConcatBenchmark.plusInLoop:gc.alloc.rate.norm
                                                  10  avgt      736.039          B/op
```

The same numbers regrouped for reading:

| Benchmark | size | Score (ns/op) | gc.alloc.rate.norm (B/op) |
|---|---|---|---|
| `plusInLoop` | 10 | 72.044 | 736.039 |
| `plusInLoop` | 100 | 1301.194 | 38720.700 |
| `builderInLoop` | 10 | 41.690 | 280.024 |
| `builderInLoop` | 100 | 403.134 | 3136.219 |

The result is what the code returns; the work scales with `@Param`, and `-prof gc` shows the allocation difference that explains the time difference.

## Annotations

| Annotation | Meaning and defaults |
|---|---|
| `@Benchmark` | Marks a benchmark method. Public, returns a value or takes `Blackhole`. |
| `@State(Scope.Thread)` | One instance per benchmark thread; default for mutable inputs. |
| `@State(Scope.Benchmark)` | One shared instance; use for immutable inputs or to measure contention. |
| `@Param({"10", "100"})` | Runs the benchmark once per parameter value; set on a `@State` field. |
| `@Setup(Level.Trial)` / `@TearDown` | Lifecycle: `Trial` (default), `Iteration`, `Invocation`. `Invocation` adds overhead; use only for very large operations. |
| `@BenchmarkMode` | `Throughput` (default), `AverageTime`, `SampleTime`, `SingleShotTime`, `All`. |
| `@OutputTimeUnit` | Default `SECONDS`. Set `NANOSECONDS` or `MICROSECONDS` for per-call costs. |
| `@Warmup` | Default 5 iterations of 10 s; `iterations`, `time`, `timeUnit`, `batchSize`. |
| `@Measurement` | Default 5 iterations of 10 s. |
| `@Fork` | Default 5 forks; `value = 1` is typical while iterating; `jvmArgs` for flags. |
| `@Threads` | Default 1; number of benchmark threads. |
| `@OperationsPerInvocation(n)` | Divides the measured time by `n` when one call runs `n` operations. |
| `Blackhole` | `bh.consume(value)` keeps a value alive and prevents dead code elimination. |
| `Mode.SampleTime` | Latency distribution: percentiles (`p50`, `p99`) in the output. |

Effective defaults from `org.openjdk.jmh.runner.Defaults`: 5 warmup iterations x 10 s, 5 measurement iterations x 10 s, 5 forks, Throughput, seconds, 1 thread, result format CSV, 1 op per invocation.

## Pitfalls: BAD vs GOOD

### 1. Timing loop in `main` instead of JMH

BAD:

```java
long start = System.nanoTime();
for (int i = 0; i < 1_000_000; i++) {
    work();
}
System.out.println((System.nanoTime() - start) / 1_000_000);
```

GOOD: a JMH `@Benchmark` method. Why BAD fails: no warmup (interpreter and C1 timings), the loop body can be removed or folded, GC runs inside the measurement, and the first iterations dominate.

### 2. Dead code elimination

BAD:

```java
@Benchmark
public void hash() {
    new Object().hashCode();
}
```

GOOD:

```java
@Benchmark
public int hash() {
    return new Object().hashCode();
}

@Benchmark
public void hashConsumed(Blackhole bh) {
    bh.consume(new Object().hashCode());
}
```

The JIT removes a computation whose result is unused. Return the result or consume it.

### 3. Constant folding

BAD:

```java
@Benchmark
public int sum() {
    return 2 + 2;
}
```

GOOD: read the operands from a `@State` field or `@Param` and return the result. Observed in this repo's verification run: `Integer.parseInt("12345")` in a 1000-iteration loop with `@OperationsPerInvocation(1000)` scored `0.021 ns/op`, which would be 21 ns for 1000 parses. The JIT folded the constant input. The benchmark looked fast and measured nothing.

```java
@State(Scope.Thread)
public static class Inputs {
    @Param({"1", "12345", "1234567890"})
    String value;

    String[] values = new String[1024];

    @Setup
    public void setup() {
        for (int i = 0; i < values.length; i++) {
            values[i] = Integer.toString(i * 7919);
        }
    }
}

@Benchmark
@OperationsPerInvocation(1024)
public int parseLoop(Inputs in) {
    int sum = 0;
    for (String s : in.values) {
        sum += Integer.parseInt(s);
    }
    return sum;
}
```

This GOOD version was compiled and run: about 2.3e8 ops/s (roughly 4 ns per parse) on Temurin 26, not folded.

### 4. Loop hoisting and wrong operation count

BAD: calling the method under test once per benchmark invocation but putting an invariant call inside a loop, or using `@OperationsPerInvocation` without actually doing that many operations. The JIT hoists loop-invariant code out of the loop, then JMH divides by the wrong count.

GOOD: let one `@Benchmark` invocation perform exactly the operations you report. If the method itself is the operation, no loop is needed. If you must loop inside, use `@OperationsPerInvocation(n)` and vary the input per iteration.

### 5. Shared mutable state

BAD:

```java
@State(Scope.Benchmark)
public static class Counter {
    int value;
}

@Benchmark
public void increment(Counter c) {
    c.value++;
}
```

GOOD: `@State(Scope.Thread)` when the data belongs to one thread. Keep `Scope.Benchmark` only when contention is the thing you want to measure, and then add `@Threads`.

### 6. Autoboxing hidden in the benchmark

BAD: benchmarking `Map<Integer, Integer>` lookups with freshly boxed keys above 127, or an `ArrayList<Long>` sum with `reduce(0L, Long::sum)`, when production code uses primitives.

GOOD: mirror production types, or benchmark both shapes deliberately. Use `@Param` for sizes and precompute inputs in `@Setup`.

### 7. Too short, too few iterations, no fork

BAD: `-wi 1 -i 1 -w 100ms -r 100ms` and trusting the result; or `@Fork(0)` where benchmark and JIT state mix.

GOOD: warm up in a fresh JVM (`@Fork`), 1 s or more per iteration, and at least 3 measurement iterations for final numbers. Defaults (5 x 10 s, 5 forks) are slow but reliable; `-f 3 -wi 3 -i 3 -w 1s -r 1s` is a good compromise.

### 8. Unstable or setup-heavy measurements

BAD: `@Setup(Level.Invocation)` around a nanosecond operation; file or network IO inside a benchmark; an exception thrown every iteration.

GOOD: `Level.Trial` or `Level.Iteration` to build inputs; benchmark pure computation; assert correctness in a plain unit test, not in the benchmark.

### 9. Comparing across environments

BAD: baseline measured on a laptop, change measured in CI; or different `@Param`, heap, or JDK flags between the two runs.

GOOD: same machine, JDK build, flags, and benchmark parameters. Run both versions in the same session and repeat.

## Reading JMH output

- `Mode`: `thrpt` (operations per time unit, higher is better) or `avgt` (time per operation, lower is better). `avgt` with `ns/op` is the easiest to reason about.
- `Cnt`: iterations counted; `Score`: the summary value; `Error`: uncertainty (confidence interval) around the score.
- If `Error` is large relative to `Score` (for example 20% of it), the run is noisy; fix the setup or add iterations before comparing.
- `-prof gc` adds rows such as `gc.alloc.rate.norm` (bytes allocated per operation, the key allocation metric), `gc.alloc.rate` (MB/s), `gc.count`, `gc.time`.
- `gc.alloc.rate.norm` is often the more stable signal than time: changing 300 B/op to 0 B/op is a real improvement even if ns/op moves little.
- A difference smaller than both Error values, or under roughly 5 to 10%, is not a result.

## Profilers built into JMH (1.37)

| Flag | What you get |
|---|---|
| `-prof gc` | Allocation per op, GC count and time; works everywhere |
| `-prof stack` | Top stack traces; options `lines`, `top`, `period`, `detailLine` |
| `-prof perfasm` | Linux only, needs `perf`; prints hot assembly for JIT code |
| `-prof async:libPath=/path/libasyncProfiler.so` | async-profiler around each iteration; options `event`, `output`, `direction`, `alloc`, `interval`, `traces`, `flat` |
| `-prof jfr` | JFR recording for the run; options `dir`, `configName` (default `profile`), `stackDepth` |
| `-prof safepoints` | Safepoint pause summaries |

List what the build supports: `java -jar target/benchmarks.jar -lprof`. Profilers add overhead; use them to find hot spots, not to publish final scores.

Command line examples:

```bash
java -jar target/benchmarks.jar -prof gc 'StringConcatBenchmark'
java -jar target/benchmarks.jar 'StringConcatBenchmark' -p size=100 -f 3 -wi 3 -i 3 -w 1s -r 1s
java -jar target/benchmarks.jar -rf json -rff target/jmh-result.json -prof gc
java -jar target/benchmarks.jar -lp            # list parameters
java -jar target/benchmarks.jar -lprof         # list profilers
```

## CI regression approach

JMH is sensitive to CPU frequency, neighbor load, and shared runners. Do not gate pull requests on wall-clock microbenchmarks on shared CI.

- Run benchmarks in a dedicated scheduled job on a stable machine (or only when labeled).
- Save JSON: `-rf json -rff jmh-result.json`, together with the JDK version, JVM args, CPU model, and git commit.
- Keep a baseline per benchmark and parameter set. Use `-prof gc` allocation rows as a low-noise regression signal; treat time rows as a trend.
- Fail only if the new score is worse than baseline beyond both the Error bars and a fixed tolerance (for example 10%) in two consecutive runs of the same runner.
- Never compare across runner types or JDK builds. A new JDK means a new baseline.

## Verification notes

Verified while writing this reference on Temurin 21.0.12.1 (macOS arm64) and Temurin 26.0.2.1:

- Maven coordinates `jmh-core:1.37`, `jmh-generator-annprocess:1.37`; JMH 1.37 is the latest GA.
- `javac --release 17` (Temurin 21) and `--release 25` (Temurin 26) with `-processorpath` compiled the example and the pitfall snippets, and generated the harness classes.
- `java ... org.openjdk.jmh.Main -f 1 -wi 1 -i 1 -w 1s -r 1s -prof gc -prof stack` produced the table above.
- The GOOD `parseLoop` benchmark ran on Temurin 26 at about 2.3e8 ops/s, confirming it was not folded; an unannotated benchmark defaulted to `thrpt`, confirming the default mode.
- Default values were read from `org.openjdk.jmh.runner.Defaults` in the JMH source.
- Maven shade plugin 3.6.2, exec-maven-plugin 3.8.0 (latest on Maven Central, Nov 2026), and Gradle plugin `me.champeau.jmh` 0.7.4 are current versions; the Gradle snippets were not executed.

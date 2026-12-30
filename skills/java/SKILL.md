---
name: java
description: 'Write, refactor, modernize, review, and upgrade plain Java for 17, 21, or 25 LTS: records, sealed, pattern switch, streams, Optional, idioms, BigDecimal, exceptions. Use for "write Java", "refactor Java", "modernize Java", "review Java", "upgrade to Java 17/21/25", "make this idiomatic", or pasted Java. Not for framework wiring (java-spring, java-quarkus), concurrency (java-concurrency), tests (java-testing), build config (java-build-quality), desktop UI (java-swing, java-javafx, java-eclipse-swt), JVM performance (java-performance), or native interop (java-native).'
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  sources: "OpenJDK JEPs through 27, Effective Java 3rd ed. (Bloch), eclipse.jdt.core, Eclipse platform, internal notes (emj, ecc, decebals)"
---

# Java (17 / 21 / 25 LTS)

Write Java for the project's release and pass review.

## Step 1 - Find the release baseline

Read `pom.xml` (`maven.compiler.release`, `<release>`, `java.version`, `source/target`), `build.gradle(.kts)` (`java.toolchain.languageVersion`, `options.release`, `sourceCompatibility`), `.java-version`, CI, Dockerfile.

**Precedence:** explicit `release` > toolchain > `JAVA_HOME`. Preview needs `--enable-preview` at compile and run time. Libraries keep their declared release; never raise it for a feature (multi-release JAR or `Runtime.version().feature()`). Releases per artifact (`eclipse.jdt.junit5.runtime/pom.xml`: `<release>8</release>`, main code 21). **Not found: user's version, else assume Java 17 and say so.**

| Release | Final features usable from here on |
|---|---|
| **17** (LTS) | records, sealed types, `instanceof` patterns, switch expressions, text blocks, `var`, `Stream.toList()`, `RandomGenerator`, `HexFormat` |
| 18 | UTF-8 default charset, `{@snippet}`, finalization deprecated for removal |
| 19 | `ExecutorService` is `AutoCloseable`; `Future.state()` / `resultNow()` |
| **21** (LTS) | pattern `switch` (`when`, `case null`), record patterns, virtual threads, `SequencedCollection/Map` (`getFirst`, `getLast`, `reversed`), `Math.clamp`, `StringBuilder.repeat(CharSequence, int)` |
| 22 | unnamed variables and patterns `_`, Foreign Function & Memory API final |
| 23 | Markdown doc comments `///` |
| 24 | stream gatherers (`Gatherers.windowFixed/windowSliding/fold/scan/mapConcurrent`); `synchronized` no longer pins virtual threads |
| **25** (LTS) | `ScopedValue`, flexible constructor bodies, `import module`, compact source files + instance `main`, KDF API |
| 26, 27 | no new language features; HTTP/3 in `HttpClient` (26) |
| Preview through 27 | `StructuredTaskScope` (final targeted 28), primitive patterns, `StableValue`/`LazyConstant` |
| **Never** | `STR."..."` string templates: withdrawn, removed in 23 |

## Step 2 - Defaults for new code

Apply unless the codebase has a reason; say why. Existing code: Step 3.

- **Records for values.** Validate in the compact ctor, copy mutable components; override `toString` for secrets; not JPA entities, mutable state or identity. BAD `record Customer(String name, List<String> tags) {}`. GOOD `record Customer(String name, List<String> tags) { Customer { Objects.requireNonNull(name, "name"); tags = List.copyOf(tags); } }`.
- **Sealed interface + records for closed alternatives.** 21+: exhaustive switch, no `default`; 17: abstract method/visitor. BAD `if (shape instanceof Circle c) ... else throw new AssertionError();`. GOOD `switch (shape) { case Circle c -> c.area(); case Square s -> s.area(); }`.
- **Enums with data and behavior** for fixed sets; `EnumMap`/`EnumSet`; never use `ordinal()`. BAD `status.ordinal() == 1`. GOOD `enum Status { OPEN, CLOSED; boolean isTerminal() { return this == CLOSED; } }`.
- **Money is `BigDecimal`**, from `String`/`valueOf`, explicit `RoundingMode`, normalized scale. BAD `new BigDecimal(0.1)` or silent `setScale(2)`. GOOD compact ctor: `amount = amount.setScale(digits, RoundingMode.UNNECESSARY)` (`digits = currency.getDefaultFractionDigits()`, reject null/`digits < 0`); rejects `10.005`.
- **IDs, codes, quantities as records/enums** (`OrderId`, `Weight`); inject `Clock` for now. BAD `pay(String orderId, String customerId)`. GOOD `pay(OrderId orderId, CustomerId customerId)`.
- **Classes `final`/`sealed` by default**; except proxies (Spring `@Configuration`, class `@Transactional`/`@Async`, JPA). BAD `public class PriceCalculator`. GOOD `public final class PriceCalculator`.
- **Empty collections, never `null`; `Optional` only as return type.** BAD `return null;` or `optional.get()`. GOOD `return List.of();` or `optional.orElseThrow(() -> new NotFoundException(id))`.
- **Names say what values hold, lambda parameters included.** BAD `orders.stream().filter(o -> o.isPaid())`. GOOD `.filter(Order::isPaid)` or `order -> order.isPaid()`. Keep `i`, `j`, `e`, `T/K/V`, domain `x/y`; `_` for unused on 22+; ban `tmp`, `res`, `obj`, `val`, `data`, `list`. Pin external names before rename (Pitfalls).
- **No empty catch, `printStackTrace()` or `System.out` handling.** BAD `catch (IOException e) { e.printStackTrace(); }`. GOOD log with context or `throw new LoadingException("Failed to load " + path, e);`. Ignored: name `ignored`/`_` (22+) with comment. `InterruptedException`: `Thread.currentThread().interrupt()` or propagate. try-with-resources for scoped `AutoCloseable`; long-lived ones close at shutdown.
- **Virtual threads (21+) for blocking I/O fan-out**, never pooled. BAD `newFixedThreadPool(200)`. GOOD `Executors.newVirtualThreadPerTaskExecutor()`. Runtime 21-23: BAD blocking in `synchronized` (pins carrier); GOOD `ReentrantLock` (fixed 24).
- **Atomic check-then-act.** BAD `if (!map.containsKey(k)) map.put(k, load(k));`. GOOD `map.computeIfAbsent(k, this::load);`.
- **`ScopedValue` (25) is not inherited by executor tasks** (only preview `StructuredTaskScope` forks). BAD `executor.submit(() -> CONTEXT.get())`. GOOD rebind inside the task.
- Deadlines and locking: see `java-concurrency`.

## Pitfalls models hit

| Trap | Consequence and fix |
|---|---|
| Arrow `switch` **statement** over enum | Not exhaustiveness-checked; missing case does nothing. Use a switch expression |
| `default` over enum/sealed type you own | Hides new variants; omit. Unknown third-party enums may need it |
| Wrapped prose in a text block | Newlines, trailing newline, stripped indent change value. End lines with `\`, space before `\`, close `"""` on last content line; prove equality |
| Renaming a bound parameter | Spring `-parameters`, Jackson, `@ConfigurationProperties`, MyBatis, record components bind by name; requests get 400, config is ignored. Pin `@RequestParam("q")`/`@JsonProperty("c")` first; component rename is API change |
| Stale sealed dependents | New subtype throws `MatchException`; recompile dependents; new permitted subtype is breaking |
| `toList()` vs `Collectors.toList()` vs `toUnmodifiableList()` | `toList()` unmodifiable, allows null; `toUnmodifiableList()` NPE on null; `Collectors.toList()` mutability unspecified. To mutate: `toCollection(ArrayList::new)` |
| `List.of`/`copyOf`/`Map.of` | Null-hostile; `List.of(...).contains(null)` NPE; duplicate keys throw. Filter nulls; `toMap(key, value, merge)` |
| `Collections.unmodifiableList(list)` | Live view; `List.copyOf(list)` for a snapshot |
| Record array component | `equals`/`hashCode` by reference; use `List` or override both |
| `list.reversed()` (21) | Live view; `List.copyOf(list.reversed())` |
| `getFirst()` on empty list | `NoSuchElementException`; check `isEmpty()` |
| `Optional.orElse(expensive())` | Eager; use `orElseGet` |
| `Integer a == b` | Reference comparison, cached only -128..127; use `equals` or primitives |
| `new BigDecimal(0.1)` | Captures binary error; use `new BigDecimal("0.1")`/`valueOf(0.1)` |
| Shared static `SimpleDateFormat` | Not thread-safe; use `DateTimeFormatter` |
| Shared `RandomGenerator` | Not thread-safe; one per thread or `ThreadLocalRandom.current()` |
| `javax.xml.bind`, Nashorn, `sun.misc.Unsafe`, `Thread.stop/suspend`, `SecurityManager`, `STR."..."` | Removed/blocked; add deps or use supported APIs (`references/modern-java.md#avoid`) |
| `setAccessible(true)` on JDK internals | `InaccessibleObjectException` since 17; supported API or newer library; `--add-opens` stopgap |
| `strictfp` | No-op since 17; delete |

## Step 3 - Workflow by task

**Writing new code.** Find baseline; design types first (records, sealed interfaces, enums), then behavior and tests; verify (Step 4).

**Refactoring and modernizing.** Preserve observable behavior; target current baseline unless upgrading; one concern at a time.
- No tests: add characterization tests against the original code; keep green.
- Sweep mechanical idioms the baseline allows, even without a release change (grep patterns in `references/idioms.md`, `references/modern-java.md#idioms`): text blocks, `instanceof` patterns, switch expressions, try-with-resources, generics/`<>`, `toList()`, descriptive names.
- Keep public signatures unless asked; modernize internally (`BigDecimal`, `java.time`, generics); records for new internal types.
- Fix real bugs even if behavior shifts (missing `hashCode`, swallowed exceptions, leaks, `null` for "none"); list each.
- Offer contract changes as follow-up with migration path (new method beside `@Deprecated` old): `double` to `BigDecimal`, class to record, `Date` to `Instant`. Watch new overloads (`m(Category)` beside `m(String)` breaks `m(null)`).
- Summary separates compile breaks, runtime changes, kept on purpose.

**Reviewing.** Severity: correctness/concurrency, API/design, then short modernization/style list. Each finding: `file:line`, consequence, fix. Group repeated idioms (count + one `file:line`). Cite Effective Java only when non-obvious (`EJ 11`); do not rewrite unless asked; do not nitpick formatter layout.

**Upgrading.** LTS to LTS; 17 to 25 direct is fine. Libraries keep lower baseline (`META-INF/versions/N/` multi-release JAR or `Runtime.version().feature()`).
1. Raise `--release`/toolchain; fix errors and `-Xlint:all` warnings; drop removed APIs; run `jdeps --jdk-internals` and `jdeprscan --release N --for-removal`.
2. Mechanical idioms (tests green); internal types (private records, enums, sealed hierarchies); contract changes only when requested.
3. Concurrency: blocking I/O pools to virtual threads (21+); review `synchronized` + blocking on runtime 21-23; `ThreadLocal` to `ScopedValue` (25).
OpenRewrite `UpgradeToJava21`/`UpgradeToJava25` automate step 1-2 (`references/modern-java.md#upgrade`).

## Step 4 - Verify

Run `./mvnw verify` or `./gradlew build` (or `mvn`/`gradle` without wrapper). No build: `javac --release <N> -Xlint:all` with `-cp`. Use `--release`, not `-source`: it rejects newer APIs such as `List.getFirst()` on 17. A clean compile proves Step 1.

## Step 5 - Self-check

- [ ] Features final in release (or preview enabled); compiled at that release.
- [ ] Switches over my enums/sealed types exhaustive, no `default`.
- [ ] Records validate, copy mutable components, hide secrets.
- [ ] No `null` collection returns, bare `Optional.get()`, empty catch, lost cause/interrupt; try-with-resources used.
- [ ] Check-then-act atomic; deadlines bound latency; no pinning on runtime 21-23.
- [ ] Refactors keep public signatures, list behavior changes, prove converted strings equal; names describe values, pinned bindings before rename.

## References and related skills

| Load | When |
|---|---|
| `references/modern-java.md` | Gates, JEPs, preview/removed APIs, upgrades |
| `references/effective-java.md` | 90 Effective Java items, status, worked examples |
| `references/idioms.md` | Recipes, JDK APIs, streams, logging, security, examples, grep |
| `java-concurrency`, `java-testing`, `java-build-quality` | Concurrency, tests, build and static analysis |
| `java-spring`, `java-quarkus`, `java-architecture` | Framework wiring, modules, layering |
| `java-swing`, `java-javafx`, `java-eclipse-swt` | Desktop UI: Swing/AWT EDT, JavaFX 21 on 17, SWT/JFace/Eclipse RCP |
| `java-performance` | JMH, profiling (JFR/async-profiler), GC selection, heap/JVM flags |
| `java-native` | FFM (22+), JNI, JNA, JNR-FFI, native access flags |

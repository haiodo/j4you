# Modern Java 17 to 25: features, gates, traps, upgrades

Checked against OpenJDK JEP pages, November 2026. Latest LTS: **Java 25** (GA 2025-09-16). JDK 26 (2026-03) and 27 (2026-09) are non-LTS and added no new language features. JDK 27 changed runtime defaults: G1 everywhere (JEP 523) and compact object headers on (JEP 534). Next planned LTS: Java 29 (September 2027, per Oracle's roadmap, subject to change).

Use a feature only if **final** in the project's `--release`. Preview features need `--enable-preview` at compile and run time, and APIs change between releases (`StructuredTaskScope` changed shape in 21, 25 and 27). No previews on production baselines.

- [Release gates and JEP index](#gates)
- [Java 17 baseline traps](#j17)
- [Java 9-16 APIs already in a 17 baseline](#j9)
- [Java 18-21](#j21)
- [Java 22-25](#j25)
- [Preview through JDK 27](#preview)
- [Removed, deprecated, withdrawn](#avoid)
- [Mechanical idioms and grep sweep](#idioms)
- [Upgrade order and multi-release JARs](#upgrade)

<a id="gates"></a>
## Release gates and JEP index

The gate table in `../SKILL.md` is the source of truth. JEP numbers: `var` 286; switch expressions 361; text blocks 378; `instanceof` patterns 394; records 395; sealed 409; record patterns 440; pattern `switch` 441; sequenced collections 431; virtual threads 444; `_` 456; FFM 454; Markdown doc comments 467; gatherers 485; no pinning 491; scoped values 506; flexible constructors 513; module imports 511; compact source files 512; KDF 510; HTTP/3 517.

<a id="j17"></a>
## Java 17 baseline traps

- **Records (16)**: shallowly immutable; copy collections in the compact constructor (`tags = List.copyOf(tags)`), avoid array components, override `toString` for secrets. Accessors are `lo()`, not `getLo()`; converting a class to a record renames its API (Jackson 2.12+ supports records). Cannot extend a class, add instance fields, or be JPA entities; implicitly `final`.
- **Sealed types (17)**: subtypes must be `final`, `sealed`, or `non-sealed`; `permits` may be omitted when all are in the same file. A sealed result type (`Approved | Declined | Pending`) beats checked exceptions for expected outcomes. On 17 pattern `switch` is preview: use an abstract method or visitor for compile-time coverage; an `instanceof` chain ending in `throw` is unchecked.
- **Switch expressions (14)**: `yield` returns from a block arm. Never add `default` to an enum or sealed switch "to be safe"; it disables exhaustiveness checking.
- **Text blocks (15)**: indentation is stripped relative to closing `"""`; `\` at line end joins lines; `\s` keeps a trailing space; closing `"""` on its own line adds a newline. They do not make string-built SQL/JSON safe: use parameters or a JSON library.
- **`var` (10)**: fine when the right-hand side shows the type; `var list = new ArrayList<>()` infers `ArrayList<Object>`.

<a id="j9"></a>
## Java 9-16 APIs already in a 17 baseline

Models trained on Java 8 code still hand-roll these. On any 17+ baseline, reach for them:

| Instead of | Use | Since |
|---|---|---|
| `unmodifiableList(new ArrayList<>(asList(...)))` | `List.of(...)`, `Set.of`, `Map.of`, `Map.entry` (null-hostile) | 9 |
| filter-then-break loop on a sorted stream | `takeWhile` / `dropWhile` | 9 |
| `x == null ? Stream.empty() : Stream.of(x)` | `Stream.ofNullable(x)` | 9 |
| copy then wrap | `List.copyOf`, `Collectors.toUnmodifiableList()` | 10 |
| `optional.get()` | `orElseThrow()` | 10 |
| `!optional.isPresent()` | `optional.isEmpty()` | 11 |
| `s.trim().isEmpty()`, padding loops | `isBlank`, `strip` (Unicode-aware), `repeat`, `lines` | 11 |
| `BufferedReader` loop | `Files.readString` / `writeString` | 11 |
| `HttpURLConnection` or client lib for simple calls | `java.net.http.HttpClient` | 11 |
| two passes for two aggregates | `Collectors.teeing` | 12 |
| hand-rolled "25K" / "3M" | `NumberFormat.getCompactNumberInstance` | 12 |
| byte-by-byte file compare | `Files.mismatch` (`-1L` if equal) | 12 |
| `instanceof` + cast | `if (o instanceof T t)` | 16 |
| `.collect(Collectors.toList())` | `.toList()` (unmodifiable; allows null, unlike `toUnmodifiableList`) | 16 |

<a id="j21"></a>
## Java 18-21

### Pattern matching for switch and record patterns (21)

```java
sealed interface Payment permits Card, BankTransfer, Refund {}
record Card(BigDecimal amount, Network network) implements Payment {}
record BankTransfer(BigDecimal amount) implements Payment {}
record Refund(BigDecimal amount) implements Payment {}

BigDecimal fee(Payment payment) {
    return switch (payment) {
        case null -> throw new IllegalArgumentException("payment");
        case Card(var amount, var network) when network == Network.AMEX -> amount.multiply(AMEX_RATE);
        case Card(var amount, var network) -> amount.multiply(CARD_RATE);
        case BankTransfer(var amount) -> FLAT_TRANSFER_FEE;
        case Refund(var amount) -> BigDecimal.ZERO;
    };
}
```

- On **21 exactly**, `_` is unavailable: write `case Card(var amount, var network)` with a named binding. Unnamed patterns need 22+.
- Order matters: a `when` guard or subtype must precede the general case or compilation fails with a dominance error. `case null ->` handles null; otherwise null throws `NullPointerException`.
- Exhaustive over sealed types with no `default`. Code compiled against an older hierarchy throws `MatchException` if a new subtype appears; recompile dependents and treat new variants as breaking.
- Record patterns deconstruct deeply (`case Line(Point(var x1, var y1), Point p2) ->`) and work in `instanceof`; use a type pattern (`case Card c`) when most components are needed.

### Sequenced collections (21)

```java
// BAD                              // GOOD (21+)
list.get(0);                         list.getFirst();
list.get(list.size() - 1);           list.getLast();
map.entrySet().iterator().next();    map.firstEntry();
Collections.reverse(copy);           list.reversed();   // live view, not a copy
```

`getFirst()` on an empty list throws `NoSuchElementException`, not `IndexOutOfBoundsException`. `map.firstEntry()` returns `null` for an empty map, while `entrySet().iterator().next()` throws `NoSuchElementException`; check `isEmpty()` or handle `null`. `reversed()` returns a live view; use `List.copyOf(list.reversed())` for a snapshot. Declare `SequencedCollection<E>`, `SequencedSet<E>`, or `SequencedMap<K, V>` when encounter order is part of the contract; `List`, `Deque`, `LinkedHashSet`, `LinkedHashMap`, `SortedSet` and `SortedMap` implement them.

### Virtual threads (21)

Use virtual threads for many concurrent **blocking** tasks (HTTP calls, JDBC, file I/O); they do not speed up CPU-bound work.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Quote>> futures = suppliers.stream()
            .map(supplier -> executor.submit(() -> supplier.quote(sku)))
            .toList();
    // collect results
}   // close() waits for submitted tasks: fine for batch jobs, risky for latency-bound calls
```

- One virtual thread per task; **never pool** them or size "virtual thread pools". Bound scarce downstreams with a `Semaphore` or the connection pool. Do not cache expensive objects in `ThreadLocal`; use `ScopedValue` (25) for context.
- **Pinning on runtime JDK 21-23:** blocking I/O inside `synchronized` pins the carrier. Use `ReentrantLock`. JDK 24 fixed this (JEP 491); remaining cases are native frames and class initialization. The runtime JDK decides, not `--release`.
- For deadline-bound fan-out, a per-call executor is not enough: `close()` waits for tasks, and on 25 also for tasks `invokeAll` already cancelled. Use a long-lived executor plus `invokeAll(tasks, timeout, unit)`; see `effective-java.md`. `StructuredTaskScope` is preview through 27.

### UTF-8 by default (18)

`Files.readString(Path)` is UTF-8 since 11. Since 18, `FileReader`, `FileWriter`, `new String(bytes)` and `InputStreamReader` default to UTF-8. Still pass `StandardCharsets.UTF_8` where a charset is accepted.

<a id="j25"></a>
## Java 22-25

### Unnamed variables and patterns `_` (22)

```java
try { return Integer.parseInt(s); } catch (NumberFormatException _) { return DEFAULT; }
map.forEach((_, value) -> process(value));
for (var _ : batch) count++;
case Point(var x, _) -> x;
case Circle _, Square _ -> "curved or square";
```

Use `_` only where the binding is genuinely irrelevant. A swallowed exception named `_` is still swallowed: add a comment if the reason is not obvious.

### Stream gatherers (24)

```java
List<List<Reading>> batches = readings.stream().gather(Gatherers.windowFixed(100)).toList();
List<Double> movingAvg = prices.stream()
        .gather(Gatherers.windowSliding(3))
        .map(window -> window.stream().mapToDouble(Double::doubleValue).average().orElseThrow())
        .toList();
List<Result> results = urls.stream()
        .gather(Gatherers.mapConcurrent(16, this::fetch))   // bounded concurrency, keeps order
        .toList();
```

Built-ins: `windowFixed`, `windowSliding`, `fold`, `scan`, `mapConcurrent`. Write a custom `Gatherer` only when no built-in or collector fits.

### Scoped values (25)

```java
private static final ScopedValue<RequestContext> CONTEXT = ScopedValue.newInstance();

void handle(Request request) {
    ScopedValue.where(CONTEXT, RequestContext.from(request)).run(() -> service.process(request));
}

// deep in the call stack:
RequestContext context = CONTEXT.get();
```

Immutable, lifetime bounded by `run`/`call`: a replacement for `ThreadLocal` when passing context down a call chain on the same thread. **It is not inherited by tasks submitted to an executor**, including `newVirtualThreadPerTaskExecutor`. Only `StructuredTaskScope` forks inherit bindings (preview through 27). Rebind inside the task if needed. MDC, security and transaction context still use `ThreadLocal`.

### Flexible constructor bodies (25)

Statements before `super(...)` or `this(...)` can validate, compute arguments, or assign this class's fields before the superclass constructor runs.

```java
final class SavingsAccount extends Account {
    private final BigDecimal rate;

    SavingsAccount(String id, BigDecimal rate) {
        if (id == null || !id.startsWith("SAV-")) throw new IllegalArgumentException("not a savings id: " + id);
        this.rate = rate;            // allowed: field has no initializer
        super(id);
    }
}
```

The prologue cannot read `this` (no instance fields or methods) and may assign only fields **without an initializer**; `private int n = 1;` then `this.n = v;` before `super()` fails with "assignment to initialized field ... may only appear after an explicit constructor invocation".

### Module imports and compact source files (25)

```java
import module java.base;

void main() {
    IO.println("hi");
}
```

`java Hello.java` runs a compact source file (JEP 512); `import module java.base;` imports on demand (JEP 511). Use for scripts/prototypes. In application code keep explicit imports: module imports can make simple names ambiguous (`List` from `java.util` vs `java.awt` with `java.desktop`). KDF API (JEP 510) adds `javax.crypto.KDF` and `HKDFParameterSpec`.

<a id="preview"></a>
## Preview through JDK 27

| Feature | Status and notes |
|---|---|
| Structured concurrency (`StructuredTaskScope`) | Preview in 25 (JEP 505), 26, 27; final targeted for 28 (JEP 543, GA March 2027). API shape changed across previews (`open()` + `Joiner` in 25). Use virtual-thread executors with timeouts on an LTS baseline |
| Primitive types in patterns | Preview (25: JEP 507, through 27): `case int i`. Do not use |
| Stable values / lazy constants | Preview (25: JEP 502 `StableValue`; renamed `LazyConstant` in 26). Use a holder class or double-checked locking |
| PEM, Vector API, value objects | PEM final targeted 28; Vector incubator; value objects (JEP 401) targeted 28, not on any LTS |

<a id="avoid"></a>
## Removed, deprecated, withdrawn: do not generate these

| Do not write | Why / instead |
|---|---|
| `STR."Hello \{name}"` | Withdrawn (JEP 465), removed in 23. Use `"Hello %s".formatted(name)`, `String.format`, `MessageFormat`, concatenation |
| `@Override protected void finalize()` | Deprecated for removal (JEP 421, 18). Use `AutoCloseable` + try-with-resources; `Cleaner` only as a safety net |
| `System.setSecurityManager`, `AccessController.doPrivileged` | Permanently disabled (JEP 486, 24). Use OS/container sandboxing |
| `Thread.stop/suspend/resume` | `suspend`/`resume` removed in 23, `stop` in 26. Use interruption and cooperative cancellation |
| `new Integer(5)`, `new Long(...)` | Deprecated for removal. Use `Integer.valueOf`, autoboxing |
| `sun.misc.Unsafe` memory access | Deprecated (JEP 471, 23), warns from 24. Use `VarHandle`, FFM API |
| Reflection writing `final` fields | Warns from 26 (JEP 500). Use constructors/factories |
| JNI for new native bindings | Warns from 24 without `--enable-native-access` (JEP 472). Use FFM API (22) |
| `Date`, `Calendar`, `SimpleDateFormat` | Mutable, not thread-safe. Use `java.time` and `DateTimeFormatter` |
| `Vector`, `Hashtable`, `Stack`, `StringBuffer` | Legacy synchronized. Use `ArrayList`, `HashMap`, `ArrayDeque`, `StringBuilder` |
| `-XX:+ZGenerational` | Removed in 24; `-XX:+UseZGC` is generational |
| `javax.xml.bind.*`, `javax.xml.ws.*`; Java EE annotations `javax.annotation.Generated`, `PostConstruct`, `PreDestroy`, `Resource` | Removed in 11. Add Jakarta artifacts (`jakarta.xml.bind-api` + `jaxb-runtime`; `jakarta.annotation-api`). `javax.annotation.processing.*` and `javax.annotation.processing.Generated` remain in the JDK |
| `new ScriptEngineManager().getEngineByName("nashorn")` | Removed in 15; returns `null`. Use `nashorn-core` or GraalJS |
| `field.setAccessible(true)` on JDK internals | Strong encapsulation (JEP 403, 17): `InaccessibleObjectException`. Use a supported API or newer library; `--add-opens` stopgap |
| `strictfp` | No effect since 17 (JEP 306); javac warns. Delete |

<a id="idioms"></a>
## Mechanical idioms: find and convert without changing behavior

Run this sweep on every refactor, modernization or review, not only an upgrade. A codebase on 25 can still contain pre-17 forms, often wrapped by the formatter. Grep instead of sampling. In `git grep -nE` use POSIX classes; `\s` and `\b` are not portable.

| Old form | `git grep -nE` pattern | Convert to |
|---|---|---|
| Literals concatenated across lines (google-java-format puts `+` at line start) | `'^[[:space:]]*\+[[:space:]]*"'` and `'"[[:space:]]*\+[[:space:]]*$'` | Text block, including annotation attributes (compile-time constants) |
| `instanceof` then a cast | `'instanceof [A-Z][[:alnum:]_.<>?]*\)'` | `instanceof T t` |
| Statement `switch` | `'^[[:space:]]*case [^>]*:[[:space:]]*$'` | `switch` expression (no `default` over enums/sealed types you own) |
| Single-letter or placeholder names | `'[^[:alnum:]_.][a-z][[:space:]]*->'`, `'\([a-z][0-9]?,[[:space:]]*[a-z][0-9]?\)[[:space:]]*->'`, `'[[:alnum:]_>] [a-z][[:space:]]*[=:;,)]'`, then `git grep -nw` for `tmp`, `res`, `obj`, `val`, `data` | A name for what the value holds, or a method reference. Skip allowed short names (`int i`, `catch (... e)`, domain `x`/`y`). Pin a bound parameter's external name before renaming |
| JSON or XML packed on one line | `'\\"[A-Za-z_]+\\"[[:space:]]*:'` (escaped JSON keys), `'"<[a-z?]'` (XML in a literal); also read existing text blocks | Indented text block when whitespace is insignificant to the consumer |
| `Collectors.toList()` | `'Collectors\.toList\(\)'` | `toList()` only when the result is never mutated |
| Manual close in `finally` | `'finally[[:space:]]*\{'`, then read the block | try-with-resources |

Only literal-only chains qualify; `"Indexed " + count + " docs"` is not one.

**Wrapped one-line prose: keep the value identical.** Many concatenated literals are one long sentence wrapped to fit the line length, not multi-line text. `\` joins lines, the space sits before it, and the closing delimiter is on the last content line:

```java
String before = "Search the catalog by keyword."
    + " Quote phrases such as \"red shoe\".";
String good = """
    Search the catalog by keyword. \
    Quote phrases such as "red shoe".""";
```

- Trailing spaces are stripped before escapes run, but a space before `\` survives. Common indentation is stripped; a leading space needs `\s`. `\"` is needed only for a quote before closing `"""`. Multi-line text uses a closing `"""` on its own line for the trailing newline.
- **Structured payloads: pretty-print only where whitespace carries no data** (JSON tokens, XML between elements for loaders such as Solr). Never reformat strings sent or compared verbatim: tool/API descriptions, golden files, signatures, `xml:space="preserve"`. Keep number tokens exact. Parse old and new and compare values (`json.loads(..., parse_float=str)` compares numbers as text), then run payload consumers.
- **Prove it.** Constants fold into the class file; compile before and after and compare (`javap -v` diff of `Utf8` entries, or assert equality in a test).

<a id="upgrade"></a>
## Upgrading code: a safe order

**Target.** Move LTS to LTS. A team on 17 can go straight to 25: one test round instead of two. Run CI on the newest non-LTS JDK too. **Libraries** other teams consume keep a lower minimum (often 17); if a newer API matters, ship a multi-release JAR (`META-INF/versions/N/`) or branch on `Runtime.version().feature()` instead of raising everyone's baseline.

Behavior-preserving changes first; tests passing between steps:

1. Raise `--release` or the toolchain; fix compile errors and new warnings (`-Xlint:all`). Remove removed APIs. Inspect artifacts with `jdeps --jdk-internals` and `jdeprscan --release N --for-removal`.
2. Mechanical idioms: diamond and `var` where obvious, enhanced `for`, try-with-resources, `instanceof` patterns, switch expressions, text blocks, `Stream.toList()` **only when the result is not mutated** (`Collectors.toList()` results often are).
3. Internal types: private records, enums for type codes, sealed hierarchies. A **public** class to record is a contract change; use step 4. Before converting, check no setters are used, no inheritance, all-fields `equals` matches intent, and frameworks support records.
4. Contract changes, called out and only when requested (otherwise offer with `@Deprecated` bridges): class to record, `null` to empty collection or `Optional`, `double` money to `BigDecimal`, `Date` to `java.time`, checked to unchecked exceptions.
5. Concurrency: blocking I/O pools to virtual threads (21+); review `synchronized` plus blocking when code **runs** on 21-23; `ThreadLocal` to `ScopedValue` (25).

OpenRewrite `org.openrewrite.java.migrate.UpgradeToJava21` and `UpgradeToJava25` automate much of steps 1-2.

# Java idioms, API cheat sheet, and before/after recipes

Target the project's `--release` (`../SKILL.md` Step 1). Snippets marked 21+ or 22+ need it.

## Modern language idioms

**Records: validate and copy in the compact constructor**
```java
record Customer(String name, List<String> tags) {
    Customer {
        Objects.requireNonNull(name, "name");
        tags = List.copyOf(tags);        // defensive, unmodifiable, rejects null
    }
}
```
Override `toString` for secrets; avoid array components (use `List` or override `equals`/`hashCode`).

**Sealed types: 17 uses an abstract method or visitor; 21+ uses exhaustive switch**
```java
sealed interface Shape permits Circle, Square {}
record Circle(double radius) implements Shape {}
record Square(double side) implements Shape {}

// 21+
static double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Square s -> s.side() * s.side();
    };
}
```
On 17 put `double area()` on the sealed interface. On 21+ omit `default`; add `case null -> throw ...` if null can reach the switch. An `instanceof` chain ending in `throw` is not checked.

**Enums with data and behavior; EnumMap/EnumSet instead of ordinal arrays**
```java
enum Status {
    OPEN, CLOSED;
    boolean isTerminal() { return this == CLOSED; }
}
EnumMap<Status, Integer> counts = new EnumMap<>(Status.class);
counts.merge(Status.OPEN, 1, Integer::sum);
```
Never persist or branch on `ordinal()`. `EnumSet.of/allOf/range`; `unmodifiableSet` is a read-only view.

**Switch expressions: assign once, no fall-through**
```java
enum Size { S, M, L }
String label = switch (size) { case S -> "small"; case M -> "medium"; case L -> "large"; };
int weight = switch (size) { case S -> 1; case M, L -> { int base = size == Size.M ? 2 : 3; yield base; } };
```
No `default` over an owned enum or sealed type; an arrow switch statement is not exhaustivity-checked.

**`instanceof` patterns and `var`**
```java
if (value instanceof Customer customer && !customer.tags().isEmpty()) {
    return customer.name();
}
var customer = new Customer("Ada", List.of("vip"));     // RHS shows type
var values = list.stream().map(String::strip).toList(); // obvious stream result
var broken = new ArrayList<>();                        // infers ArrayList<Object>
```
Use `var` locally when the RHS names the type; never fields, parameters or return types.

**Text blocks: wrapped prose and multi-line text**
```java
// BEFORE
String before = "Search the catalog by keyword."
    + " Quote phrases such as \"red shoe\".";
// GOOD: same value; `\` joins lines, space before it, close on the last line
String good = """
    Search the catalog by keyword. \
    Quote phrases such as "red shoe".""";
```
Closing `"""` on its own line adds a newline; common indent is stripped; leading space needs `\s`. Text blocks do not make SQL/JSON safe.

**try-with-resources, diamond, local records, static factories, builders**
```java
var reader = Files.newBufferedReader(path);
try (reader) { return reader.readLine(); }           // effectively final since 9
try (var in = Files.newInputStream(source); var out = Files.newOutputStream(target)) { in.transferTo(out); }
List<String> names = new ArrayList<>();              // diamond
record LineCount(String file, int count) {}          // local tuple with equals/toString
record Money(BigDecimal amount, Currency currency) {
    static Money of(String amount, Currency currency) { return new Money(new BigDecimal(amount), currency); }
}
Search search = Search.query("java").limit(5).order(SortOrder.NEWEST).build();
```
Name factories `of`, `from`, `valueOf`, `parse`, `getInstance`, `newInstance`. Records cover required components; a builder is for several optional parameters, not a 3-field record.

## JDK 9-17+ APIs instead of hand-rolled code

| Task | Use |
|---|---|
| Small immutable collections | `List.of`, `Set.of`, `Map.of`, `Map.entry` (9); `List.copyOf`, `Map.copyOf` (10); null-hostile |
| Mutable list from stream | `collect(Collectors.toCollection(ArrayList::new))`; `toList()` (16) is unmodifiable, allows nulls |
| Sorted stream prefix/suffix | `takeWhile`, `dropWhile`, `Stream.ofNullable` (9) |
| Null default | `Objects.requireNonNullElse(value, fallback)` (9) |
| Optional chains | `or` (9), `ifPresentOrElse` (9), `stream` (9), `orElseThrow()` (10), `isEmpty()` (11); `orElseGet` for lazy |
| Strings | `isBlank`, `strip` (Unicode-aware), `String.repeat(int)`, `lines` (11); `formatted` (15); `String.join`, `Collectors.joining`; `StringBuilder.repeat(CharSequence, int)` (21) |
| Files | `Files.readString`, `Files.writeString` (11), `Files.mismatch` (12); pass `StandardCharsets.UTF_8` where accepted |
| HTTP | `java.net.http.HttpClient` (11) with timeouts and `BodyHandlers` |
| Two aggregates in one pass | `Collectors.teeing` (12) |
| Compact display numbers | `NumberFormat.getCompactNumberInstance(locale, Style.SHORT)` (12); display only |
| Map updates | `computeIfAbsent`, `merge`, `compute` (8); atomic on `ConcurrentHashMap` |
| Enum collections | `EnumMap`, `EnumSet`; `EnumSet.range` for contiguous constants |
| Stack/queue | `ArrayDeque` (no nulls) |
| Comparators | `Comparator.comparing`, `thenComparing`, `reversed`, `nullsFirst` |
| Exact decimals | `BigDecimal` from `String`/`valueOf`, explicit `RoundingMode`, `compareTo` for equality |
| Time | `Instant`, `LocalDate`, `ZonedDateTime`, `Duration`, `DateTimeFormatter`; inject `Clock` |
| Hex and random | `HexFormat`, `RandomGenerator`/`RandomGeneratorFactory` (17) |
| Patterns and lists | `instanceof T t` (16), `Stream.toList` (16), `Stream.mapMulti` (16) |

## Streams

- Use streams for filter/map/collect pipelines; use a loop for checked exceptions, early exit, multiple accumulators, index math, or clarity.
- `map`/`filter` must be side-effect-free; `forEach` only for terminal reporting. `toList()` is unmodifiable and may contain nulls; `Collectors.toList()` mutability is unspecified; `toUnmodifiableList()` throws NPE on null.
- `toMap` throws on duplicate keys unless given a merge function. `groupingBy` takes a downstream collector. `mapMulti` emits 0..n elements; `teeing` computes two aggregates in one pass.
- `Gatherers` (24): `windowFixed`, `windowSliding`, `fold`, `scan`, `mapConcurrent`. `mapConcurrent`: bounded concurrency, ordered, no per-element timeout, first failure propagates.
- Parallel streams only for CPU-bound, large, independent work without shared mutable state or blocking I/O. They share the common ForkJoinPool; use virtual threads (21+) or `Gatherers.mapConcurrent` (24+).

```java
record Sale(String region, String product, int units, List<String> tags) {}
Map<String, Long> countByRegion = sales.stream()
        .collect(Collectors.groupingBy(Sale::region, Collectors.counting()));
Map<String, Integer> unitsByProduct = sales.stream()
        .collect(Collectors.toMap(Sale::product, Sale::units, Integer::sum));
List<String> tags = sales.stream().flatMap(sale -> sale.tags().stream()).distinct().toList();
List<Integer> doubled = values.stream().<Integer>mapMulti((value, out) -> {
    out.accept(value);
    out.accept(value * 2);
}).toList();
record Summary(long count, int total) {}
Summary summary = values.stream().collect(
        Collectors.teeing(Collectors.counting(), Collectors.summingInt(Integer::intValue), Summary::new));
```

## Optional

Return type only: not fields, parameters, map values or collection elements; never `Optional<List<T>>`. Use `Optional.ofNullable(x)` (not `Optional.of(null)`), `orElseThrow(() -> new NotFoundException(id))`, `orElseGet(() -> compute())`, `or`, `ifPresentOrElse`, `stream`. No bare `get()` in new code. `orElse(expensive())` is eager. For primitives use `OptionalInt`, `OptionalLong`, `OptionalDouble`.

## Exceptions, resources, logging

- Catch specific exceptions; no empty catch, `printStackTrace()` or `System.out` handling. Rethrow with cause: `throw new LoadingException("load " + path, e);`. Log once at the boundary.
- Ignored exception: name `ignored` (or `_` on 22+), comment why. `InterruptedException`: `Thread.currentThread().interrupt()` before translating, or propagate.
- No exceptions for control flow or expected "not found"; return `Optional` or a sealed result (`Success`/`Failure` records).
- `try-with-resources` for every `AutoCloseable`; separate resources with `;`. Suppressed exceptions are preserved. Manual cleanup failure: `primary.addSuppressed(cleanupFailure)` then throw `primary`.
- SLF4J: `private static final Logger log = LoggerFactory.getLogger(OrderService.class);` then `log.info("order {} placed for {}", orderId, customerId);` and `log.error("payment failed for order {}", orderId, e);` (throwable last, no concatenation). Guard expensive messages with `log.isDebugEnabled()`.
- JDK-only libraries: `System.Logger log = System.getLogger(name);` then `log.log(System.Logger.Level.WARNING, "retry {0} for order {1}", attempt, orderId);`.
- Never log passwords, tokens, full card numbers or PII; use IDs or last four. Clear MDC in `finally`; copy it to async tasks.

## Collections, generics, equality

- Defaults: `ArrayList`, `HashMap`, `HashSet`; `LinkedHashMap`/`LinkedHashSet` when order matters; `ArrayDeque`; `EnumMap`/`EnumSet`; `ConcurrentHashMap` for shared maps.
- Use `removeIf` instead of removing during iteration; use `Set` for membership in loops; `List.copyOf` for a snapshot (`Collections.unmodifiableList` is a live view).
- No raw types. PECS: producer `? extends T`, consumer `? super T`; comparators take `Comparator<? super T>`. `@SafeVarargs` only on static, final or private methods, and constructors; prefer `List<T>` parameters. Prefer `Class.cast` to unchecked casts.

```java
static <T> void copy(List<? super T> dst, List<? extends T> src) { for (T item : src) dst.add(item); }
static <T extends Comparable<T>> T max(List<T> values) { return values.stream().max(Comparator.naturalOrder()).orElseThrow(); }
@SafeVarargs
static <T> List<T> listOf(T... items) {
    List<T> result = new ArrayList<>(items.length);
    for (T item : items) result.add(item);
    return List.copyOf(result);
}
static <T> T castIfInstance(Object value, Class<T> type) { return type.isInstance(value) ? type.cast(value) : null; }
```
- `equals`: `instanceof` pattern plus significant fields; `hashCode` over the same immutable fields (records generate both). Never include mutable fields in hash-based collections; never expose secrets in `toString`. `Comparable` must agree with `equals`; build with `Comparator.comparing(...).thenComparing(...)`, never `a - b` (overflow).

## Money, numbers, time, I/O, security, performance

- Money: `BigDecimal` from `String`/`valueOf`; explicit `RoundingMode` on every division/rate; `compareTo` for equality (`2.0` vs `2.00`); normalize scale in a `Money` record; guard `Currency.getDefaultFractionDigits() < 0`. No `double`/`float`; `long` cents for fixed scale.
- Overflow: `Math.addExact`, `subtractExact`, `multiplyExact`, `negateExact`, `toIntExact`; `Math.clamp` (21); `floorDiv`/`floorMod` for negatives.
- Time: `Instant` for timestamps, `LocalDate` for dates, `ZonedDateTime` for zone rules, `Duration`/`Period`; `DateTimeFormatter` is immutable and thread-safe. Inject `Clock` (`Clock.systemUTC()` in production, fixed in tests). No `Date`/`Calendar`/`SimpleDateFormat`.
- I/O and network: `Path.of`; `Files.readString`/`writeString`; `Files.mismatch`; `Files.lines`/`list` streams need try-with-resources; close every stream, reader and `DirectoryStream`. `HttpClient` with timeouts and status handling. No blocking inside `synchronized` on runtime JDK 21-23 virtual threads.
- Security: no secrets in code, logs, `toString`, exceptions or committed config; validate inputs by allowlist (`Objects.requireNonNull`, length/range, regex); SQL only via `PreparedStatement` parameters; escape output for HTML/JS/URL; untrusted Java deserialization is unsafe (prefer JSON; else `ObjectInputFilter`); passwords use Argon2/bcrypt, not SHA-256/MD5.
- Performance smells (measure first): compile `Pattern` outside loops; `StringBuilder`/`String.join` for loop concat (single `+` fine since 9); primitives in hot loops; `Set.contains`, not `List.contains`; no stream per tight-loop item; bound collections/queries. `log.debug("..." + x)` is eager; use `{}`.

## Real code in eclipse.jdt.core

Files: `eclipse.jdt.core`.

| Pattern | Quote and file:line | Why |
|---|---|---|
| Record key | `record JrtModuleKey(File image, String moduleName, String classNameSubFolder) {}` (`JrtPackageFragmentRoot.java:53`) | `equals`/`hashCode` for free |
| Sealed, permits omitted | `abstract static sealed class SwitchTranslator` (`SwitchStatement.java:918`) | Final subtypes in the same file |
| Switch expression | `switch ((this.bits & OperatorMASK) >> SHIFT) { case AND_AND -> ...; ... }` (`BinaryExpression.java:1835-1839`) | Assigned once |
| Negated instanceof, early return | `if (!(node.getParent() instanceof Javadoc javaDoc) \|\| ...) return;` (`CommentsPreparator.java:798-800`) | Guard clause |
| `var` stream result | `var values = ((List<Expression>) arrayInitializer.expressions()).stream()...toList();` (`DOMToModelPopulator.java:793-794`) | Obvious type |
| `List.of` constants | `private static final List<Integer> ALL_VERSIONS = List.of(JLS2, ..., JLS26);` (`AST.java:622-623`) | Immutable registry |
| `Map.copyOf` snapshot | `return Map.copyOf(deduplicatedPackageInfo);` (`JarPackageFragmentRoot.java:484`) | Immutable copy |
| `computeIfAbsent` grouping | `groupedProblems.computeIfAbsent(categorizedProblem.getMarkerType(), key -> new ArrayList<>()).add(...);` (`ReconcileWorkingCopyOperation.java:216`) | Atomic bucket creation |
| `EnumSet.range` + view | `EnumSet.range(SourceVersion.RELEASE_0, SourceVersion.latest()); ... Collections.unmodifiableSet(enumSet);` (`EclipseCompiler.java:54-56`) | Range plus read-only view |
| `Stream.toList` | `...map(sf -> sf.sourceLocation.sourceFolder).distinct().toList();` (`AbstractImageBuilder.java:466-469`) | Unmodifiable result |
| try-with-resources | `try (InputStream is = jar.getInputStream(mfEntry)) { return new Manifest(is); }` (`JarPackageFragmentRoot.java:448-451`); `try (InputStream input = connection.getInputStream()) { }` (`JavaElement.java:766-770`) | Closes on early return |
| AutoCloseable cancel | `public void close() { ... this.processingTask.cancel(true); }` (`ProcessTaskManager.java:169-174`) | Close cancels work |
| Cause preserved | `new Status(..., "Problems while saving timestamps", e); throw new CoreException(status);` (`DeltaProcessingState.java:586-588`) | Original cause kept |
| addSuppressed cleanup | `try { shutdown(); } catch (RuntimeException e2) { e.addSuppressed(e2); } throw e;` (`JavaModelManager.java:5567-5572`) | Cleanup failure attached |
| Checked exception preserved | `public static <T, E extends Exception> T callReadOnly(JavaCallable<T, E> callable) throws E` (`JavaCore.java:6223-6225`) | Caller's type flows |
| Bounded generic cast | `Optional.of(node).filter(c::isInstance).map(c::cast)` (`Aligner.java:173-174`) | No unchecked cast |
| PECS comparator | `private static <T> boolean sortedArrayContains(T[] array, T element, Comparator<? super T> comparator)` (`ReferenceCollection.java:152-156`) | Comparator consumes T |
| Restore interrupt, then cancel | `catch (InterruptedException e) { Thread.currentThread().interrupt(); throw new OperationCanceledException(); }` (`PatternSearchJob.java:194-196`) | Interrupt status survives |
| Pool shutdown in finally | `finally { forkJoinPool.shutdown(); }` (`JavaModelManager.java:4878-4880`) | Always reaches terminal state |
| ConcurrentHashMap compute | `packageCache.compute(this.zipFilename, (zipFileName, cacheEntry) -> { ... });` (`ClasspathJar.java:83-86`) | Atomic entry replacement |
| Builder named factories | `public static Builder discardingOriginalImports()` / `preservingOriginalImports()` (`ImportRewriteConfiguration.java:206-208, 262`) | Names encode option set |
| equals with pattern | `if (!(o instanceof SourceRefElement other)) return false; return this.occurrenceCount == other.occurrenceCount && super.equals(o);` (`SourceRefElement.java:94-98`) | Early return, no cast |

## More real-world examples (Eclipse platform, Java 21)

| Example | Quote and file:line | Takeaway |
|---|---|---|
| Sealed selector AST | `sealed interface Selector permits ...`; `record ElementType(String localName) implements Selector` (`Selectors.java:42,72`) | Closed selector AST |
| Text block for preview source | `return """ if (isValid \|\| (i != 1)) { ... } """;` (`MergeConditionalBlocksCleanUp.java:85`) | Readable generated Java preview |
| `getFirst`/`getLast` | `fReplaceList.getFirst()` / `getLast()` (`SequentialRewriteTextStore.java:90-91`) | No size arithmetic |
| Dedicated daemon pool + shutdown | `newFixedThreadPool(parallelism, daemonFactory)`; `shutdownNow()` (`JavaCodeMiningExecutor.java:38-56, 57-70`) | Dedicated pool, shut down |
| DirectoryStream in try-with-resources | `try (DirectoryStream<Path> stream = ...)` (`RegistrationWindows.java:165`) | Closes directory handle |
| EnumMap snapshot | `new EnumMap<>(SearchOptions.class)` (`FindReplaceLogic.java:95`) | Typed enum-keyed snapshot |
| LinkedHashMap for order | `LinkedHashMap<String, String> props = new LinkedHashMap<>(); // keeps order` (`DesktopFileWriter.java:208`) | Preserves output order |
| `.formatted` in log message | `"...'%s'...".formatted(...), e` (`SemanticHighlightingReconciler.java:412`) | `ILog.error` takes no format args |

Rows 1,3,5,6,7: `eclipse.platform.ui/bundles/`; 2,4,8: `eclipse.jdt.ui/org.eclipse.jdt.ui/ui/`. **Build:** `org.eclipse.jface/.settings/org.eclipse.jdt.core.prefs` sets `compiler.release`, `incompleteEnumSwitch=error`, `APILeak=warning`; `junit5.runtime/pom.xml` has `<release>8</release>`, main code 21. Per-artifact baseline.

## Mechanical grep sweep

| Old form | `git grep -nE` pattern | Convert to |
|---|---|---|
| Literals split across lines | `'^[[:space:]]*\+[[:space:]]*"'`, `'"[[:space:]]*\+[[:space:]]*$'` | Text block with the same value |
| `instanceof` then cast | `'instanceof [A-Z][[:alnum:]_.<>?]*\)'` | `instanceof T t` |
| Statement switch | `'^[[:space:]]*case [^>]*:[[:space:]]*$'` | Switch expression; no `default` over owned enums/sealed |
| Placeholder names | `'[^[:alnum:]_.][a-z][[:space:]]*->'`, `'\([a-z][0-9]?,[[:space:]]*[a-z][0-9]?\)[[:space:]]*->'`, then `git grep -nw` for `tmp`, `res`, `obj`, `val`, `data` | A name for what the value holds, or a method reference |
| JSON/XML on one line | `'\\"[A-Za-z_]+\\"[[:space:]]*:'`, `'"<[a-z?]'` | Indented text block only when whitespace is insignificant |
| `Collectors.toList()` | `'Collectors\.toList\(\)'` | `toList()` only when the result is never mutated |
| Manual close in `finally` | `'finally[[:space:]]*\{'` | try-with-resources |

## Anti-patterns quick list

- Empty catch; `printStackTrace()`; log-and-rethrow; swallowed `InterruptedException`; broad `catch (Exception)`.
- `Optional` fields/parameters/elements; bare `get()`; `orElse(expensive())`; `Optional<List<T>>`.
- `new BigDecimal(double)`; `double` money; static `SimpleDateFormat`; mutable `Date`/`Calendar`.
- `List.of`/`copyOf`/`Map.of` nulls; `toList()` then mutate; `unmodifiableList` as snapshot; remove while iterating.
- `==` on boxed types; `a - b` comparator; `equals` without `hashCode`; mutable fields in `hashCode`; secrets in `toString`.
- Raw types; unchecked casts; missing `@SafeVarargs`; arrays as API; mutable static state; non-exhaustive switch statement; `default` hiding new variants; persisted `ordinal()`.
- Regex compile or string concat in loops; stream per iteration; `List.contains` in loop; unbounded caches/queries; parallel streams with shared state or blocking.
- Renaming a bound parameter without pinning `@RequestParam`/`@JsonProperty`; record component rename as a refactor.
- Logging secrets/PII; SQL concat; Java serialization of untrusted bytes; hardcoded credentials.

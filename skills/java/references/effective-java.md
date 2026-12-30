# Effective Java (3rd ed.) for Java 17 / 21 / 25

The 3rd edition (2018) targets Java 9. Most advice holds; some items are better served by newer features. Each of the 90 items has a status and a short note. A map for applying the principles, not a substitute for the book.

**Applies**: follow as written. **Refined**: the principle stands, but a newer feature is the preferred way to honor it. **Superseded**: the language or JDK now solves the problem; follow the modern route. Cite `EJ <n>` only when non-obvious.

<a id="ch2"></a>
## Creating and destroying objects

| # | Item | Status | Modern note |
|---|---|---|---|
| 1 | Static factory methods instead of constructors | Applies | Use names `of`, `from`, `valueOf`, `parse`, `getInstance`, `newInstance`. Records may add factories beside the canonical constructor; a sealed interface factory returns the right subtype. |
| 2 | Builder for many constructor parameters | Refined | Records cover required fields. Builder only for several optional parameters, or a record with withers; not on a 3-field record. |
| 3 | Singleton via private constructor or enum | Refined | Single-element enum is the most robust standalone singleton. In DI code let the container own it (EJ 5); static singletons are hard to stub. |
| 4 | Noninstantiable utility class with private constructor | Applies | Private constructor prevents instantiation and subclassing. No modern-Java change. |
| 5 | Dependency injection over hardwiring resources | Applies | Pass dependencies through constructors or parameters so tests and callers can substitute them. |
| 6 | Avoid unnecessary objects | Applies | Precompile hot-path `Pattern`s (`String.matches` recompiles each call); avoid boxing in loops (`Long sum` to `long`); never pool cheap objects or virtual threads. |
| 7 | Eliminate obsolete object references | Applies | Clear stale entries in long-lived arrays, maps and caches; let scopes end lifetimes where possible. |
| 8 | Avoid finalizers and cleaners | Applies | Finalization deprecated for removal (JEP 421, 18); never override `finalize()`. Implement `AutoCloseable`; `Cleaner` only as a safety net. |
| 9 | try-with-resources over try-finally | Applies | Effectively-final resources in the list (`try (in)`) since 9. `ExecutorService` is `AutoCloseable` since 19; `close()` waits. Suppressed exceptions are kept. |

<a id="ch3"></a>
## Methods common to all objects

| # | Item | Status | Modern note |
|---|---|---|---|
| 10 | Obey the `equals` contract | Refined | A record generates `equals` over all components. Hand-written equals uses `o instanceof Point p && x == p.x && y == p.y`. Array components compare by reference; use `List` or override. |
| 11 | Override `hashCode` with `equals` | Refined | Records generate it. `Objects.hash` is fine outside hot paths; never include mutable fields in hash-based collections. |
| 12 | Always override `toString` | Refined | Records generate `toString`; override it when a component is sensitive (passwords, tokens, PII). |
| 13 | Override `clone` judiciously | Applies | Do not implement `Cloneable`. Use copy constructors or static factories, `List.copyOf`, or share immutable instances. |
| 14 | Consider implementing `Comparable` | Refined | Use `Comparator.comparing(Person::lastName).thenComparing(Person::firstName)`; never `a - b` (overflow). Records can implement `Comparable` with a static comparator. |

<a id="ch4"></a>
## Classes and interfaces

| # | Item | Status | Modern note |
|---|---|---|---|
| 15 | Minimize accessibility | Applies | Package-private by default. JPMS `exports` gives a hard library boundary; sealed hierarchies expose only known implementations. |
| 16 | Accessor methods, not public fields | Refined | Records are the sanctioned exception (`point.x()`); override an accessor for a defensive copy. Do not name record accessors `getX()`. |
| 17 | Minimize mutability | Refined | Records plus `List.copyOf`/`Map.copyOf` in the compact constructor cover most values; withers return copies; both reject null. |
| 18 | Composition over inheritance | Applies | Prefer composition. Inherit only with documented extension points; wrappers expose fewer coupling points. |
| 19 | Design and document for inheritance, or prohibit it | Refined | Prohibit with `final` or limit subtypes with `sealed ... permits`; records are implicitly final. Never call overridable methods from constructors. |
| 20 | Interfaces over abstract classes | Applies | Default methods provide skeletal implementations; sealed interface plus records is the modern sum type. |
| 21 | Design interfaces for posterity | Applies | Adding a default method can still break implementers; a new sealed variant is a compile error everywhere it matters. |
| 22 | Interfaces only to define types | Applies | No constant-only interfaces; use an enum or a class. |
| 23 | Class hierarchies over tagged classes | Superseded | Use a sealed interface with record implementations and exhaustive pattern `switch` (21+); worked example A. |
| 24 | Static member classes over nonstatic | Refined | Nested records/enums/interfaces are implicitly static; inner classes capture the outer instance and leak. Local records make good tuples. |
| 25 | One top-level class per source file | Applies | Keep one public top-level type per file; use nested or local types for helpers. |

<a id="ch5"></a>
## Generics

| # | Item | Status | Modern note |
|---|---|---|---|
| 26 | Do not use raw types | Applies | Raw types discard generic checks; use parameterized types everywhere. |
| 27 | Eliminate unchecked warnings | Applies | Fix or suppress at the narrowest scope with `@SuppressWarnings` and a comment proving safety. |
| 28 | Lists over arrays | Applies | Arrays are covariant and reified; generics invariant and erased. Return `List.of/copyOf`, not arrays. |
| 29 | Favor generic types | Applies | Generic records work: `record Pair<A, B>(A first, B second)`; record patterns infer type arguments. |
| 30 | Favor generic methods | Applies | Use generic static utilities with bounded type parameters rather than casts. |
| 31 | Bounded wildcards for API flexibility (PECS) | Applies | Producer `? extends T`, consumer `? super T`; comparator parameters take `Comparator<? super T>`. |
| 32 | Combine generics and varargs judiciously | Applies | `@SafeVarargs` on safe generic varargs (private instance methods since 9); prefer `List<T>` parameters. |
| 33 | Typesafe heterogeneous containers | Applies | Use `Class<T>` keys with a checked cast; no modern-Java change. |

<a id="ch6"></a>
## Enums and annotations

| # | Item | Status | Modern note |
|---|---|---|---|
| 34 | Enums instead of int constants | Refined | Enum switch expressions are exhaustive without `default`, so adding a constant breaks compilation; prefer that to constant-specific bodies when behavior lives outside. |
| 35 | Instance fields instead of ordinals | Applies | Never derive data from `ordinal()`; store an explicit field or use `EnumMap`. |
| 36 | `EnumSet` instead of bit fields | Applies | `EnumSet.of(...)`; unmodifiable via `Collections.unmodifiableSet(enumSet)` (view) or `Set.copyOf` for a copy. |
| 37 | `EnumMap` instead of ordinal indexing | Applies | `EnumMap<Status, V>` is fast and type-safe. |
| 38 | Extensible enums via interfaces | Applies | Use when the set is open; if closed, prefer a sealed interface. |
| 39 | Annotations over naming patterns | Applies | Keep metadata in annotations, not method-name prefixes. |
| 40 | Consistently use `@Override` | Applies | Also on record accessor overrides and default-method overrides. |
| 41 | Marker interfaces to define types | Applies | A sealed marker interface additionally closes the set. |

<a id="ch7"></a>
## Lambdas and streams

| # | Item | Status | Modern note |
|---|---|---|---|
| 42 | Lambdas over anonymous classes | Applies | Name lambda parameters for what they hold (`order -> order.total()`); `_` (22+) for unused. Prefer a method reference when it reads as well. |
| 43 | Method references over lambdas | Applies | `Order::isPaid` carries the meaning without a parameter name; use when clearer than a lambda. |
| 44 | Favor standard functional interfaces | Applies | Use `Function`, `Predicate`, `Supplier` and friends; define a dedicated interface only with a semantic contract. |
| 45 | Use streams judiciously | Refined | `toList()` (16), `mapMulti` (16) and gatherers (24: `windowFixed`, `windowSliding`, `fold`, `scan`, `mapConcurrent`) replace many loops. Keep loops for checked exceptions, early exits, multiple accumulators. |
| 46 | Side-effect-free functions in streams | Applies | `forEach` is for terminal reporting, not computation. `toMap(k, v, merge)`; without merge duplicates throw `IllegalStateException`. `Collectors.teeing` gets two aggregates in one pass. |
| 47 | Collection over Stream as a return type | Applies | Return `Collection`/`List`; a `Stream` is single-use and not a collection. |
| 48 | Caution with parallel streams | Applies | For blocking I/O use virtual threads (or `Gatherers.mapConcurrent` on 24+), not `parallel()`; parallel streams share the common ForkJoinPool. |

<a id="ch8"></a>
## Methods

| # | Item | Status | Modern note |
|---|---|---|---|
| 49 | Check parameters for validity | Refined | `Objects.requireNonNull(x, "x")`, `Objects.checkIndex(i, n)`, `checkFromToIndex`. Validate in record compact constructors; flexible constructor bodies (25) validate before `super(...)`. |
| 50 | Defensive copies when needed | Refined | `List.copyOf` is cheap for immutable lists; copy before validating (TOCTOU). `java.time` types are immutable; `Date` is not. |
| 51 | Design method signatures carefully | Refined | At most four parameters; long same-typed lists become a parameter record; prefer interface types; a two-element enum beats a boolean. |
| 52 | Use overloading judiciously | Applies | Avoid ambiguous overloads such as `m(null)`; prefer distinct names. |
| 53 | Use varargs judiciously | Applies | Reserve for genuinely variable-arity APIs; not for performance. |
| 54 | Return empty collections, not null | Applies | `List.of()`, `Set.of()`, `Map.of()` avoid null checks at every caller. |
| 55 | Return optionals judiciously | Refined | Return type only, not fields/parameters/map values/elements; never wrap collections. Use `orElseThrow`, `or`, `stream`, `ifPresentOrElse`. `orElse(expensive())` is eager; use `orElseGet`. |
| 56 | Write doc comments for all exposed API | Refined | Markdown doc comments `///` on 23+; `{@snippet}` (18+) for examples. Document thread-safety and `@throws`. |

<a id="ch9"></a>
## General programming

| # | Item | Status | Modern note |
|---|---|---|---|
| 57 | Minimize local variable scope | Applies | Declare near first use; pattern variables have narrow scope by construction. |
| 58 | for-each over traditional for | Applies | Use enhanced for; `_` (22+) for an unused loop variable. |
| 59 | Know and use the libraries | Refined | Use `String.isBlank/strip/lines/repeat/formatted`, `Files.readString/writeString`, `HttpClient`, `List/Set/Map.of`, `Map.entry`, `Math.clamp` (21), `StringBuilder.repeat(CharSequence, int)` (21), `HexFormat`, `RandomGenerator`, `SequencedCollection` (21), `Stream.gather` (24). |
| 60 | Avoid float and double for exact answers | Applies | `BigDecimal` from `String`/`valueOf`, explicit `RoundingMode`; `compareTo` for numeric equality, `equals` separates `2.0` from `2.00`; or `long` cents. |
| 61 | Prefer primitives over boxed primitives | Applies | `==` on `Integer` compares references (cached -128..127); unboxing null throws NPE. Primitive patterns are preview 25+. |
| 62 | Avoid strings where other types fit | Refined | Small value records (`record OrderId(String value)`) validate and stop argument swaps. |
| 63 | Beware string concatenation performance | Refined | Single-expression `+` compiles to `invokedynamic` concatenation (9+) and is fine; loops need `StringBuilder`, `String.join` or `Collectors.joining`. |
| 64 | Refer to objects by interfaces | Refined | Use `SequencedCollection`/`SequencedSet`/`SequencedMap` (21) when encounter order is part of the contract. |
| 65 | Interfaces over reflection | Applies | Prefer `ServiceLoader`, method handles or plain interfaces; reflection breaks under strong encapsulation (17+) and native images. |
| 66 | Native methods judiciously | Refined | FFM API (final 22) supersedes JNI; JNI warns from 24 without `--enable-native-access` (JEP 472). |
| 67 | Optimize judiciously | Applies | Measure first; clear code beats micro-optimization; use JMH for benchmarks. |
| 68 | Adhere to generally accepted naming conventions | Applies | Record components named like fields (`amount`, not `getAmount`); type parameters `T/E/K/V`; variables and bindings say what they hold. Loop indexes, caught exceptions, domain coordinates may stay one letter. |

<a id="ch10"></a>
## Exceptions

| # | Item | Status | Modern note |
|---|---|---|---|
| 69 | Exceptions only for exceptional conditions | Applies | No exceptions for loop control or expected "not found"; return `Optional` or a sealed result type. |
| 70 | Checked for recoverable, runtime for programming errors | Applies | Lean unchecked where the codebase does; document it. A sealed `Result` (`Success`/`Failure`) replaces checked exceptions for expected failures. |
| 71 | Avoid unnecessary checked exceptions | Applies | Do not force callers to handle what they cannot fix; translate at the right boundary. |
| 72 | Favor standard exceptions | Applies | `IllegalArgumentException`, `IllegalStateException`, `NoSuchElementException`, `UnsupportedOperationException`; add custom types only when the domain needs them. |
| 73 | Throw exceptions appropriate to the abstraction | Applies | Wrap with context and cause at the layer boundary. |
| 74 | Document all exceptions thrown | Applies | Document unchecked exceptions too where they matter; use `@throws`. |
| 75 | Include failure-capture information in detail messages | Applies | Include offending values (never secrets or PII). Helpful NPE messages (JEP 358, on by default since 15) name the null expression. |
| 76 | Strive for failure atomicity | Applies | Validate before mutating; defensive copies; roll back on failure. |
| 77 | Do not ignore exceptions | Applies | Intentionally ignored: name `ignored` (or `_` on 22+) and comment why; restore interrupt. Never `printStackTrace()` as handling. |

<a id="ch11"></a>
## Concurrency

| # | Item | Status | Modern note |
|---|---|---|---|
| 78 | Synchronize access to shared mutable data | Applies | Guard reads and writes with the same lock; prefer immutability and `java.util.concurrent` (`java-concurrency`). |
| 79 | Avoid excessive synchronization | Refined | Never call alien methods under a lock. On runtime 21-23, blocking inside `synchronized` pins virtual threads; use `ReentrantLock` (fixed 24). |
| 80 | Executors, tasks and streams over threads | Refined | Blocking I/O fan-out on 21+: `Executors.newVirtualThreadPerTaskExecutor()`, one virtual thread per task, no pooling; platform pools for CPU-bound. `StructuredTaskScope` preview through 27. Worked example D. |
| 81 | Prefer concurrency utilities to `wait`/`notify` | Applies | Use `java.util.concurrent` (`ExecutorService`, `ConcurrentHashMap`, latches, queues) instead of `wait`/`notify`. |
| 82 | Document thread safety | Applies | State in Javadoc whether a class is thread-safe, not thread-safe, or conditionally thread-safe; document locking. |
| 83 | Use lazy initialization judiciously | Refined | Holder-class idiom for static fields; double-checked locking with `volatile` for instance fields. `StableValue`/`LazyConstant` preview through 27. |
| 84 | Do not depend on the thread scheduler | Applies | Do not use `Thread.yield`, priorities or timing to fix races; use synchronization and latches. |

<a id="ch12"></a>
## Serialization

| # | Item | Status | Modern note |
|---|---|---|---|
| 85 | Prefer alternatives to Java serialization | Applies | Use JSON (Jackson), protobuf or Avro. For untrusted data configure an `ObjectInputFilter` (JEP 290/415). |
| 86 | Implement `Serializable` with great caution | Applies | Private fields become public API forever. Records reduce risk: the serialized form is the components. |
| 87 | Consider a custom serialized form | Applies | Choose the serialized representation independently of the internal one. |
| 88 | Write `readObject` defensively | Refined | Records deserialize through the canonical constructor, so compact-constructor validation runs; safer than classes. |
| 89 | For instance control, prefer enum types to `readResolve` | Applies | Enum constants keep identity across serialization; no `readResolve` needed. |
| 90 | Consider serialization proxies instead of serialized instances | Refined | A private nested record makes a natural serialization proxy; usually just make the type a record. |

<a id="worked"></a>
## Worked examples

### A. EJ 23: tagged class to sealed interface plus records (21+)

```java
// GOOD: each variant carries only its data; no default, so adding Triangle breaks compilation
sealed interface Shape permits Circle, Rectangle {}
record Circle(double radius) implements Shape {
    Circle { if (radius <= 0) throw new IllegalArgumentException("radius must be > 0: " + radius); }
}
record Rectangle(double width, double height) implements Shape {}

static double area(Shape shape) {
    return switch (shape) {
        case Circle(var radius) -> Math.PI * radius * radius;
        case Rectangle(var width, var height) -> width * height;
    };
}
```

A BAD tagged class stores a kind tag, fields for every variant and a switch on the tag; it allows an illegal CIRCLE with a width. On **17** put `double area()` on the sealed interface, or use a visitor when behavior lives outside. An `instanceof` chain ending in `throw new AssertionError(shape)` is not checked: a new variant reaches the `throw` at runtime.

### B. EJ 10/11/12/16/17: hand-written value class to record

```java
// BAD (and buggy): missing hashCode breaks HashSet/HashMap; mutable list leaks
public final class Order {
    private final String id;
    private final List<LineItem> items;
    public Order(String id, List<LineItem> items) { this.id = id; this.items = items; }
    public List<LineItem> getItems() { return items; }
    @Override public boolean equals(Object o) {
        return o instanceof Order other && id.equals(other.id) && items.equals(other.items);
    }
    // no hashCode!
}

// GOOD: generated accessors, equals, hashCode, toString; validation and copies on construction
public record Order(OrderId id, List<LineItem> items) {
    public Order {
        Objects.requireNonNull(id, "id");
        items = List.copyOf(items);
        if (items.isEmpty()) throw new IllegalArgumentException("order " + id + " has no items");
    }
    public BigDecimal total() {
        return items.stream().map(LineItem::subtotal).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

`OrderId` and `LineItem` are validated records too. Use for **new** types or when an API change is requested. Converting a public class renames getters (`getItems()` to `items()`) and removes setters; offer it as a contract change with a migration path. No records for identity semantics, mutable state, hidden representation, or JPA entities.

### C. EJ 49: validation before `super(...)` (25)

```java
// 25+ (JEP 513): statements before super(...) can validate and assign own blank fields
final class SavingsAccount extends Account {
    private final BigDecimal rate;
    SavingsAccount(String id, BigDecimal rate) {
        if (id == null || !id.startsWith("SAV-")) throw new IllegalArgumentException("not a savings id: " + id);
        this.rate = rate;                   // allowed: field has no initializer
        super(id);
    }
}
```

Before 25, validation happened inside `super(requireValidId(id))`. The prologue cannot read `this` and may assign only fields **without an initializer**; `private int n = 1;` then `this.n = v;` before `super()` fails ("assignment to initialized field ...").

### D. EJ 80: blocking I/O fan-out with a deadline (21+)

```java
final class QuoteService implements AutoCloseable {
    interface Supplier { BigDecimal quote(String sku) throws Exception; }
    private final ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();  // long-lived
    private final List<Supplier> suppliers;
    QuoteService(List<Supplier> suppliers) { this.suppliers = List.copyOf(suppliers); }

    List<BigDecimal> quotes(String sku, Duration timeout) throws InterruptedException {
        List<Callable<BigDecimal>> calls = suppliers.stream()
                .<Callable<BigDecimal>>map(supplier -> () -> supplier.quote(sku))
                .toList();
        // invokeAll waits for all or the deadline, then cancels the rest
        List<Future<BigDecimal>> futures = executor.invokeAll(calls, timeout.toMillis(), TimeUnit.MILLISECONDS);
        return futures.stream()
                .filter(future -> future.state() == Future.State.SUCCESS)    // Future.state(): Java 19+
                .map(Future::resultNow)
                .toList();                                              // failures/timeouts dropped
    }

    @Override public void close() {                             // at shutdown
        executor.shutdownNow();                                 // interrupt stragglers
        try {
            if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
                System.getLogger(QuoteService.class.getName())
                        .log(System.Logger.Level.WARNING, "supplier calls still running at shutdown");
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();                 // close() should not throw it
        }
    }
}
```

BAD alternative: a guessed `newFixedThreadPool(50)` that is never shut down, `get()` without timeout (one slow supplier blocks all), and one failure fails the whole loop.

Why not a per-call executor? `close()` waits for tasks, and on 25 also for tasks `invokeAll` already cancelled (21 returns early), so a client ignoring interrupts defeats the deadline. The deadline bounds caller latency, not resource use: cancelled calls keep running. Avoid `f.get(2, SECONDS)` in a loop (worst case N x 2s). Use a `Semaphore` for rate-limited downstreams, or `Gatherers.mapConcurrent` on 24+ (no per-element timeout). The filter drops failures; log them and set client timeouts.

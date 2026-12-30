# FFM (Foreign Function & Memory API)

Final in JDK 22 (JEP 454), package `java.lang.foreign`. Preview/incubator in 17-21 with different APIs and `--enable-preview`; do not use there in production. Examples compiled with `javac --release 22` on JDK 26.0.2.1 and run on Temurin 22.0.1 and 26.0.2.1 (macOS arm64) unless noted.

## When FFM fits

- Java 22+ (especially 25 LTS) calling a C ABI library (libc, SQLite, zlib) without C glue.
- Bounded native memory via `Arena` instead of `malloc`/`free`.
- Not for C++ objects, overloads, exceptions, templates, or C++ ABI: keep a JNI C/C++ shim.
- Not for Java 17/21 projects: use JNA or JNI there.

## Minimal example: libc calls (verified)

```java
import java.lang.foreign.*;
import java.lang.invoke.*;

public class LibcDemo {
    static final Linker LINKER = Linker.nativeLinker();
    static final MethodHandle STRLEN = LINKER.downcallHandle(
        LINKER.defaultLookup().find("strlen").orElseThrow(),
        FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS));
    static final MethodHandle GETPID = LINKER.downcallHandle(
        LINKER.defaultLookup().find("getpid").orElseThrow(),
        FunctionDescriptor.of(ValueLayout.JAVA_INT));
    static final MethodHandle ABS = LINKER.downcallHandle(
        LINKER.defaultLookup().find("abs").orElseThrow(),
        FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.JAVA_INT));

    public static void main(String[] args) throws Throwable {
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment hello = arena.allocateFrom("hello");
            long len = (long) STRLEN.invokeExact(hello); // 5
            int pid = (int) GETPID.invokeExact();
            int seven = (int) ABS.invokeExact(-7);
        }
    }
}
```

- Keep `MethodHandle`s and lookups in `static final` fields, not inside methods or loops.
- Call `invokeExact` with the exact return/parameter types: `(long) STRLEN.invokeExact(seg)`, not `int`. Mismatch throws `WrongMethodTypeException`.
- Type mapping: C `int` -> `JAVA_INT`, `long` -> `JAVA_LONG` (C `long` is 32-bit Windows, 64-bit Unix; prefer `int32_t`/`int64_t` in your C), `double` -> `JAVA_DOUBLE`, `size_t`/`uint64_t` -> `JAVA_LONG`, pointer -> `ValueLayout.ADDRESS`, `bool` -> `JAVA_BOOLEAN` (1 byte; assert match in C).
- Restricted access is checked when the handle or lookup is created, not on each invoke.
- Compile with `--release 22` (or 25), run on JDK >= 22.

## Arenas and lifetime

| Arena | Threads | Lifetime | Use |
|---|---|---|---|
| `Arena.ofConfined()` | One thread only | Explicit `close()` | Default per method/request |
| `Arena.ofShared()` | Multiple threads | Explicit `close()` after all users finish | Shared buffers, cross-thread structures |
| `Arena.ofAuto()` | Any | Closed by GC | Avoid in hot paths; non-deterministic |
| `Arena.global()` | Any | Never closed | Process-lifetime data |

- Prefer `try (Arena arena = Arena.ofConfined()) { ... }`. Segments are invalid after `close()`.
- Access after close throws `IllegalStateException: Already closed` (verified).
- Access from a non-owning thread on a confined arena throws `WrongThreadException: Attempted access outside owning thread` (verified). Use `ofShared()` or per-thread arenas.
- Never return a `MemorySegment` from a method whose arena is local; copy out with `toArray`/`getString` first.
- With `ofShared()`, stop all users before `close()`; do not close from inside a callback or while another thread is inside the arena.
- `global()` never frees: only for process-lifetime state, not per-request data.

## Pointers from C and C strings

Pointers returned by C (`char*`, `void*`) are `ADDRESS` segments with `byteSize == 0`; `reinterpret` before reading. Upcall pointer args behave the same (verified).

```java
// C: const char *demo_version(void) { return "1.2.3"; }
MethodHandle version = LINKER.downcallHandle(
    lookup.find("demo_version").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.ADDRESS));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment p = (MemorySegment) version.invokeExact(); // p.byteSize() == 0
    // p.getString(0) throws IndexOutOfBoundsException
    String s = p.reinterpret(32).getString(0); // known bound, NUL-terminated UTF-8
}
```

- `getString(offset)` reads NUL-terminated UTF-8; `getString(offset, Charset)` for other encodings. FFM cannot know the real allocation size: choose a bound you know, or call C `strlen` first, then `reinterpret(len)` and `getString(0)`.
- `p.reinterpret(Long.MAX_VALUE)` disables bounds checks; only for a trusted NUL-terminated string, never general buffers.
- Strings into C: `arena.allocateFrom("text")` gives UTF-8 plus NUL; `arena.allocateFrom("text", StandardCharsets.ISO_8859_1)` for others.

## Struct layout and field access (verified)

C struct: `typedef struct Point { int x; double y; } Point;`

```java
static final StructLayout POINT = MemoryLayout.structLayout(
    ValueLayout.JAVA_INT.withName("x"),
    MemoryLayout.paddingLayout(4),          // int ends at 4; double aligns to 8
    ValueLayout.JAVA_DOUBLE.withName("y"));
static final VarHandle POINT_X = POINT.varHandle(MemoryLayout.PathElement.groupElement("x"));
static final VarHandle POINT_Y = POINT.varHandle(MemoryLayout.PathElement.groupElement("y"));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment point = arena.allocate(POINT);  // 16 bytes, uninitialized
    POINT_X.set(point, 0L, 3);
    POINT_Y.set(point, 0L, 4.0);
    int x = (int) POINT_X.get(point, 0L);
    double y = (double) POINT_Y.get(point, 0L);
    // pass `point` itself as the ADDRESS argument to a Point* parameter
}
```

- `MemoryLayout.structLayout` does not insert padding for you; add `paddingLayout` and assert `POINT.byteSize()` against C `sizeof` (e.g. in a test).
- `Arena.allocate` does not zero memory: write every field before reading or passing the struct to C; use `point.fill((byte) 0)` first only if C needs zeroed padding/fields.
- Access fields through `varHandle(MemoryLayout.PathElement.groupElement("name"))` at offset `0L`; for arrays of structs use `i * POINT.byteSize()` or `sequenceLayout` with `arrayElementVarHandle`.
- Never use hand-computed offsets without a size/offset test; wrong offsets corrupt memory silently.
- Passing structs by pointer (`Point*`) is portable; structs by value depend on platform ABI classification. Prefer a pointer-based C shim.
- `unionLayout` exists; read only the active member; explicit size.
- `ValueLayout.JAVA_INT` uses native byte order; use `_UNALIGNED` variants or `withOrder(ByteOrder.BIG_ENDIAN)` when C layout is packed/unaligned or non-native. Never mix native and file byte orders implicitly.

## Arrays, buffers, and copies (verified)

```java
// C: long sum_ints(const int *values, size_t count);
// C: void fill_ints(int *out, size_t count, int start);
MethodHandle sumInts = LINKER.downcallHandle(lookup.find("sum_ints").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS, ValueLayout.JAVA_LONG));
MethodHandle fillInts = LINKER.downcallHandle(lookup.find("fill_ints").orElseThrow(),
    FunctionDescriptor.ofVoid(ValueLayout.ADDRESS, ValueLayout.JAVA_LONG, ValueLayout.JAVA_INT));

try (Arena arena = Arena.ofConfined()) {
    int[] values = {10, 20, 30};
    MemorySegment in = arena.allocateFrom(ValueLayout.JAVA_INT, values); // copy to native
    long total = (long) sumInts.invokeExact(in, (long) values.length);  // 60

    MemorySegment out = arena.allocate(3L * Integer.BYTES);             // uninitialized
    fillInts.invokeExact(out, 3L, 5);
    int[] got = out.toArray(ValueLayout.JAVA_INT);                       // [5, 6, 7]
}
```

- `arena.allocateFrom(ValueLayout.JAVA_INT, ints)` and `seg.toArray(ValueLayout.JAVA_INT)` copy; `arena.allocate(bytes)` is uninitialized.
- `MemorySegment.ofArray(int[])` wraps a heap array with no copy. A normal downcall rejects it: `IllegalArgumentException: Heap segment not allowed` (verified). Only `Linker.Option.critical(true)` calls accept heap segments.
- `MemorySegment.copy(src, srcOff, dst, dstOff, bytes)` / `seg.copyFrom(other)` copy; `seg.asSlice(offset, length)` gives a bounds-checked view.
- For C `void**` out-params allocate `arena.allocate(ValueLayout.ADDRESS)`, pass it, then read `seg.get(ValueLayout.ADDRESS, 0)` and reinterpret before use.

## errno and captured call state (verified)

```java
static final StructLayout CAPTURE = Linker.Option.captureStateLayout();
static final VarHandle ERRNO = CAPTURE.varHandle(MemoryLayout.PathElement.groupElement("errno"));

// C: FILE *fopen(const char *path, const char *mode);
static final MethodHandle FOPEN_ERRNO = LINKER.downcallHandle(
    LIBC.find("fopen").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.ADDRESS, ValueLayout.ADDRESS, ValueLayout.ADDRESS),
    Linker.Option.captureCallState("errno"));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment capture = arena.allocate(CAPTURE);
    MemorySegment path = arena.allocateFrom("/nonexistent/x");
    MemorySegment mode = arena.allocateFrom("r");
    MemorySegment fp = (MemorySegment) FOPEN_ERRNO.invokeExact(capture, path, mode);
    int err = (int) ERRNO.get(capture, 0L);   // 2 (ENOENT) on macOS/Linux; fp.address() == 0
    if (fp.address() == 0L) throw new IOException("fopen failed, errno=" + err);
}
```

- The capture segment is always the first Java argument, before real C arguments.
- Compare pointers with `fp.address() == 0L` or `fp.equals(MemorySegment.NULL)`.
- Read `errno` only when the C function documents it (return -1/NULL); successful calls may leave stale values.
- Request only the states you read: `captureCallState("errno")`, or `"GetLastError"` on Windows; reading an unrequested state is wrong.
- Allocate the capture segment once per arena/thread, not per call in hot paths.

## Critical option (strict rules)

```java
MethodHandle getpidCritical = LINKER.downcallHandle(
    LIBC.find("getpid").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.JAVA_INT),
    Linker.Option.critical(true));  // true: heap segments allowed without copy
```

- Only for short, non-blocking leaf calls: no I/O, locks, allocation, callbacks into Java, or blocking. Otherwise deadlock or crash.
- Verified: `critical(true)` accepts `MemorySegment.ofArray(...)` directly (`strlen` on a heap byte array returned 2); a normal downcall rejects the same segment with `IllegalArgumentException: Heap segment not allowed`.
- `critical(false)` still skips Java state transitions but requires native segments.
- Still a restricted operation to create the handle.

## Upcalls: Java callbacks from C (verified)

C: `typedef int (*int_fn)(int); int apply_twice(int_fn fn, int value) { return fn(fn(value)); }`

```java
static int timesThree(int v) { return v * 3; }

MethodHandle applyTwice = LINKER.downcallHandle(lookup.find("apply_twice").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.ADDRESS, ValueLayout.JAVA_INT));
MethodHandle target = MethodHandles.lookup().findStatic(Demo.class, "timesThree",
    MethodType.methodType(int.class, int.class));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment stub = LINKER.upcallStub(target,
        FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.JAVA_INT), arena);
    int result = (int) applyTwice.invokeExact(stub, 2); // 18
}
```

Pointer callback (`qsort` comparator `int (*)(const void *, const void *)`):

```java
static int compareInts(MemorySegment a, MemorySegment b) {
    // Upcall pointer args have byteSize 0; reinterpret before reading.
    int av = a.reinterpret(ValueLayout.JAVA_INT.byteSize()).get(ValueLayout.JAVA_INT, 0);
    int bv = b.reinterpret(ValueLayout.JAVA_INT.byteSize()).get(ValueLayout.JAVA_INT, 0);
    return Integer.compare(av, bv);
}
// stub descriptor: FunctionDescriptor.of(JAVA_INT, ADDRESS, ADDRESS)
// qsort descriptor: FunctionDescriptor.ofVoid(ADDRESS, JAVA_LONG, JAVA_LONG, ADDRESS)
```

Verified: `[5, 2, 9, 1]` sorted to `[1, 2, 5, 9]` on 22 and 26.

Rules:

- Stub is valid only while its arena is alive. If C stores the pointer past the call (event loop, thread pool), use a long-lived arena field and close it after native shutdown; try-with-resources around the single call is fine.
- `Linker.upcallStub` is restricted; native access is checked at creation.
- Catch every `Throwable` inside the callback and return a safe default; log/store failures. Verified: an uncaught exception in a qsort callback printed `Unrecoverable uncaught exception encountered. The VM will now exit` and killed the JVM.
- Callbacks may run on native threads. `Arena.ofConfined()` is bound to the creating Java thread and throws `WrongThreadException` from other threads; use `Arena.ofShared()` or `global()` for multi-threaded native callbacks.
- Keep Java objects the callback uses reachable; the stub holds the method handle, not your data.
- High-rate callbacks are expensive; batch data or invert control (Java pulls from C). See `java-performance` and `java-concurrency`.

## Library lookup and lifecycle (verified)

```java
try (Arena arena = Arena.ofConfined()) { // use a long-lived arena in real code
    SymbolLookup lib = SymbolLookup.libraryLookup(Path.of("/abs/path/libdemo.dylib"), arena);
    MethodHandle add = LINKER.downcallHandle(lib.find("add").orElseThrow(),
        FunctionDescriptor.of(ValueLayout.JAVA_INT, ValueLayout.JAVA_INT, ValueLayout.JAVA_INT));
    int five = (int) add.invokeExact(2, 3);
}
```

- `libraryLookup(Path, Arena)` loads the shared library (`dlopen`/`LoadLibrary`). Closing the arena may unload it (on Windows) and invalidates symbols: load once into a `static final` with a long-lived arena (`Arena.global()` or a dedicated arena), not a per-call arena.
- Path must resolve to the library file; names: `libfoo.so` (Linux), `libfoo.dylib` (macOS), `foo.dll` (Windows); `System.mapLibraryName("foo")` returns the platform name. Nonexistent path throws `IllegalArgumentException: Cannot open library: ...` (verified).
- `SymbolLookup.loaderLookup()` searches libraries already loaded by the JVM (`System.loadLibrary`/`System.load`): call symbols from an existing JNI-loaded library without a path.
- `Linker.defaultLookup()` exposes standard C runtime symbols on the current platform (verified with `strlen`, `getpid`, `abs`, `qsort`, `fopen`).
- `lookup.find(name)` returns `Optional<MemorySegment>`; C symbols are unmangled, so export with `extern "C"` in C++. Fail fast with a clear message when empty.
- Never load user-controlled paths: loading a native library executes code at load time.

## Native access flags (verified)

Restricted calls include `Linker.downcallHandle`, `Linker.upcallStub`, and `SymbolLookup.libraryLookup`; the JVM records the calling module and checks `--enable-native-access` / `--illegal-native-access`.

| Setup | Observed behavior |
|---|---|
| JDK 22.0.1, no flag | Prints 4 warning lines ("A restricted method in java.lang.foreign.Linker has been called", "Use --enable-native-access=ALL-UNNAMED to avoid a warning"); calls work |
| JDK 22.0.1, `--enable-native-access=ALL-UNNAMED` | No warnings; calls work |
| JDK 22.0.1, `--illegal-native-access=deny` | `Unrecognized option` (flag added in 24) |
| JDK 26.0.2.1, no flag | Same warnings; calls work (default warn) |
| JDK 26.0.2.1, `--illegal-native-access=deny` | `IllegalCallerException: Illegal native access from an unnamed module` at handle creation |
| JDK 26.0.2.1, `--illegal-native-access=allow` or `--enable-native-access=ALL-UNNAMED` | No warnings; calls work |
| JDK 26.0.2.1, `java -jar` with manifest `Enable-Native-Access: ALL-UNNAMED` | No warnings; calls work |

Grant forms:

- Classpath: `--enable-native-access=ALL-UNNAMED`. Named module: `--enable-native-access=com.example.app` (repeat per module).
- Manifest: `Enable-Native-Access: ALL-UNNAMED` (only for `java -jar`; not for classpath launches).
- `JDK_JAVA_OPTIONS`, argfile, `jlink --add-options`, Invocation API `JavaVMOption` (verified `JNI_CreateJavaVM` with `--enable-native-access=ALL-UNNAMED`).
- `--illegal-native-access=warn|allow|deny` exists from JDK 24; default is `warn` (JEP 472), which also applies to JNI `System.load`/`loadLibrary` and native method binding. A future release plans default `deny`.
- A library cannot grant itself access; document launcher flags/manifest.

## Migrating from JNI to FFM

- Require baseline >= 22, a plain C API (no C++ objects), and a way to add native access flags to every launcher.
- Migrate a wrapper interface at once, not one method in a half-JNI class; keep tests green.
- Replace JNI glue with `MethodHandle`s, layouts, and arena lifetimes; reuse the existing C library via `libraryLookup` or `loaderLookup`.
- JNI native-thread callbacks become upcall stubs with a shared/long-lived arena; check thread-safety assumptions.
- Existing JNI code stays JNI where it works; on 24+ add `--enable-native-access` to silence JEP 472 warnings. See `references/jni.md`.

## Pitfalls

| Trap | Consequence and fix |
|---|---|
| `invoke` instead of `invokeExact` | Adapters hide type bugs/allocate; use `invokeExact` with exact casts |
| Wrong return cast/type | `WrongMethodTypeException`; match layout types |
| No `reinterpret` on C pointer | `IndexOutOfBoundsException` on zero-size segment; reinterpret with known bound |
| `reinterpret(Long.MAX_VALUE)` everywhere | Disables bounds safety; only trusted NUL-terminated strings |
| Missing struct padding | Field offsets differ from C; assert `byteSize` against C `sizeof` |
| Raw offsets instead of var handles | Silent corruption on layout change; use `varHandle(groupElement(...))` |
| Arena closed before use | `IllegalStateException: Already closed` or C use-after-free; keep arena alive, copy out |
| Confined arena across threads / native callback | `WrongThreadException`; use `ofShared()` or per-thread arenas |
| Upcall throws | JVM exits with "Unrecoverable uncaught exception"; catch `Throwable` |
| Upcall arena closed while C holds stub | Crash on later C call; long-lived arena |
| `critical(true)` around blocking C | Deadlock/crash; leaf non-blocking calls only |
| Library loaded with per-call arena | Unload/invalid symbols after close; long-lived arena |
| No native access flag | Warnings, `IllegalCallerException` under `deny`, future default deny |

## Compile and run checks

```sh
javac --release 22 -d out YourFfmClass.java
java --enable-native-access=ALL-UNNAMED -cp out YourFfmClass
# CI (JDK 24+): fail on missing grants
java --illegal-native-access=deny --enable-native-access=ALL-UNNAMED -cp out YourFfmClass
```

Build the C library per platform: `cc -shared -fPIC -o libdemo.so demo.c` (Linux), `cc -shared -fPIC -o libdemo.dylib demo.c` (macOS), MSVC `cl /LD` (Windows). Keep scratch binaries outside the repository.

# JNA (Java Native Access)

JNA maps Java interfaces to C functions at runtime via a bundled native dispatcher (`libjnidispatch`); no C glue or `javac -h` for the target library. Best for Java 17/21 projects that need a few C calls quickly, prototypes, or internal tools. Not for hot loops or C++ APIs.

Version used here: **JNA 5.19.1** (June 2026), artifacts `net.java.dev.jna:jna` and `net.java.dev.jna:jna-platform`. License: LGPL-2.1-or-later or Apache-2.0 (dual). Examples compiled with `--release 17` against `jna-5.19.1.jar` and run on Temurin 22.0.1 and 26.0.2.1 (macOS arm64); the `size_t` snippet compiled but was not run (no matching C symbol in libc).

## Dependency

```xml
<dependency>
  <groupId>net.java.dev.jna</groupId>
  <artifactId>jna</artifactId>
  <version>5.19.1</version>
</dependency>
<!-- only if you need platform bindings (LibCAPI, Win32, ...) -->
<dependency>
  <groupId>net.java.dev.jna</groupId>
  <artifactId>jna-platform</artifactId>
  <version>5.19.1</version>
</dependency>
```

Gradle: `implementation("net.java.dev.jna:jna:5.19.1")`. JNA ships native dispatcher binaries for common platforms inside the JAR; it extracts them to a temp directory at runtime.

## Minimal example: libc (verified)

```java
import com.sun.jna.Library;
import com.sun.jna.Native;
import com.sun.jna.Platform;

public class JnaDemo {
    public interface LibC extends Library {
        LibC INSTANCE = Native.load(Platform.C_LIBRARY_NAME, LibC.class);
        long strlen(String s);
        int getpid();
        int abs(int x);
    }

    public static void main(String[] args) {
        System.out.println("strlen=" + LibC.INSTANCE.strlen("hello")
            + " pid=" + LibC.INSTANCE.getpid()
            + " abs=" + LibC.INSTANCE.abs(-7));
        // strlen=5 pid=... abs=7
    }
}
```

- `Native.load("c", LibC.class)` also worked on macOS (`Platform.C_LIBRARY_NAME` is `"c"` there). Use `Platform.C_LIBRARY_NAME` for libc and the real library name (`"sqlite3"`, `"z"`, `"demo"`) for others; JNA maps the name to `libfoo.so`/`libfoo.dylib`/`foo.dll` and searches the platform library path.
- Bind once in a `static final` field. `Native.load` loads the library and creates a proxy; do not call it per request.
- Java method names must match C symbol names (no name mangling); overloads are matched by Java parameter types. Return type must be compatible with the C return type.
- No `javac -h`, no C compiler for the target library, but the JNA JAR must be on the runtime classpath; its dispatcher requires a writable temp directory (`jna.tmpdir`/`java.io.tmpdir`).
- JNA classes are LGPL/Apache dual-licensed; keep the license notice when redistributing the JAR.

## Type mapping

| C type | Java / JNA type | Notes |
|---|---|---|
| `int` / `int32_t` | `int` | 32-bit on all supported platforms |
| `long` | `NativeLong` | C `long` is 32-bit on 64-bit Windows, 64-bit on Unix; never map to Java `long` |
| `long long` / `int64_t` | `long` | 64-bit |
| `short` | `short` | |
| `size_t` | `long` only on 64-bit Unix; portable: `LibCAPI.size_t` (`jna-platform`, Unix) or `BaseTSD.SIZE_T` (Windows) | **`NativeSize` does not exist in JNA 5.19.1** (checked JAR contents); `com.sun.jna.Native.SIZE_T_SIZE` exists if you define your own `IntegerType` |
| `ssize_t` | `LibCAPI.ssize_t` (Unix) | same as above |
| `float` / `double` | `float` / `double` | |
| `void*` | `Pointer` | `Pointer.NULL` for NULL |
| `char*` (NUL-terminated string) | `String` | JNA converts using the library's string encoding; NULL becomes `null`; arbitrary non-text bytes are lossy, use `Pointer` |
| `wchar_t*` | `WString` | wide strings; `wchar_t` width differs by platform |
| `char` | `byte` | single byte; do not use Java `char` (JNA maps it to `wchar_t`) |
| unsigned integers | wider signed type or mask | JNA has no unsigned primitives; reinterpret and mask (`Integer.toUnsignedLong`) |
| `bool` (C99 `_Bool`) | `byte` | JNA `boolean` maps to a 4-byte int (Win32 `BOOL`); C99 `bool` is 1 byte, so use `byte` and convert |
| `struct` | subclass `Structure` | `getFieldOrder()` required; alignment per platform |
| `union` | subclass `Union` | `getFieldOrder()` required; all fields share offset 0 (verified `size()` 8 for int/float/byte[8]) |
| function pointer | interface extending `Callback` | keep a strong reference |
| array (`int*`, `char*` buffer) | `int[]`, `byte[]` | JNA copies/uses array memory; for out-parameters use `Memory`/`Pointer` or `IntByReference` |

- `Pointer` arithmetic: `pointer.share(offset)` and `pointer.getInt(offset)`, `getByteArray`, `getString(offset)`, `write`; bounds are not checked like FFM arenas.
- `IntByReference`, `LongByReference`, `PointerByReference` for `int*`, `long*`, `void**` out-parameters (`new IntByReference(5)`, `ref.getValue()`, `ref.setValue(...)`).
- Structs passed to C are auto-allocated; `ByReference`/`ByValue` nested marker interfaces exist for pointer vs value passing (`Point.ByReference`, `Point.ByValue`). Default for a `Structure` parameter is by reference; return values need the right marker or `Pointer`.

## Structures and unions (verified)

```java
import com.sun.jna.Structure;
import java.util.List;

public static class Point extends Structure {
    public int x;
    public double y;

    @Override
    protected List<String> getFieldOrder() {
        return List.of("x", "y");
    }
}
```

- `Structure` uses reflection on public fields in `getFieldOrder()` order. Omitting `getFieldOrder()` throws: `Error: Structure.getFieldOrder() on class ... does not provide enough names [0] ([]) to match declared fields [2] ([x, y])` (verified).
- Field order and types must match the C struct exactly; JNA computes layout with natural alignment. `int` then `double` gives size 16 on 64-bit (verified `p.size() == 16`), same as C.
- `p.write()` copies Java fields to native memory; `p.read()` reads native changes back. JNA handles this around calls that take the `Structure` directly; call `write()`/`read()` explicitly when C modifies the struct through another pointer or you are unsure.
- `Structure.ALIGN_DEFAULT` or `ALIGN_NONE` via `super(alignment)` for packed C structs (`#pragma pack`): only use `ALIGN_NONE` when the C side is packed; otherwise offsets differ silently.
- Nested structs: field type is the nested `Structure` subclass (auto-allocated); arrays of structs: `Point[] points = (Point[]) new Point().toArray(n);` (then call `read()`), or `Structure[]` fields.
- `union`: extend `Union`, same `getFieldOrder()`; set one field, call `write()`, read the active field; setting another field overwrites the same bytes.
- For structs returned by value, define a `Structure.ByValue` subclass or annotate the method return type; ABI for large structs by value is the main place JNA can silently mismatch; prefer C functions that write to a pointer.

## Callbacks (verified)

```java
import com.sun.jna.Callback;
import com.sun.jna.Library;
import com.sun.jna.Memory;
import com.sun.jna.Pointer;
import java.util.Arrays;

public interface Sorter extends Library {
    void qsort(Pointer base, int count, int size, IntCallback cmp);
}

public interface IntCallback extends Callback {
    int invoke(Pointer a, Pointer b);   // C: int (*)(const void *, const void *)
}

Sorter sorter = Native.load("c", Sorter.class);
Memory buf = new Memory(4L * Integer.BYTES);
buf.write(0, new int[]{5, 2, 9, 1}, 0, 4);
sorter.qsort(buf, 4, Integer.BYTES,
    (a, b) -> Integer.compare(a.getInt(0), b.getInt(0)));
int[] sorted = buf.getIntArray(0, 4);   // [1, 2, 5, 9]
buf.close();
```

- Callback interface extends `Callback` with one method; the lambda/implements object must stay **strongly reachable** for as long as C may call it. A callback created inline or stored only in a weak/local structure can be GC'd and then native calls jump into freed code (crash).
- Store callbacks in `static final` fields, or in a long-lived object that owns the native handle and is not collected while the native library is registered.
- Callback parameters for pointers are `Pointer` (not `byte[]`/`String` unless JNA knows the direction/length); read data through `Pointer.getInt(0)`, `getString(0)`, or `getByteArray(0, len)`. There is no arena; you own bounds checks.
- Exceptions thrown in a JNA callback do not propagate cleanly to the native caller; JNA prints the stack trace (or invokes its callback exception handler) and returns a default value. Catch inside the callback and translate to an error code; never rely on Java exceptions crossing into C.
- Callbacks from arbitrary native threads are allowed; JNA attaches the thread to the JVM automatically. Do not block native threads indefinitely and keep callback work short.
- Nested callbacks and callback options: `CallbackReference`/`CallbackThreadInitializer` exist for thread names/daemon settings; rarely needed.

## Memory, pointers, and lifetime

- `Memory` is a `Pointer` backed by native memory: `new Memory(size)`, `read`/`write`, `getInt`/`putInt`, `getString`/`setString`, `getByteArray`/`setByteArray`; `close()` frees (implements `AutoCloseable`). Unclosed `Memory` is freed on GC/finalization, which is late and may hide leaks; close in try-with-resources.
- `Pointer` is raw address arithmetic with no ownership. Do not call `Pointer.dispose()` on pointers owned by C; free with the C free function (`free`, `sqlite3_free`, library-specific release).
- Strings returned by C: if the C contract says caller frees, get the pointer as `Pointer` (or `String` plus a separate free call using the original pointer, which is cumbersome). Prefer a C API with an explicit free function and keep the `Pointer`.
- `NativeLibrary.getInstance(name)` + `nativeLibrary.getFunction("symbol")` + `Function.invoke(Class, Object[])` is the dynamic path when the symbol set is not known at compile time. `Function.getFunction` returns a `Function` (a `Pointer` subclass). `NativeLibrary.close()` releases the handle.
- Check `Native.getLastError()` immediately after a C call that sets `errno`/`GetLastError`; JNA preserves it per thread. With mappers/options, `Function.THROW_LAST_ERROR` can throw `LastErrorException`; do not mix conventions in one interface.
- Avoid JNA for large buffers: each array parameter may copy; pass `Memory` or `Pointer` to avoid copies.

## Performance and when not to use JNA

- Each interface call goes through a dynamic proxy, reflection/method mapping, and JNA's native dispatcher; it is far slower than FFM or JNI. Fine for a handful of calls per request, config lookups, file/OS helpers; not for per-element loops or millions of calls per second.
- Options to reduce overhead: cache the `Library` instance; avoid `Object...`/varargs; avoid copying arrays (use `Memory`/`Pointer`); use direct mapping (`Native.register(Lib.class, "c")` with `static native` methods in the class) only when profiling proves proxy overhead matters. Direct mapping uses the same type-mapping rules; no `Library` interface proxy is involved.
- For new code on Java 22+, prefer FFM (faster, type-safe arenas, no JNA dependency); on 17/21, use JNA for convenience and JNI for hot paths.
- JNR-FFI is another interface-mapping library (`com.github.jnr:jnr-ffi`); JNA and JNR occupy the same niche. Keep JNR if the project already uses it; do not add it to new projects. Not tested here.

## JNI vs FFM vs JNA

| Aspect | JNI | FFM (Panama) | JNA |
|---|---|---|---|
| Minimum Java | Any (17/21/25) | **22** (final); preview 17-21 | Java 8+ (class version 52); ran on 21/22/26 |
| Setup effort | High: C/C++ glue, headers, per-platform build | Medium: Java layouts/handles, no C glue for C APIs | Low: Java interface + JNA JAR |
| Call overhead | Lowest | Low, near-JNI | Highest (proxy, reflection, marshalling) |
| Memory safety | Manual; refs/arrays/strings easy to misuse | Arenas + bounds checks + layouts; best safety | Manual `Pointer`/`Memory`; bounds unchecked |
| Callbacks into Java | High-rate native threads; attach/detach | Upcall stubs + arenas; native threads need shared arena | Callback interfaces; GC lifetime and exception caveats |
| C++ support | Full (C++ shim, exceptions caught at boundary) | C ABI only; C++ needs a shim | C ABI only |
| Native access (24+) | Restricted calls warn; grant via flag/manifest | Restricted calls warn; grant via flag/manifest | JNA itself calls `System.load`, so it warns unless granted |
| Distribution | Native library per OS/arch + JAR | No extra runtime lib; target C library per OS/arch | JNA JAR (contains dispatcher per platform) |
| Best for | Hot paths, C++ shims, existing libraries, callbacks at scale | New Java 22+ code calling C libraries | Java 17/21 quick integration, simple C APIs |

## Pitfalls

| Trap | Consequence and fix |
|---|---|
| `NativeSize` imported from JNA | Class does not exist in 5.19.1; use `LibCAPI.size_t`/`BaseTSD.SIZE_T` or `long` on 64-bit Unix |
| C `long` mapped to Java `long` | Wrong on 64-bit Windows; use `NativeLong` |
| `Structure` without `getFieldOrder()` | `Error: Structure.getFieldOrder() ... does not provide enough names`; declare field order |
| Struct layout mismatch (packing/nesting) | Fields read at wrong offsets; mirror C layout, add size/round-trip tests against a C helper |
| `Native.load` in every call | Classloader/native handle leak and slowness; cache in `static final` |
| Non-existent library or symbol | `UnsatisfiedLinkError: Unable to load library ...` or `Error looking up function`; verify name/arch/path |
| Callback collected by GC | Native call into freed callback crashes; keep static/long-lived strong reference |
| Exception in callback | Not propagated to C; logged/default value; catch inside and return error code |
| Java `char` for C `char` | JNA maps it to `wchar_t`; use `byte` for C `char` |
| Java `boolean` for C99 `bool` | JNA uses 4-byte int; use `byte` for 1-byte `_Bool` |
| `String` return with non-text bytes | Encoding loss/corruption; return `Pointer` and read bytes |
| Unclosed `Memory` / freeing C-owned `Pointer` | Leak or double free; close owned `Memory`, free C memory with C free |
| JNA in hot loop | High overhead; batch, cache, or move to JNI/FFM |
| JNA on JDK 24+ without native access | Warnings from JNA's `System.load`; add `--enable-native-access=ALL-UNNAMED` (verified 26 suppresses warnings) |
| JNA dispatcher cannot extract to temp | Startup failure; configure `jna.tmpdir` or `java.io.tmpdir`, avoid read-only `tmp` |
| 32-bit/ARM platform missing dispatcher | `UnsatisfiedLinkError`; verify JNA platform support and JAR |

## Testing checklist

- [ ] `Library` interface instance cached; tests call each mapped function once.
- [ ] Struct sizes/offsets compared with a C helper (`sizeof`, `offsetof`) on every supported platform.
- [ ] Callback stored in a strong field; test callback invoked from a native thread and after GC pressure.
- [ ] `Memory` closed; C-allocated memory freed; repeated calls show no native memory growth.
- [ ] Missing library produces clear `UnsatisfiedLinkError`; error paths check return code and `Native.getLastError()`.
- [ ] CI runs on each OS/arch with `--enable-native-access=ALL-UNNAMED` on 24+; benchmark confirms it is not on a hot path.

---
name: java-native
description: 'Connect Java to native code and C/C++ libraries: JNI, Foreign Function & Memory API (FFM, Panama), JNA, JNR-FFI, JNI Invocation API (embedding the JVM), native methods, System.loadLibrary, javac -h, JNIEnv, Linker, MemorySegment, Arena, downcall, upcall, --enable-native-access, native access warnings. Use for native methods, C library calls, JNI crashes or ref leaks, FFM preview/final migration, JNA type mapping, or embedding a JVM in C/C++.'
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  sources: "OpenJDK JEP 454 (FFM final, 22), JEP 472 (native access, 24), JEP 424/442/434 (FFM preview 19-21), JNA 5.19.1; verified on Temurin 22.0.1 and 26.0.2.1 (macOS arm64)"
---

# Java Native Integration (JNI / FFM / JNA)

Pick one mechanism per baseline; details in `references/`.

## Step 0 - Baseline and decision

Read `pom.xml`, Gradle release/toolchain, CI, Dockerfile (`java` rules). Unknown: assume **Java 17** and say so.

**FFM is final only in Java 22+.** On 17/21 it is incubator/preview: API differs across releases and needs `--enable-preview` at compile and run time; never use it in production there. **JNI is standard and not deprecated** (JEP 472 non-goal).

| Task | Java 17 / 21 | Java 22+ (25 LTS) |
|---|---|---|
| New calls into C, simple C API | **JNA 5.19.x** | **FFM** (`Linker`, `Arena`) |
| Hot path, many calls, existing lib | **JNI** shim | **FFM** (or JNI when already there) |
| C++ objects, overloads, exceptions, complex ABI | **JNI C++ shim** | **JNI C++ shim** (FFM is C ABI only) |
| High-rate callbacks from native threads | **JNI** (attach/detach) | **FFM upcalls** or JNI |
| Existing JNI code | Keep JNI | Keep; migrate only on baseline >= 22 and simple API |
| Existing JNR-FFI dependency | Keep JNR-FFI | Same; do not add JNR for new code |
| Embed JVM in native process | **JNI Invocation API** (link `libjvm`) | Same |
| GraalVM native image | Out of scope; see `java-build-quality` | Out of scope |

JNA 5.19.1: `net.java.dev.jna:jna`, `jna-platform`; dual license LGPL-2.1-or-later or Apache-2.0.

## Version gates and native access

| Release | Native access state |
|---|---|
| 17, 21 | JNI standard; FFM incubator (17) / preview (21); JNA works |
| 22 | **FFM final** (JEP 454). Restricted FFM call without `--enable-native-access` warns (verified 22.0.1); `--illegal-native-access` unknown |
| 24 | **JEP 472**: `System`/`Runtime` `load`/`loadLibrary`, binding a native method, FFM `downcallHandle`/`upcallStub`/`libraryLookup` are restricted. Default `--illegal-native-access=warn`; `allow` silences; `deny` throws `IllegalCallerException` |
| 25, 26 | Same as 24; `deny` throws `IllegalCallerException` (verified 26.0.2.1); JNI warns without the flag; future default deny |
| 27 | No change expected; verify against the target JDK |

Enable access for the calling module or `ALL-UNNAMED` (classpath code):

- CLI: `--enable-native-access=ALL-UNNAMED` or `--enable-native-access=com.example.app`
- Executable JAR manifest: `Enable-Native-Access: ALL-UNNAMED` (verified)
- `JDK_JAVA_OPTIONS`, argfile, `jlink --add-options`, Invocation API `JavaVMOption`
- `--illegal-native-access=allow|warn|deny` (24+) selects policy
- Libraries (including JNA) warn on 24+ until the app grants access; never grant from inside a library

## FFM (Java 22+)

```java
import java.lang.foreign.*;
import java.lang.invoke.*;

static final Linker LINKER = Linker.nativeLinker();
static final MethodHandle STRLEN = LINKER.downcallHandle(
    LINKER.defaultLookup().find("strlen").orElseThrow(),
    FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment s = arena.allocateFrom("hello");
    long len = (long) STRLEN.invokeExact(s); // exact return type in cast
}
```

- Lookups: `defaultLookup()`, `loaderLookup()`, `libraryLookup(Path, Arena)`. Cache `MethodHandle` and lookups in `static final` fields; call `invokeExact`, not `invoke`.
- Arenas: `try (Arena a = Arena.ofConfined())` single-thread; `ofShared()` shared; `ofAuto()` GC-managed; `global()` forever. After close: `IllegalStateException: Already closed`; wrong thread on confined: `WrongThreadException`. Never return a segment past its arena.
- Pointers and upcall pointer args have `byteSize == 0`: call `seg.reinterpret(length)` first; C strings: `seg.reinterpret(n).getString(0)`.
- Structs: `MemoryLayout.structLayout` with explicit `paddingLayout`; fields via `varHandle(MemoryLayout.PathElement.groupElement("x"))`, never raw offsets; match C ABI exactly (prefer passing structs by pointer).
- Strings: `arena.allocateFrom(String)` is UTF-8; pass explicit charset for others.
- Arrays: `arena.allocateFrom(ValueLayout.JAVA_INT, ints)` and `seg.toArray(ValueLayout.JAVA_INT)` copy; `MemorySegment.ofArray` wraps a heap array (do not block while native holds it).
- `errno`: `Linker.Option.captureCallState("errno")`; capture segment is first arg; read via `Linker.Option.captureStateLayout().varHandle(MemoryLayout.PathElement.groupElement("errno"))`.
- `Linker.Option.critical(true)` only for short, non-blocking calls that never call back into Java.
- Upcalls: `Linker.upcallStub(MethodHandle, FunctionDescriptor, Arena)`; keep arena alive; catch all exceptions (uncaught upcall kills the JVM); expect foreign threads.
- Worked examples (libc, struct, arrays, errno, qsort upcall, lookup): `references/ffm.md`.

## JNI

- Declare `private static native`; generate headers with `javac -h`; implement `Java_pkg_Class_method` or register in `JNI_OnLoad` with `RegisterNatives`.
- Load in a static initializer (`System.loadLibrary("mylib")`); surface `UnsatisfiedLinkError` with library and platform context.
- `JNIEnv*` is per-thread; never cache across threads. Use `JavaVM*` with `AttachCurrentThread`/`DetachCurrentThread` for native threads.
- Check `ExceptionCheck`; clear with `ExceptionClear` before returning; never leave a pending exception. Catch C++ exceptions and throw a Java exception instead.
- Local refs die on native return; `PushLocalFrame`/`PopLocalFrame` in loops; `NewGlobalRef`/`DeleteGlobalRef` for long-lived objects; cache `jclass`/`jmethodID` carefully.
- Strings: `GetStringUTFChars`/`ReleaseStringUTFChars` and `NewStringUTF` use modified UTF-8; `GetStringChars`/`NewString` for arbitrary Unicode.
- Arrays: `Get/SetIntArrayRegion`, `Get/SetByteArrayRegion` copy safely; `Get/ReleasePrimitiveArrayCritical` only for short sections with no JNI calls or blocking; `NewDirectByteBuffer`/`GetDirectBufferAddress` for large buffers.
- Callbacks from native threads: attach, fresh `JNIEnv*`, global refs, check exceptions, detach.
- Build natively per OS/arch (cmake/exec plugin), package classifiers or extract from JAR and `System.load(extractedPath)`, or set `java.library.path`; names `.so`/`.dylib`/`.dll`; test with `-Xcheck:jni`.
- Full class, C code, commands, `JNI_OnLoad`, packaging, Invocation API: `references/jni.md`.

## JNA

```java
public interface LibC extends Library {
    LibC INSTANCE = Native.load("c", LibC.class);
    long strlen(String s);
    int getpid();
}
```

- Bind once in `static final`; map types exactly: C `long` -> `NativeLong`, `size_t` -> `com.sun.jna.platform.unix.LibCAPI.size_t` (or `BaseTSD.SIZE_T` on Windows), `char*` -> `String`/`Pointer`, structs -> `Structure` with `getFieldOrder()`.
- Callbacks extend `Callback`; hold a strong reference; exceptions in callbacks do not propagate cleanly.
- `Memory`/`Pointer` are manual lifetime (`close()`/`dispose()`); free C allocations with the matching C function.
- No hot loops (reflection/marshalling cost); `Native.register` direct mapping only after profiling.
- Pom, type table, structs/unions, callbacks, pitfalls, comparison: `references/jna.md`.

## Testing and verification

- Unit-test Java wrapper types without native code; integration-test against a small real C library.
- Tag native tests (`@Tag("native")`, Failsafe, Gradle task); run per OS/arch in CI; package the matching classifier.
- Test missing-library behavior and C error paths (`errno`, error returns).
- A native crash (segfault, abort, uncaught upcall exception) kills the JVM; do not recover in-process; isolate untrusted code in a separate process.
- Verify with `-Xcheck:jni`, `--enable-native-access=ALL-UNNAMED` (or module), and `--illegal-native-access=deny` in CI (24+).
- Compile FFM with `javac --release 22` (or 25); run on JDK >= 22.

## Pitfalls

| Trap | Consequence and fix |
|---|---|
| FFM on 17/21 in production | Preview API differs, needs `--enable-preview`; use JNA/JNI |
| Missing `--enable-native-access` | Warnings, `IllegalCallerException` under `deny`; add flag/manifest |
| Cached `JNIEnv*` across threads | Crash/UB; fetch via `GetEnv`, attach native threads |
| Returning with pending JNI exception | Abort; `ExceptionCheck`/`ExceptionClear` |
| FFM native pointer read without `reinterpret` | `IndexOutOfBoundsException` on zero-size segment |
| Upcall throws to native | JVM prints "Unrecoverable uncaught exception" and exits; catch in Java |
| JNA `Structure` lacks `getFieldOrder()` | `Error: Structure.getFieldOrder() ... does not provide enough names` |
| JNA callback GC'd | Native call crashes; keep static reference |
| C++ exception crosses JNI | UB; catch `...`, throw Java exception |

## Step 5 - Self-check

- [ ] Baseline checked; FFM only on 22+; native access flag/manifest present.
- [ ] FFM: handles cached, `invokeExact`, arenas right, padding/var handles, pointers reinterpreted.
- [ ] JNI: no cached `JNIEnv*`, exceptions handled, refs released, `-Xcheck:jni` clean.
- [ ] JNA: exact types, callback refs held, memory freed, not hot path.
- [ ] Native tests tagged, per-OS/arch CI, failure path covered.

## References and related skills

| Load | When |
|---|---|
| `references/ffm.md` | FFM examples: structs, arrays, errno, upcall, lookup, lifecycle, flags |
| `references/jni.md` | JNI class/C code, build, `JNI_OnLoad`, refs, strings, threads, Invocation API |
| `references/jna.md` | JNA pom, LibC, types, structs, callbacks, memory, JNR note, comparison |
| `java-concurrency`, `java-build-quality`, `java-performance` | Threads, native build/CI, call overhead |

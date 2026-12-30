# JNI (Java Native Interface)

JNI is standard on every Java release; JEP 472 does not deprecate it. Use it for Java 17/21 native code, hot paths, C++ shims, and high-rate callbacks. On 24+ JNI warns until the application grants native access (see "Native access").

## Worked example (verified)

`src/demo/JniDemo.java`:

```java
package demo;

public final class JniDemo {
    static {
        System.loadLibrary("jnidemo");
    }

    private static native int add(int a, int b);
    private static native String greet(String name);
    private static native int sum(int[] values);

    public static void main(String[] args) {
        System.out.println("add=" + add(2, 3));
        System.out.println("greet=" + greet("World"));
        System.out.println("sum=" + sum(new int[]{1, 2, 3, 4}));
    }
}
```

`demo.c`:

```c
#include <stdio.h>
#include <jni.h>
#include "demo_JniDemo.h"

JNIEXPORT jint JNICALL Java_demo_JniDemo_add(JNIEnv *env, jclass cls, jint a, jint b) {
    (void)env; (void)cls;
    return a + b;
}

JNIEXPORT jstring JNICALL Java_demo_JniDemo_greet(JNIEnv *env, jclass cls, jstring name) {
    (void)cls;
    if (name == NULL) return NULL;
    const char *utf = (*env)->GetStringUTFChars(env, name, NULL);
    if (utf == NULL) return NULL;
    char buf[128];
    int n = snprintf(buf, sizeof buf, "Hello, %s!", utf);
    (*env)->ReleaseStringUTFChars(env, name, utf);
    if (n < 0 || (size_t)n >= sizeof buf) return NULL;
    return (*env)->NewStringUTF(env, buf);
}

JNIEXPORT jint JNICALL Java_demo_JniDemo_sum(JNIEnv *env, jclass cls, jintArray values) {
    (void)cls;
    if (values == NULL) return 0;
    jsize len = (*env)->GetArrayLength(env, values);
    jint *elems = (*env)->GetIntArrayElements(env, values, NULL);
    if (elems == NULL) return 0;
    jint sum = 0;
    for (jsize i = 0; i < len; i++) sum += elems[i];
    (*env)->ReleaseIntArrayElements(env, values, elems, JNI_ABORT);
    return sum;
}
```

Build and run (library names: `.so` Linux, `.dylib` macOS, `.dll` Windows):

```sh
javac -h include -d out src/demo/JniDemo.java   # emits include/demo_JniDemo.h
# macOS (use include/linux on Linux)
cc -shared -fPIC -I"$JAVA_HOME/include" -I"$JAVA_HOME/include/darwin" \
   -Iinclude -o libjnidemo.dylib demo.c
java -Xcheck:jni -Djava.library.path=. -cp out demo.JniDemo
# add=5
# greet=Hello, World!
# sum=10
```

- `javac -h` emits C prototypes (`JNIEnv *`, `jclass` for static, `jobject` for instance); C++ headers add `extern "C"`. Do not edit generated headers.
- Symbol name: `Java_` + package + `_` + class + `_` + method; `_` in identifiers is encoded `_1`. Use `RegisterNatives` for unusual names.
- `System.loadLibrary("jnidemo")` finds `libjnidemo.so`/`libjnidemo.dylib`/`jnidemo.dll` on `java.library.path`; `System.load("/abs/path")` takes an absolute path.
- `-Xcheck:jni` validates refs, exceptions, and critical sections; use it in tests (verified clean on 22 and 26).

## JNI_OnLoad and RegisterNatives (verified)

Use for explicit registration, version checks, or one-time class caching.

```c
#include <jni.h>

static jint impl_multiply(JNIEnv *env, jclass cls, jint a, jint b) {
    (void)env; (void)cls;
    return a * b;
}

static void impl_failIfNegative(JNIEnv *env, jclass cls, jint v) {
    (void)cls;
    if (v < 0) {
        jclass ex = (*env)->FindClass(env, "java/lang/IllegalArgumentException");
        if (ex != NULL) {
            (*env)->ThrowNew(env, ex, "negative value");
            (*env)->DeleteLocalRef(env, ex);
        }
    }
}

static JNINativeMethod methods[] = {
    {"multiply", "(II)I", (void *)impl_multiply},
    {"failIfNegative", "(I)V", (void *)impl_failIfNegative},
};

JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM *vm, void *reserved) {
    (void)reserved;
    JNIEnv *env = NULL;
    if ((*vm)->GetEnv(vm, (void **)&env, JNI_VERSION_1_8) != JNI_OK) return JNI_ERR;
    jclass cls = (*env)->FindClass(env, "demo/RegDemo");
    if (cls == NULL) return JNI_ERR;
    jint rc = (*env)->RegisterNatives(env, cls, methods,
        (jint)(sizeof methods / sizeof methods[0]));
    (*env)->DeleteLocalRef(env, cls);
    return rc == JNI_OK ? JNI_VERSION_1_8 : JNI_ERR;
}
```

- Java class declares the two methods and loads the library in a static initializer.
- Descriptor strings must match Java signatures exactly: `"(II)I"`, `"(I)V"`, `"(Ljava/lang/String;)J"`, `"([I)I"`. Wrong descriptor -> `NoSuchMethodError`.
- Returning `JNI_ERR` makes `loadLibrary` throw `UnsatisfiedLinkError: JNI_ERR returned from JNI_OnLoad`.
- JDK 26 `jni.h` defines `JNI_VERSION_1_1`..`_1_8`, plus `_9/_10/_19/_20/_21/_24`. Return `JNI_VERSION_1_8` unless you use newer features; it works on 17-26.
- `JNI_OnLoad` runs on the loading thread; keep it fast and exception-free.

## JNIEnv, JavaVM, and threads

- `JNIEnv*` is **per-thread**; never cache it globally or pass it across threads.
- `JavaVM*` is process-wide; cache it from `(*env)->GetJavaVM(env, &vm)` or `JNI_OnLoad`.
- Native C threads must attach before any JNI call:

```c
JNIEnv *env = NULL;
jint rc = (*vm)->GetEnv(vm, (void **)&env, JNI_VERSION_1_8);
if (rc == JNI_EDETACHED) {
    rc = (*vm)->AttachCurrentThread(vm, (void **)&env, NULL);
}
if (rc != JNI_OK) return;           // no JNI allowed on this path
// ... JNI calls with env ...
(*vm)->DetachCurrentThread(vm);
```

- Call `DetachCurrentThread` before an attached native thread exits; otherwise the JVM leaks the attachment or aborts at shutdown. Only detach threads you attached (`GetEnv` returned `JNI_EDETACHED`); never detach a Java-created thread. `AttachCurrentThreadAsDaemon` exists for daemon threads; prefer normal attach plus explicit join/detach.
- Verified on 26 with `-Xcheck:jni`: a C `pthread` attached, called a static Java callback, checked exceptions, and detached:

```c
typedef struct { JavaVM *vm; jint value; } Work;

static void *worker(void *arg) {
    Work *w = (Work *)arg;
    JNIEnv *env = NULL;
    if ((*w->vm)->AttachCurrentThread(w->vm, (void **)&env, NULL) != JNI_OK) return NULL;
    jclass cls = (*env)->FindClass(env, "demo/CbDemo");
    if (cls != NULL) {
        jmethodID mid = (*env)->GetStaticMethodID(env, cls, "onCallback", "(I)V");
        if (mid != NULL) (*env)->CallStaticVoidMethod(env, cls, mid, w->value);
        if ((*env)->ExceptionCheck(env)) (*env)->ExceptionClear(env);
        (*env)->DeleteLocalRef(env, cls);
    }
    (*w->vm)->DetachCurrentThread(w->vm);
    return NULL;
}
```

- Keep `Work` alive until the thread copies its fields (join or heap allocation); a stack struct passed to a detached thread is a use-after-free. Callbacks on Java-created threads already have a `JNIEnv*`; do not attach again.

## Local and global references

| Ref kind | Lifetime | Rules |
|---|---|---|
| Local ref | Until native method returns or `PopLocalFrame`/`DeleteLocalRef` | Returned by every JNI call producing an object/class; JNI guarantees at least 16 per frame; never store across calls/threads |
| Global ref | Until `DeleteGlobalRef` | `NewGlobalRef(obj)`; required for objects cached across calls or used on other threads; delete when done |
| Weak global ref | Until GC or `DeleteWeakGlobalRef` | `NewWeakGlobalRef`; can become NULL; check before use |

- Loops creating objects/strings/classes must use frames or explicit deletes:

```c
if ((*env)->PushLocalFrame(env, 16) < 0) return;   // exception pending on failure
for (jint i = 0; i < n; i++) {
    jobject item = (*env)->GetObjectArrayElement(env, arr, i);
    if ((*env)->ExceptionCheck(env)) { (*env)->ExceptionClear(env); break; }
    // use item; refs freed at PopLocalFrame
}
jobject result = (*env)->PopLocalFrame(env, NULL);  // pass a local ref to keep it, NULL to keep none
```

- BAD: creating refs in a loop without deleting -> `JNI ERROR (app bug): local reference table overflow`. GOOD: frame sized for the loop + `PopLocalFrame`, or `DeleteLocalRef` per iteration.
- `PushLocalFrame(env, capacity)` returns a negative value and leaves an exception pending; check and return.
- Cache `jclass`/`jmethodID` with a global class ref; IDs stay valid while the class is loaded. Results of `NewStringUTF`/`NewObject` are local; `NewGlobalRef` anything C retains.

## Strings (modified UTF-8 caveat)

- `GetStringUTFChars` returns **modified UTF-8**: NUL is encoded in two bytes, supplementary characters as surrogate pairs (6 bytes). It is not standard UTF-8.
- `NewStringUTF` expects modified UTF-8; passing standard UTF-8 breaks NUL and non-BMP text.
- Use UTF-16 functions for arbitrary Unicode:

```c
const jchar *chars = (*env)->GetStringChars(env, s, NULL);
if (chars != NULL) {
    jsize len = (*env)->GetStringLength(env, s);
    jstring copy = (*env)->NewString(env, chars, len);
    (*env)->ReleaseStringChars(env, s, chars);
    if (copy != NULL) (*env)->DeleteLocalRef(env, copy);
}
```

- BAD: `NewStringUTF(env, utf8BytesFromLibrary)` when bytes may contain 0x00 or non-BMP. GOOD: pass `byte[]` (`getBytes(UTF_8)` / `new String(bytes, UTF_8)`), or use `GetStringChars`/`NewString`.
- Pair `GetStringUTFChars`/`ReleaseStringUTFChars` and `GetStringChars`/`ReleaseStringChars` on every path, including errors; neither release takes a mode argument.
- For plain ASCII/BMP names `GetStringUTFChars` is fine; still release it. `GetStringUTFLength` is modified-UTF-8 length; `GetStringLength` is UTF-16 length.

## Arrays and buffers

- Region copies (`GetIntArrayRegion`/`SetIntArrayRegion`, `GetByteArrayRegion`/`SetByteArrayRegion`, equivalents) copy without pinning; safe around blocking code.
- `GetIntArrayElements` may copy or pin; release with `ReleaseIntArrayElements(env, arr, elems, mode)`: `0` copies back and frees, `JNI_COMMIT` copies back and keeps, `JNI_ABORT` frees without copying back. Keep the window short.
- `Get/ReleasePrimitiveArrayCritical` may disable GC: only short sections with **no JNI calls, no allocation, no blocking, no locks**.
- Large buffers: direct `ByteBuffer` + `GetDirectBufferAddress`/`GetDirectBufferCapacity`, or C memory returned via `NewDirectByteBuffer` (Java/Cleaner frees it); keep a strong Java reference while C uses it.
- Verified compile against JDK 26 headers: region get/set, element access with `JNI_ABORT`, critical get/release, direct buffers, `NewByteArray`/`SetByteArrayRegion`.

BAD: per-element JNI calls in a loop:

```c
for (jint i = 0; i < n; i++) {
    jint v = 0;
    (*env)->GetIntArrayRegion(env, arr, i, 1, &v);
    process(v);
}
```

GOOD: one crossing, no JNI calls inside the loop:

```c
jint *elems = (*env)->GetIntArrayElements(env, arr, NULL);
if (elems == NULL) return 0;
for (jint i = 0; i < n; i++) process(elems[i]);
(*env)->ReleaseIntArrayElements(env, arr, elems, 0);
```

- Check pointers from `Get*ArrayElements`, `GetStringUTFChars`, `GetStringChars` for `NULL` (allocation failure or pending exception).

## Exceptions

- After any JNI call that can throw (`FindClass`, `GetMethodID`, `NewObject*`, `Call*`, `Get*ArrayElements`, `RegisterNatives`, ...), check `ExceptionCheck`/`ExceptionOccurred`.
- While an exception is pending, only a small set is safe: `ExceptionDescribe`, `ExceptionClear`, `ExceptionOccurred`, `DeleteLocalRef`, `DeleteGlobalRef`, `ReleaseString*`, `Release*ArrayElements`, `MonitorExit`. Clear it or return.
- Returning with a pending exception is legal only with a default return value; the value is ignored. Clear explicitly unless deliberately throwing.
- C++ exceptions must not cross JNI; catch and translate:

```cpp
#include <jni.h>
extern "C" JNIEXPORT jint JNICALL Java_demo_App_parse(JNIEnv *env, jclass, jstring jtext) {
    try {
        return run(jtext);
    } catch (const std::exception &e) {
        jclass ex = env->FindClass("java/lang/IllegalStateException");
        if (ex != NULL) env->ThrowNew(ex, e.what());
        return 0;
    } catch (...) {
        jclass ex = env->FindClass("java/lang/RuntimeException");
        if (ex != NULL) env->ThrowNew(ex, "native failure");
        return 0;
    }
}
```

- Never `longjmp` across JNI or call JNI from a signal handler. `FindClass` on an attached native thread uses the system class loader; cache a global `jclass` from Java for application classes.

## Native access (JEP 472, JDK 24+)

- Restricted JNI operations: `System`/`Runtime` `load`/`loadLibrary`, binding a native method (`RegisterNatives`/first call), plus FFM downcalls/upcalls/library lookups. On 24+ with default `--illegal-native-access=warn`, JNI warns on first use (verified 26: `WARNING: A restricted method in java.lang.System has been called`, `WARNING: java.lang.System::loadLibrary has been called by demo.JniDemo in an unnamed module`, `Use --enable-native-access=ALL-UNNAMED to avoid a warning`).
- Grant with `--enable-native-access=ALL-UNNAMED` (classpath), `--enable-native-access=com.example.app` (named module), or manifest `Enable-Native-Access: ALL-UNNAMED` for `java -jar`.
- `--illegal-native-access=deny` on 26 makes restricted JNI fail with `IllegalCallerException: Illegal native access from an unnamed module` at `System.loadLibrary` (verified); adding `--enable-native-access=ALL-UNNAMED` passes. Use `deny` in CI.
- JDK 22 (verified 22.0.1; 23 not tested): JNI does not warn; FFM does. JDK 24+ warns for JNI too. The flag belongs to launcher/tests; document it and set it in CI/Docker/start scripts.

## Build and packaging

- Build per OS/arch (Linux/macOS x86_64/aarch64, Windows x86_64); names `libfoo.so`, `libfoo.dylib`, `foo.dll`.
- Maven: `exec-maven-plugin` or `maven-antrun-plugin` in OS/arch-activated profiles running `cmake --build` or `cc`; Gradle: `Exec` tasks or the C++ plugin; CMake is the usual cross-platform driver. Skip native build without a compiler; keep pure-Java builds working.
- Package binaries under `natives/<os>-<arch>/libfoo.so`: one JAR per classifier (`natives-linux-x64`, `natives-macos-arm64`, ...) or all in one JAR with runtime selection.
- `System.load` needs a filesystem path; extract from the JAR:

```java
static void loadFromJar(String libName) {
    String mapped = System.mapLibraryName(libName);
    String resource = "/natives/" + mapped;
    try (InputStream in = NativeLoader.class.getResourceAsStream(resource)) {
        if (in == null) throw new UnsatisfiedLinkError("Missing native resource: " + resource);
        Path tmp = Files.createTempFile("jni-" + libName, null);
        Files.copy(in, tmp, StandardCopyOption.REPLACE_EXISTING);
        tmp.toFile().deleteOnExit();
        System.load(tmp.toAbsolutePath().toString());
    } catch (IOException e) {
        throw new UnsatisfiedLinkError("Failed to extract " + resource + ": " + e.getMessage());
    }
}
```

- Alternative: `-Djava.library.path=/path/to/natives` with `System.loadLibrary`; the property is read at startup, so setting it later has no effect. On Windows the extracted DLL may stay locked until exit; `deleteOnExit` cleans up. Reuse one extraction per JVM.
- CI matrix: OS x arch; build native, test with `-Xcheck:jni` and `--enable-native-access=ALL-UNNAMED`, plus a `--illegal-native-access=deny` job on 24+.
- Keep C and Java changes in one commit; struct layout changes are ABI breaks.

## JNI Invocation API: embedding a JVM (verified on JDK 26)

Link `libjvm` (`$JAVA_HOME/lib/server` Linux/macOS, `%JAVA_HOME%\bin\server` Windows), ship a compatible runtime, and manage JVM lifetime.

```c
#include <jni.h>
#include <stdio.h>

int main(int argc, char **argv) {
    if (argc < 2) return 2;
    JavaVM *vm;
    JNIEnv *env;
    char cp[1024];
    snprintf(cp, sizeof cp, "-Djava.class.path=%s", argv[1]);
    JavaVMOption options[2];
    options[0].optionString = cp;
    options[1].optionString = "--enable-native-access=ALL-UNNAMED";
    JavaVMInitArgs vm_args;
    vm_args.version = JNI_VERSION_1_8;
    vm_args.nOptions = 2;
    vm_args.options = options;
    vm_args.ignoreUnrecognized = JNI_FALSE;

    jint rc = JNI_CreateJavaVM(&vm, (void **)&env, &vm_args);
    if (rc != JNI_OK) { fprintf(stderr, "JNI_CreateJavaVM failed: %d\n", rc); return 1; }
    jclass cls = (*env)->FindClass(env, "demo/RegDemo");
    if (cls == NULL) { (*env)->ExceptionDescribe(env); (*vm)->DestroyJavaVM(vm); return 1; }
    jmethodID mainId = (*env)->GetStaticMethodID(env, cls, "main", "([Ljava/lang/String;)V");
    if (mainId == NULL) { (*env)->ExceptionDescribe(env); (*vm)->DestroyJavaVM(vm); return 1; }
    jclass str = (*env)->FindClass(env, "java/lang/String");
    jobjectArray args = (*env)->NewObjectArray(env, 0, str, NULL);
    (*env)->CallStaticVoidMethod(env, cls, mainId, args);
    if ((*env)->ExceptionCheck(env)) { (*env)->ExceptionDescribe(env); (*env)->ExceptionClear(env); }
    (*vm)->DestroyJavaVM(vm);
    return 0;
}
```

Build on macOS with JDK 26 (adapt paths):

```sh
J=/Library/Java/JavaVirtualMachines/temurin-26.jdk/Contents/Home
cc -I"$J/include" -I"$J/include/darwin" embed.c \
   -L"$J/lib/server" -ljvm -Wl,-rpath,"$J/lib/server" -o embed
./embed /abs/path/to/classes
```

- Verified: creates the JVM, calls `main` via `FindClass`/`GetStaticMethodID`/`CallStaticVoidMethod`, shuts down via `DestroyJavaVM`; `--enable-native-access=ALL-UNNAMED` in `JavaVMOption` suppresses restricted warnings. Add `-Djava.library.path=...` as another option when needed.
- One JVM per process: `JNI_CreateJavaVM` cannot be undone for a second JVM. `DestroyJavaVM` waits for non-daemon threads.
- Classes load via the system class loader; embedded apps with custom loaders need a launcher class on the classpath.
- Check codes: `JNI_EEXIST`, `JNI_EINVAL`, `JNI_ENOMEM`; check exceptions after callbacks.
- Windows: link `jvm.lib`, put `jvm.dll` on `PATH`; Linux/macOS: use rpath or a launcher script for the bundled `libjvm`.
- Embedding adds JDK version/arch matching, runtime licensing, signal, and exit-code concerns; prefer launching `java` as a subprocess unless in-process is required.

## Common crashes and pitfalls

| Trap | Symptom | Fix |
|---|---|---|
| Caching `JNIEnv*` and using it on another thread | Segfault or `-Xcheck:jni` FATAL | Store `JavaVM*`; `GetEnv`/`AttachCurrentThread` per thread |
| Native thread exits without detach | Leak, shutdown hang, crash | `DetachCurrentThread`; detach only threads you attached |
| Calling JNI with an exception pending | Abort/wrong behavior | `ExceptionCheck`, clear or return early |
| Local refs in a loop without frames | `JNI ERROR (app bug): local reference table overflow` | `PushLocalFrame`/`PopLocalFrame` or `DeleteLocalRef` |
| `NewStringUTF` on standard UTF-8 | Corrupt strings for NUL/non-BMP | `GetStringChars`/`NewString`, or pass `byte[]` |
| Missing `ReleaseString*`/`Release*ArrayElements` | Memory leak/pinned heap | Release on every path |
| JNI calls or blocking inside `GetPrimitiveArrayCritical` | Deadlock/GC stall | Short section, no JNI calls |
| C++ exception escapes native method | `terminate`/abort | `catch (...)`, `ThrowNew` |
| `FindClass` on attached native thread for app class | Class not found | Cache global `jclass` from Java |
| Library missing from `java.library.path` | `UnsatisfiedLinkError: no foo in java.library.path` | Absolute `System.load`/extract, or set path at startup |
| Missing native-access flag on 24+ | Warnings; failure under `deny` | Grant flag/module/manifest; CI `deny` |
| Wrong arch/OS binary | `UnsatisfiedLinkError`/invalid image | Platform classifier/resources; build matrix |

## Testing checklist

- [ ] Every native method exercised once; `RegisterNatives` descriptors match.
- [ ] `-Xcheck:jni` clean on every CI platform; no warnings or `FATAL ERROR`.
- [ ] Missing library -> `UnsatisfiedLinkError` with useful message.
- [ ] Exception paths (native, C++, Java callback) handled; no crash.
- [ ] Native-thread callbacks attach/detach, release refs; JVM exits cleanly; no ref/memory leaks.
- [ ] 24+: tests pass with `--enable-native-access=ALL-UNNAMED`; `--illegal-native-access=deny` job catches missing grants.
- [ ] Release JAR tested outside the build tree (extraction, classifier).

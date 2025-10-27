
## Hotspot JVM Runtime
[Main JVM runtime directory](https://github.com/platypusguy/jdk/tree/master/src/jdk.hotspot.agent/share/classes/sun/jvm/hotspot/runtime)

[JVM properties and debugging routines](https://github.com/platypusguy/jdk/blob/master/src/jdk.hotspot.agent/share/classes/sun/jvm/hotspot/runtime/VM.java)

### Bytecode Interpreter
[Main directory on Github](https://github.com/openjdk/jdk/tree/master/src/hotspot/share/interpreter)

[Actual bytecode interpreter](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/interpreter/zero/bytecodeInterpreter.cpp) (C++)

## JVM Class internals
[How a loaded class looks inside the JVM](https://hg.openjdk.org/jdk8u/jdk8u/hotspot/file/tip/src/share/vm/oops/instanceKlass.hpp#l43)

[Anatomy of object headers](https://openjdk.org/jeps/450)

[Implementing compressed object headers](https://mail.openjdk.org/pipermail/discuss/2021-March/005737.html)

[Object header: the Mark field (code)](https://hg.openjdk.org/jdk8/jdk8/hotspot/file/87ee5ee27509/src/share/vm/oops/markOop.hpp)

[Object header: notes on the hash code](https://wiki.openjdk.org/display/lilliput/Compact+Identity+Hashcode)

[java.lang.Class definition in JDK 21](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/Class.java)

[java.lang.Class definition in JVM Handwriting project](https://github.com/zhanglei86/jvm-handwriting/blob/6774e02ec38fbdeab7ef20fdccfc300f554e74ff/src/jvmgo/rtda/heap/class.go)

**Native JDK function handling**

[JNI Handles (C++)](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/jniHandles.hpp)

## JVM data items
[Java types](src/jdk.internal.vm.ci/share/classes/jdk.vm.ci.meta/src/jdk/vm/ci/meta/JavaKind.java)

[Symbolic references for constants; invokedynamic](https://openjdk.org/projects/amber/design-notes/constables)

## Char sets

[How the JDK chooses char sets](https://github.com/openjdk/jdk/blob/7fc8540907e8e7483ad5729ea416167810aa8747/src/java.base/share/classes/java/nio/charset/Charset.java#L609-L622)

[Determine language, variant, country of host](https://github.com/openjdk/jdk/blob/bebfae48e3f1643f2456d680d170dcc22f7231bf/src/java.base/unix/native/libjava/java_props_md.c#L432)

## Encoding file paths

sun.jnu.encoding:
[on UNIX](https://github.com/openjdk/jdk/blob/master/src/java.base/unix/native/libjava/UnixFileSystem_md.c#L97)

https://github.com/openjdk/jdk/blob/a1c942c02b65a7fc2a837d2bb43fa134dadcad11/src/java.base/share/native/libjava/jni_util.c#L910
https://github.com/openjdk/jdk/blob/a1c942c02b65a7fc2a837d2bb43fa134dadcad11/src/java.base/share/native/libjava/jni_util.c#L727-L792
https://github.com/openjdk/jdk/blob/739769c8fc4b496f08a92225a12d07414537b6c0/src/java.base/share/native/libjava/System.c#L121
The sun.jnu.encoding property is set to the same value as file.encoding, except on MacOS where they are both hardcoded to UTF-8.

## Logging
[JSR 51](https://jcp.org/aboutJava/communityprocess/review/jsr047/spec.pdf) which set out the basic logging capabilities

## Compiler Internals
[How the compiler decides between TABLESWITCH and LOOKUPSWITCH bytecodes](https://github.com/openjdk/jdk/blob/bde7a7ae03f51360227c9757b2ab3ddbff4df908/src/jdk.compiler/share/classes/com/sun/tools/javac/jvm/Gen.java#L1320)

## Libraries
[jdk.misc.Unsafe](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/jdk/internal/misc/Unsafe.java)

## Benchmark suites (for the future)

[Are we fast yet?](https://github.com/rochus-keller/Are-we-fast-yet)

[DaCapo JVM tests with apps](https://github.com/dacapobench/dacapobench/releases/)

[Debian Benchmarks Game](https://benchmarksgame-team.pages.debian.net/benchmarksgame/)

[Programming Language Benchmarks](https://programming-language-benchmarks.vercel.app/) Supersedes Debian Benchmarks

## Golang
[Go report card](https://goreportcard.com/report/github.com/platypusguy/jacobin)

## Related projects by others
[Ben Evans' partial JVM interpreter (in Rust)](https://github.com/kittylyst/ocelotter)

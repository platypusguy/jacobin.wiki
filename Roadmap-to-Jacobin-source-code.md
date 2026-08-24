This is a roadmap to the source code for Jacobin as of August 2026. (The symbol &#10066; indicates work to be done)

The JVM consists of a handful of fundamental parts:
* a command-line parser
* a classloader
* an execution engine
* garbage collection (GC) This is handled by go's built-in GC.
* many libraries

In a program in another language, the source tree would reflect this division of labor. However, go is persnickety about package layouts and will refuse to compile if packages have mutual dependencies. So the source tree is divided in part according to the logical layout and in part based on what's possible within the constraints of a go project structure. 

## Command-line parsing
Jacobin handles a subset of the JVM's command-line options. Currently, it accepts most basic options (those that are displayed with `java -help`), identifies the class name, and captures/passes in any program arguments. It also accepts command-line options from environmental variables, as described [here](https://github.com/platypusguy/jacobin/wiki/Command-line-Processing).

The initial handling of the command-line interface (CLI) is in [`jvm/cli.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/cli.go) The parsing of JVM options and setting of corresponding switches is done in [`jvm/option_table_loader.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/option_table_loader.go). That logic loads a table with all JVM options that Jacobin responds to and, for each entry, it references a first-class function to be executed when the option is specified. Instructions in option_table_loader.go explain how to add switches/options to be supported in Jacobin. 

As does HotSpot, Jacobin handles execution of class, JAR, EAR, WAR, and zip files. 

## Classloader
A classloader is a utility that parses a class file into useful fields, does some format checking, and places the parsed and checked data into the method area of the JVM. Jacobin's classloading is done in the [`classloader`](https://github.com/platypusguy/jacobin/tree/main/src/classloader) module. The heavy lifting is done by [`classloader.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/classloader.go), which begins with many of the data structures used in classloading and then has a variety of different functions for loading a class. The most important of these is `loadClassFromFile()`. 

`loadClassFromFile()` calls `parseAndLoadClass()`. This function calls the class-file parser (`parse()` in [`parser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/parser.go)), then format-checks the parsed file via a call to `formatCheckClass()` in [`formatCheck.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/formatCheck.go), and if all is successful, posts the parsed and format-checked data to the method area.

The executable bytecodes are verified in [codecheck.go](https://github.com/platypusguy/jacobin/blob/main/src/classloader/codeCheck.go).

&#10066; Expand verification to make use of Java's stack frame data.

In addition to loading the classes of the app, Jacobin (like the OpenJDK JVM) pre-loads a series of base classes from the JDK, which cover basic Java functionality. The location of those classes is specified by the `JACOBIN_HOME` environmental variable. This is handled by `LoadBaseClasses()` in [`classloader.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/classloader.go). 

In addition, references to many gfunctions are loaded at start up. gfunctions are JDK library functions that have been ported to go. They are loaded by a call to `MTableLoadGFunctions()` in [`gfunction.go`](https://github.com/platypusguy/jacobin/blob/main/src/gfunction/gfunction.go) This function is called at program start-up by `JVMrun()` in [`jvmStart.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/jvmStart.go), which is the main line that drives Jacobin. 

Parsing the class file, as mentioned above, is driven by `parse()` in
 [`parser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/parser.go). The class file consists of three main parts: some basic fields, the constant pool, and the attribute area. Java methods are attributes and found in the attribute area. `parse()` parses the initial fields. The constant pool (uniformly referred to in the code as `CP`) is parsed in
 [`cpParser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/cpParser.go) At present, the parsing of the CP should be complete and all Java record types are parsed as completely as needed for Jacobin. The code, however, is cumbersome due to go's lack of support for generics (even the basic generics in go 1.18 don't satisfy the needs of the CP parser). If need arises, this page can be expanded to explain how the CP data is parsed and, especially, how its data is stored for fast access.

Methods are complex attributes in Java. They are parsed by `ParseMethods()` in 
[`classloader/methodParser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/methodParser.go). Despite being attributes themselves, methods have attributes. 

Several class-file attributes of at present secondary importance are not parsed. These include attributes relating to annotations, modules, and packages.
 

### Java classes implemented in go

The classloader contains several Java classes that have been implemented in go. For example, 
[`javaPrintStream.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/javaIoPrintStream.go) These classes are explained here. When developing a JVM from scratch, it's beneficial to implement some Java classes in the development language. For example, println() in Java is a complex set of operations. Because an incipient JVM engine might not have all the capabilities to perform these operations, yet still want to print messages to the console, it's customary to write `println()` in the JVM implementation language. This was done in `javaPrintStream.go`, which implements various forms of `println()`. The comments in that file explain the way this is implemented.

The Java classes implemented in go are referred to as _gfunctions_. (They would normally be called _native_ functions, but that is a term of art in Java, with a different meaning. 

Go-style functions are loaded into Jacobin's [method table](https://github.com/platypusguy/jacobin/blob/main/src/classloader/mTable.go) (generally referred to as the MTable, or MT). The call to load the MTable with the go-style functions is made from the `StartExec()` function, which is where the actual bytecode execution begins. This is located in the `jvm` package in [`run.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/run.go). The MTable is part of the execution engine but is in the `classloader` package due to dependency requirements that go imposes. The MTable holds the name of a function in fully qualified form (e.g., `java/lang/System.currentTimeMillis()J`), a pointer to the function body, and a flag stating whether the function is Java method or gfunction. The first time a function is searched for by the execution engine, a pointer to it is placed in the MTable. On future look-ups, the engine checks the MTable first before doing the slower search through the class data, superclasses, etc. Because the engine _always_ checks the MTable for a method, inserting the gfunctions into it guarantees that they, rather than their Java counterparts, will always be executed.

The use of gfunctions in lieu of Java functions should also have performance benefits--in essence, it acts as a method cache--and so it's likely to continue in use even after the initial stages of Jacobin are complete.

Note that this MTable is JVM-wide: all executed functions are cached in it. This is _not_ how the MTable is implemented in HotSpot. There the method table is a per-class structure holding the functions addresses for that class _and_ for all the methods in that class's superclasses. 

Jacobin also makes use of a method cache. The two primary instructions for calling methods are invokevirtual and invokestatic. When these call a method they look up the definition of the method in the class's constant pool. From that definition, they find the method either in the method table or in a search of the classes, superclasses, and any associated interfaces. The second time a method is called, its entry in the method table is stored in a method cache and the data in the class's constant pool is updated to point to the cache entry. This significantly improves execution times in method execution. 

 
## Execution engine

The Jacobin execution, like the OpenJDK's, consists of one or more executing threads, each operating on a stack of frames, each of which represents a call to a method. Each method is executed by sequentially executing the bytecode instructions. If the method calls another method, a new frame is created and pushed onto the frame stack and execution begins at the first instruction of the called method. When that called method exits, its frame is popped off the frame stack and execution resumes on the instruction after the original method call. When all the frames in the stack of the `main()` thread have been popped off, the program exits and the JVM shuts down. 

In Jacobin, the execution engine's parts (except for the MTable) are primarily in the 
[`jvm`](https://github.com/platypusguy/jacobin/tree/main/src/jvm) module, with some elements also located in the 
[`thread`](https://github.com/platypusguy/jacobin/tree/main/src/thread) module and the 
[`frames`](https://github.com/platypusguy/jacobin/tree/main/src/frames) module.

### Threads
Threads are simple data structures, defined in [`jvmThread.go`](https://github.com/platypusguy/jacobin/blob/main/src/thread/jvmThread.go) containing a few fields of metadata and a pointer to the frame stack, known as the JVM stack. Threads are created and then added to the a linked list of threads `globals.Threads` in [`globals.go`](https://github.com/platypusguy/jacobin/blob/main/src/globals/globals.go) in the [`globals`](https://github.com/platypusguy/jacobin/tree/main/src/globals) module, which is simply a repository for select global data. The `MainThread` (the one with the `main()` method is created in the `StartExec()` function in 
[`jvm\run.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/run.go).

### Frames
Frames are data structures, defined in [`frames.go`](https://github.com/platypusguy/jacobin/blob/main/src/frames/frames.go). They contain all the needed execution environment for the present executing method. In addition to expected metadata (thread number, method name, pointer to the CP for this class, etc.), a frame contains the local variables, the operand stack, and the program counter (PC), which contains the location of the currently executing bytecode. 

The local variables and the nodes of the operand stack in Jacobin are all 64 bits wide. Using 64 bits avoids some complexities. For example, all primitives as well as pointers to objects can fit in the same-sized value. One size fits all, making many operations straightforward; for example, passing arguments to methods: In the handling of gfunctions, the functions are passed an array of 64-bit values (which can be zero-sized if there are no arguments to pass in). 

Frames in Jacobin each have their own program counter (PC). This is a slight variation from the OpenJDK JVM, which uses a single program counter in the thread metadata and updates it each time a frame is popped or removed. Keeping the PC with the frame makes tracking easier. 

The frame stack is not implemented as a stack, but as a linked list. The current frame is always the head node. New frames are pushed to the head and deleted there, which makes the next node the head node. It is defined in 
[`frames.go`](https://github.com/platypusguy/jacobin/blob/main/src/frames/frames.go) and called for the main thread in `StartExec()` in 
[`jvm\run.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/run.go)

### Bytecode execution

When a method is loaded into a frame, bytecodes are executed sequentially unless there are jump instructions. The execution is done via a dispatch table in `runFrame()` in [`jvm\run.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/run.go) with one method pointer for every bytecode instruction. These operations are largely unremarkable, except for method invocation. 

When a method is invoked (see `invokestatic` or `invokevirtual` bytecodes), the method is looked up in the MTable. If it's a go-style function, `runGmethod()` in [`goFunctionExect.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/goFunctionExec.go) is called. This creates a new frame for the function, pushes it onto the frame stack, and begins execution of the go-style function. This execution is still done via the `runFrame()` method, which identifies the frame as pertaining to a go-style function and calls `runGframe()` in 
[`goFunctionExect.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/goFunctionExec.go). It returns any return value from the called function and an error code. 

If the function returns a value, it is place on the operand stack of the calling function. This is done in `runFrame()`. Essentially, the code reaches into the next lowest frame in the frame stack and places the returned value on the operand stack. This is done with this code (where `fs` is the frame stack):

`if retval != nil {`\
  `  f = fs.Front().Next().Value.(*frames.Frame)`\
  `  push(f, retval.(int64))`\
`}`

Note the benefit of normalizing values to 64 bits. Java functions (and hence gfunctions) can return at most one value. By having all values normalized to 64 bits, any returned value can be pushed without regard to its type.
 
At present, all gfunctions are _terminal_ functions, in that they do not call other JVM-based functions, whether Java-style functions or go-style. So, when the gfunction returns, the frame is popped off the stack and processing resumes at the next bytecode after the original method call in `runFrame()`. 

If the method being called is a Java-style function (the majority of cases), a new frame is created and any passed-in arguments are popped off the operand stack of the calling function and placed into the called method's local variables. `runFrame()` is then called (this is a recursive call) and frame handling as well as returned variables are handled as they are with go-style functions described above.

Jacobin does handle exceptions in conformance with the HotSpot JVM. 

&#10066; Implement invokedynamic\ bytecode instruction
&#10066; Implement annotations

## Testing
From the very start, Jacobin has aimed for super-high reliability. It's goal is to fail only ways the OpenJDK would fail. Consequently, it has a large testbed, currently at more than twice the size of the codebase. In all the modules, there are go's unit test files, which end with the `_test.go` suffix. Presently, we develop on Linux and Windows, and we test on these platforms:

* Windows (Intel)
* Windows (arm)
* Linux (Intel)
* Linux (arm)
* MacOS (Intel)
* MacOS (arm/Apple silicon)

Beyond the unit tests are Jacobin's integration tests, which test a run of Jacobin against a single Java class. These tests are located in the 
[`wholeClassTests`](https://github.com/platypusguy/jacobin/tree/main/src/wholeClassTests) module. They rely on an executable version of Jacobin being located in the `\src` directory, which is called as a spawned process. These tests typically run Jacobin several times against a given class file found in the [`testdata`](https://github.com/platypusguy/jacobin/tree/main/testdata) folder. The source code for those Java classes is included as a comment in the test. For example, [`Hello3_test.go`](https://github.com/platypusguy/jacobin/blob/main/src/wholeClassTests/Hello3_test.go) runs Jacobin against the class [`Hello3.class`](https://github.com/platypusguy/jacobin/blob/main/testdata/Hello3.class) in `\testclass`. The Java source code for `Hello3.class` is found in the comments in [`Hello3_test.go`](https://github.com/platypusguy/jacobin/blob/main/src/wholeClassTests/Hello3_test.go). On each test run, different logging levels are set, and the data and output are verified. These tests take a long time to run. To run the Jacobin tests without running these integration tests, use the `-short` option on the command line. (Note that `-short` is an option in the [standard go test framework](https://pkg.go.dev/testing).) For example:

`go test -short .\...`

Eventually, Jacobin will be tested against standard JVM test suites, likely starting with the [Malva test suite](https://github.com/jatovm/malva), [Eclipse Aqavit](https://projects.eclipse.org/projects/adoptium.aqavit) and progressing to the Oracle TCK test suites. 

[Note: this description is accurate as of March 2022.]










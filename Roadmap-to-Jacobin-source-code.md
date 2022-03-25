This is a roadmap to the source code for Jacobin as of March 2022. (The symbol &#10066; indicates work to be done)

The JVM consists of a handful of fundamental parts:
* a command-line parser
* a classloader
* an execution engine
* garbage collection (GC) This is handled by go's built-in GC.
* many libraries for doing additional tasks

In a program in another language, the source tree would reflect this division of labor. However, go is persnickety about package layouts and will refuse to compile if packages have mutual dependencies. So the source tree is divided in part according to the preceding and in part based on what's possible in a go project structure. 

## Command-line parsing
Jacobin handles a subset of the JVM's command-line options. Currently, it accepts many basic options (those that are displayed with `java -help`, identifies the class name, and captures/passes in any program arguments. It also accepts command-line options from environmental variables, as described [here](https://github.com/platypusguy/jacobin/wiki/Command-line-Processing).

The initial handling of the command-line interface (CLI) is in [`jvm/cli.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/cli.go) The parsing of JVM options and setting of corresponding switches is done in [`jvm/option_table_loader.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/option_table_loader.go). This file loads a table with all JVM options that Jacobin responds to and for each entry includes a first-class function that is executed when the option is specified. Instructions int option_table_loader.go explain how to add switches when they are supported in Jacobin. 

&#10066; Jacobin expects a class name to end in .class, whereas the OpenJDK JVM expects no extension. Follow the JVM convention. (required)\   
&#10066; Support for JAR (and EAR, WAR) files. (required)\
&#10066; Support for the -cp and -classpath options (required)\
&#10066; Separate parsing routines for switches that begin with the `-X:` and `-XX:` prefixes (not urgent)

## Classloader
A classloader consists of a utility that parses a class file into useful fields, does some format checking, and places the parsed and checked data into the method area of the JVM. Jacobin's classloading is done in the [`classloader`](https://github.com/platypusguy/jacobin/tree/main/src/classloader) module. The heavy lifting is done by [`classloader.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/classloader.go), which begins with many of the data structures used in classloading and then has a variety of different functions for loading a class. The most important of these is `loadClassFromFile()`. 

`loadClassFromFile()` calls `parseAndLoadClass()`. This function calls the class-file parser (`parse()` in [`parser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/parser.go)), then format-checks the parsed file via a call to `formatCheckClass()` in [`formatCheck.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/formatCheck.go), and if all is successful, posts the parsed and format-checked data to the method area.

In addition to loading the classes of the app, Jacobin (like the OpenJDK JVM) pre-loads a series of base classes from the JDK, which cover basic Java functionality. The location of those classes is specified by the `JACOBIN_HOME` environmental variable. This is handled by `LoadBaseClasses()` in [`classloader.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/classloader.go). 

Another set of classes is preloaded, namely the classes referenced by the main application class. These are preloaded by `LoadReferencedClasses()` in `classloader.go`. It is called at program start-up by `JVMrun()` in [`jvmStart.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/jvmStart.go), which is the main line that drives Jacobin. This preloading is done in parallel with the execution of the main class, via the use of a channel and a wait group. (Note: originally this parallelization was a proof of concept and the idea was to also parallelize the preloading of the base classes. However, on standard hardware, the roughly 1400 base classes load in Jacobin in less than 500ms, so it's no clear that parallelizing would add much in terms of performance, although it's certainly something to explore whenever optimization becomes a primary goal.)

Parsing the class file, as mentioned above, is driven by `parse()` in
 [`parser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/parser.go). The class file consists of three main parts: some basic fields, the constant pool, and the attribute area. Java methods are attributes and found in the attribute area. `parse()` parses the initial fields. The constant pool (uniformly referred to in the code as `CP`) is parsed in
 [`cpParser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/cpParser.go) At present, the parsing of the CP should be complete and all Java 11 record types are parsed as completely as needed for Jacobin. The code, however, is cumbersome due to go's lack of support for generics (even the basic generics in go 1.18 don't satisfy the needs of the CP parser). If need arises, this page can be expanded to explain how the CP data is parsed and, especially, how its data is stored for fast access.

Methods are complex attributes in Java. They are parsed by `ParseMethods()` in 
[`classloader/methodParser.go`](https://github.com/platypusguy/jacobin/blob/main/src/classloader/methodParser.go). Despite being attributes themselves, methods have attributes. These are incompletely parsed at present--sufficiently for Jacobin to function properly, but not enough to provide advanced features, such as debugging, etc.

Several class-file attributes of at present secondary importance are not parsed. These include attributes relating to annotations, modules, packages, etc.

The format-checking performed by the Jacobin classloader both exceeds the JVM spec in some ways and is incomplete in other ways. The goal of format checking is to make sure that the class file has not been accidentally altered. It's an integrity check done by validating data fields against each other, validating sequences of items, data ranges, etc. It's required of all classes. _Validation_, in JVM terms, is a separate process that entails more advanced checking to make sure that there is no malicious insertion of code. Per the JVM spec, class files are validated at various points in the initialization process (except for classes taken from the JDK/JRE, which are presumed to not be malicious.) Jacobin presently does very few of these checks and assumes any class it executes is legitimate. 


&#10066; pre-load classes from Java 11 SDK, rather than from unzipped classes in `JACOBIN_HOME` (required). This will also close 
[GitHub issue #7](https://github.com/platypusguy/jacobin/issues/7)\
&#10066; parse all remaining class and method attributes (eventually, not a priority)\
&#10066; plan out the extent to which initialization, linking, and preparation steps need to be done and how to best sequence them (priority)



 





## Command line:

* Syntax for running a JAR or ZIP file is the same. 
* Syntax for running a class: the same as HotSpot
* Syntax for various traces are substantially different:
  * -trace:check shows the results of code checking of executed non-JDK classes
  * -trace:class shows data on the loading of classes 
  * -trace:cloadi shows data on classloader intialization
  * -trace:init shows data on process intialization
  * -trace:inst shows data on every executed instruction, including class, method, instruction and contents of op stack
  * -trace:verbose shows data from inst and class options above, plus some additional data
* -strictJDK presents exception and error literals that duplicate closely their HotSpot equivalents. Use only if you need close fidelity on error messages, otherwise, Jacobin error messages tend to be more detailed.

In HotSpot, command-line options that use the -XX: prefix indicate experimental features that might be of value to the user. We use the same convention. Here are Jacobin's experimental options:
* -XX:-cacheMethods disables method caching, which is enabled by default. Using this option will slow program execution

## Libraries:

In the `printf()` family of functions, (`printf`, `sprintf`, etc.), the escape for bytes (`%b` or `%B`) are not presently supported. 
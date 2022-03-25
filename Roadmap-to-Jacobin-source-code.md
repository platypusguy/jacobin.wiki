This is a roadmap to the source code for Jacobin as of March 2022.

The JVM consists of a handful of fundamental parts:
* a command-line parser
* a classloader
* an execution engine
* garbage collection (GC)
* many libraries for doing additional tasks

In a program in another language, the source tree would reflect this division of labor. However, go is persnickety about package layouts and will refuse to compile if packages have mutual dependencies. So the source tree is divided in part according to the preceding and in part based on what's possible in a go project structure. 

## Command-line parsing
Jacobin handles a subset of the JVM's command-line options. Currently, it accepts many basic options (those that are displayed with `java -help`, identifies the class name, and captures/passes in any program arguments. It also accepts command-line options from environmental variables, as described [here](https://github.com/platypusguy/jacobin/wiki/Command-line-Processing).

The initial handling of the command-line interface (CLI) is in [`jvm/cli.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/cli.go) The parsing of JVM options and setting of corresponding switches is done in [`jvm/option_table_loader.go`](https://github.com/platypusguy/jacobin/blob/main/src/jvm/option_table_loader.go). This file loads a table with all JVM options that Jacobin responds to and for each entry includes a first-class function that is executed when the option is specified. Instructions int option_table_loader.go explain how to add switches when they are supported in Jacobin. 




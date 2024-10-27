Jacobin contains a tracing facility with a set of independent areas of coverage. Unlike traditional logging functions that are vertical in nature (sever, warning, info, etc.), the jacobin trace subsystem is horizontal in nature. In this way, developers and users can capture activity on one or more a selected subsystems.

To enable tracing, the following keyword parameter is employed:
```
	-trace=<selections>   display selected tracing to the console
                              where the <selections> are one or more of the following separate by commas (,):

                        * init - process initilization
                        * cloadi - classloader initialization
                        * inst - bytecode interpreter trace
                        * class - class & method support for the interpreter
                        * verbose - inst, class, and more details of the interpreter 
```
For example, to trace just the process initialization and the class loader initialization, one would specify the following on the command line:
```
	jacobin -trace=init,cloadi <class or jar file>
```

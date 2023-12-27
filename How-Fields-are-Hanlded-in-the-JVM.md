## Overview

Fields in Java can be divided into roughly three categories: 
* local variables (these occur and live inside a method), 
* instance variables (fields that exist inside an instantiated class), 
* class variables (which are static fields). 

Each of the three types is handled differently by Jacobin and most JVMs.

It's worth noting that the JVM specification says very little about how objects are implemented and how their fields are handled. As long as the required operational features are delivered, the JVM has wide latitude in how it implements fields. However, most JVMs roughly follow the approaches described here.

Fields contain two types of values: 
* primitives (such as ints, longs, doubles, etc.)
* objects (which are allocated on the stack)

Among objects, there is an additional division: regular objects and arrays. Arrays are objects in all the usual ways except that they are created using a special set of instructions. 

Let's look at these various field types in greater detail

## Local variables

Local variables are local to a method. They are created on the method's operand stack. So, if your method declares `int i`, then the JVM increases the stack by four bytes, which is where the `int` will be stored. When the method exits, the stack memory is reclaimed by the JVM and the local variabe `i` ceases to exist.



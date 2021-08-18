Jacobin is a project to write a JVM in Go

The intent is to develop a JVM that is fairly capable: running classes and JARs correctly and quickly. It aims to support all the features of Java SE 11 except for: the JIT, FFI (foreign function interface, which Oracles is rewriting entirely), and the security manager (which Oracle recently proposed to remove entirely from the JDK).

Because part of the motivation for this project is educational, the source code is heavily commented and should be useful to those interested in examining the mechanisms and operations of the JDK.

One question that might arise is: why use Go? In this [blog post](http://binstock.blogspot.com/2021/08/a-whole-new-project-jvm.html), I discuss my examination of suitable languages and why ultimately I chose Go. It also clarifies some of the rationale for the project.

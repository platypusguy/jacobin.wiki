In its simplest form, here's what happens when an error or exception is thrown: the class of error/exception, such as `NullPointerException` (which is a class in `java.lang`) is instantiated and initialized. It is then thrown, which is performed by the `ATHROW` bytecode. That bytecode checks to see whether there are any `catch `processors for this exception in the present method or any of the predecessor frames on the JVM stack. If there is one, all intervening frames are removed from the stack and the logic of the `catch `processing is executed. If none exists, then `ATHROW` executes the default action (dump a stack trace) and exit the program. 

The bytecode for a one-line program that throws an exception is:

`0: new           #7                  // class java/lang/NullPointerException`

`3: dup`

`4: invokespecial #9                  // Method java/lang/NullPointerException."<init>":()V`

`7: athrow`

which simply instantiates the object, calls the constructor, and then executes `ATHROW`.

Instantiating `NullPointerException` requires going up all the superclasses, which starting from the bottom are:

`java.lang.RuntimeException` -> `java.lang.Exception` -> `java.lang.Throwable` -> `java.lang.Object`

Of these, `java.lang.RuntimeException` and `java.lang.Exception` are primarily classes that call methods in `java.lang.Throwable`


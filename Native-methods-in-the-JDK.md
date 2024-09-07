As mentioned in [the post about the project's three-year anniversary](https://binstock.blogspot.com/2024/09/at-3-year-mark-brief-look-at-history.html), one of the biggest (and rather unexpected) challenges of writing a JVM is how many of the JDK library methods are native functions. Calling them from golang is quite a challenge. 

In the attempt to do this without resorting to writing non-golang code, we've examined CGO and the excellent [purego](https://github.com/ebitengine/purego) library, as well as the JDK facilities, JNI (the Java Native Interface, which is being phased out) and FFM (Foreign Function and Memory API, which is the Java 21 replacement for JNI). [@texadactyl](https://github.com/texadactyl) has written a lot of code testing these solutions--each of which suffers from an important drawback. 

As of v. 0.6.0, we're trying a new approach. (Note: This is experimental and might be discarded. If so, we'll update this page.)

The fundamental problem is that despite the addition of FFM in Java 21, the JDK still relies significantly on JNI to call C-based functions. These functions are part of the JDK distribution and located in lib files (for UNIX/Linux-based systems) and DLLs (on Windows). Calling native functions through JNI has all the limitations that were articulated in the various JEPs (Java Enhancement Proposals) for replacing it: JNI is very finnicky, very brittle, and poorly documented.

Notes on the remaining write up: 

* g functions
* n functions
   -- generate gob file indexing native functions to libraries
   ---- generated the first time Jacobin is run, just like the gob file for the JDK
   ---- read and loaded into Jacobin, the first time a native functions is called. So, lazy loading.
   ---- use the same kind of file naming convention use by the JDK library gob file, so that the JDK edition is reflected in the file name
   -- use n functions only when it's not feasible to use a g function
   -- avoid n functions as much as possible if they require JNI-specific constructs
   -- use purego library to call the function
   -- consider creating purego templates corresponding to, for example, methods that take a string and return a string, take an int and return an int, etc.
  




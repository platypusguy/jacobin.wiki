**v. 0.4.0** Started: 11 Aug 2023
* Migration to golang v. 1.21 (JACOBIN-330)
* Implemented static initializer blocks (JACOBIN-339)
* Added a method-lookup table to class instances (JACOBIN-345)
* Added detailed dump of JVM frame stack on errors (JACOBIN-360)
* Added ATHROW bytecode, handling of uncaught exceptions with source line # (JACOBIN-401, JACOBIN-415)

**v. 0.5.0** Started: 28 Feb 2024
* Implemented LOOKUPSWITCH and TABLESWITCH bytecodes (JACOBIN-471, JACOBIN-484)
* Implemented WIDE, GOTO_W bytecodes (JACOBIN-487, JACOBIN-492)
* Implemented JSR, JSR_W, and RET bytecodes (JACOBIN-469)
* Interning of Java strings (JACOBIN-463)
* Added lookup of superclass methods in INVOKEVIRTUAL (JACOBIN-438)
* Implemented java.lang.System.arraycopy method (JACOBIN-476)
* Created a uniform way of throwing internal exceptions (JACOBIN-495)
* Simplified the way to call gfunctions--that is, Java functions implemented in golang (JACOBIN-519)
* Explored using Purego for calling native functions from Jacobin
* Canonicalized the way methods are descriped internally to Jacobin (JACOBIN-575)

**v. 0.6.0** Started: 31 Aug 2024
* Moved to supporting Java 21 (JACOBIN-577)
* Replaced logging system with new simplified, more useful tracing system (JACOBIN-498)
* Migrated interpreter to new faster, simpler implementation (JACOBIN-592)
* Added preparation of a loaded class file (JACOBIN-618)
* Added deeper code-checking (JACOBIN-616)
* Created jj framework, which enables a Java program to call Jacobin functions, while doing nothing when running on other JVMs (JACOBIN-626)

**v. 0.7.0** Started: 28 Feb 2025
 (Mostly consolidating and cleaning up the codebase)
* Migrated to go v. 1.24 (JACOBIN-636)
* Migrated go.mod to its standard location (JACOBIN-767)
* Completed full implementation of classpath search (JACOBIN-321)
* Substantial expansion of native implementation of JDK libraries (JACOBIN-769, -770, and many others)
* Added more than 500 unit tests (JACOBIN-726)

**v. 0.8.0** Started: 31 August 2025
* Implemented use of java/lang/Thread for the main program thread (JACOBIN-732)
* Made JAR and zip file handling on command line conform tightly to JDK/HotSpot (JACOBIN-745)
* Implemented Java threads via goroutines (JACOBIN-806)
* Made INVOKEINTERFACE handling conform tightly to the JVM spec (JACOBIN-500)
* Fuller implementations of MONITORENTER and MONITOREXIT bytecodes--previously minimally implemented (JACOBIN-807)

**v. 0.9.0** Started: 28 Feb 2026
* Migrated to golang v. 1.26.x (JACOBIN-863)
* Expanded LDC instruction to work with static synchronized methods (JACOBIN-878)
* Moved java/lang/Class instances into the metadata for the loaded class (JACOBIN-886)
* Implemented method caching for INVOKEVIRTUAL and INVOKESTATIC (JACOBIN-742)

**v. 0.9.100 ** Started: 31 Aug 2026
* Migrated to golang v. 1.27.x (JACOBIN-979)
* Greatly expanded support for locking on multithreaded code
* Added display of stats at program end. Use the -trace:stats CLI option (JACOBIN-971)

**v. 0.9.200 ** Started 1 Dec 2026
* Conversion of op stack operands to new non-interface format (JACOBIN-1018)
* Conversion of arithmetic bytecode instructions to in-place operations (JACOBIN-1019)


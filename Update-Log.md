**v. 0.4.0** Started: 11 Aug 2023

* Migration to golang v. 1.21 (JACOBIN-330)
* Implemented static initializer blocks (JACOBIN-339)
* Added a method-lookup table to class instances (JACOBIN-345)
* Added detailed dump of JVM frame stack on errors (JACOBIN-360)
* Added ATHROW bytecode, handling of uncaught exceptions with source line # (JACOBIN-401, JACOBIN-415)

**Aiming to complete by 11 Feb 2024** (ranked in priority order):
1. * Catching exceptions (JACOBIN-401)
2. * Unified way of accessing fields in an object (JACOBIN-414)
3. * If time permits: Refine how an object reference is passed to native Golang functions (JACOBIN-427)
4. * If time permits: improving how statics are handled (JACOBIN-399, JACOBIN-419, JACOBIN-428)
And, as always, more tests!


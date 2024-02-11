While we anticipated many of the difficulties we've faced writing Jacobin, one we didn't foresee is how much the JDK relies on native functions. For the time being, we've replaced those native functions with equivalents written in go. We call these gfunctions. While they're native, in the sense they're not executed inside the JVM proper, we don't call them "native functions," because we reserve that term for the JDK's native functions (written in C and C++), which we might eventually call from within Jacobin.

## gfunction basics

gfunctions are executed in the interpreter similarly to Java methods. The function is looked up in the MTable (a large permanent cache containing all functions/methods that have been called). Each time a function is called that's not in the MTable, it's first added to the MTable and then executed. In order to have Jacobin use gfunctions used rather than the JDK's native functions, we preload all the gfunctions into the MTable at Jacobin startup. (see `MTableLoadNatives(MTable *classloader.MT)` in `gfunction.go`) 

Here is how a gfunction is defined (see `gfunction.go`):

`    type GMeth struct {`
	`ParamSlots   int`
	`GFunction    func([]interface{}) interface{}`
	`NeedsContext bool `
    `}`

When a gfunction is called, Jacobin looks it up in the MTable. It's found there and returns the entry, which has a "G" flag set, identifying it as a gfunction. The interpreter then sets up a frame for the gfunction and executes it. 

All gfunctions have the same signature: they receive an array of `any` (the go alias for an empty interface) and they return a single instance of any. Obviously, gfunctions that take no parameters are passed an empty array, and gfunctions that are declared void return `nil`.

## Getting execution-context data

Because gfunctions are native, they do not have the ability to access Jacobin's internal data items, unless those are specifically passed. However, because we want gfunctions to have the same number of parameters as their JDK counterparts, we don't pass execution-context data through the parameter list. Rather, if a gfunction requires access to the context data, a flag in its definition identifies this need (boolean `NeedsContext`, which defaults to false). When Jacobin is setting up the frame for execution of the gfunction, it checks this flag and if it's set to true, an additional parameter is appended to the array of passed parameters. (see `runGmethod()` in `goFunctionExec.go`) The gfunction know that context data is there because of the flag. 

The passed context data is a pointer to the frame stack for that particular thread. The presently executing function/method is always the one at that top of the stack (which is implemented in Jacobin as a list). In this way, the 


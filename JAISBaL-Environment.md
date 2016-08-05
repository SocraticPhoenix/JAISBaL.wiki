###Function Contexts
Every function in JAISBaL has it's own context. Function contexts each have their own stack, parent stack, and locals. The main function has an empty parent stack. Functions can specify arguments, and these arguments are loaded from the function's parent stack (the stack of it's calling function), into the locals. Loops and if-statements are run by changing the current instruction index of a function context, basically they use goto's. 

###Design
JAISBaL is heavily inspired by the JVM, and has both a stack and variable register. Variables are registered at 64-bit indices, and can be stored and loaded on a whim. JAISBaL is technically statically typed, but most instructions attempt to define behavior for all possible operands. Moreover, numbers are represented as arbitrary precision [BigDecimals](https://docs.oracle.com/javase/7/docs/api/java/math/BigDecimal.html), and can be converted to and from strings.

###Security
JAISBaL has a built in security system that prevents 'dangerous' instructions from being run. The system works by taking a maximum 'danger level' and blocking any instructions that have the same, or greater dangler level. Below is a list of danger levels, and what instruction they're applied to. (Note that this can sometimes be confusing, as a security level of 100 blocks nothing, whereas a security level of 0 blocks everything).

| Level | Description |
| -----|---------- |
| 0-9 | Normal instructions, ones which only modify the stack and local variables in the JAISBaL environment |
| 10-19 | Instructions which **read** from URLs or other network sources |
| 20-29 | Instructions which **read** from files or other local sources |
| 30-39 | Instructions which **write** to URLs or other network sources |
| 40-49 | Instructions which **write** to files or other local sources |
Danger levels are in groups 10 so that more minute control can be applied to instructions in the future, but for now instructions will only have the values 0, 10, 20, 30, and 40. Also, it should also be noted that the danger level of each instruction is recorded in the JAISBaL Instruction Reference.
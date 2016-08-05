##Syntax
Every JAISBaL file must define its parsing type. If the first character of a file is '#' then verbose parsing is used, otherwise, character parsing is used.
###Basic Syntax
JAISBaL files have the general format
```
# \# Optional verbose specifier #\
⦅
  \# Snippet block #\
⦆
(
  \# Function block #\
)
\# Main function #\
```
and comments are enclosed between `\#` and `#\`

###Verbose Parsing
If the parser is set to verbose, instructions will be assumed to be on separate lines, and **arguments will not be defined by instructions**, instead the argument for an instruction is whatever value is separated by a space, and directly after 

###Value Parsing
JAISBaL supports strings, numbers, and arrays. Anything not interpretable as a number or an array becomes a string, and numbers can be converted to strings for instructions or functions that only accept strings. A number is a valid java [BigDecimal](https://docs.oracle.com/javase/7/docs/api/java/math/BigDecimal.html), and can optionally start with a '-', continue with an arbitrary number of digits, and have an optional decimal part. The "pushnum" instruction will read until a number is terminated, and push that number. A string consists of any sequence of digits, including escaped characters such as `\n`, `\t`, `\}`,`\,`, `\[`, and `\]`. The "pushterm" instruction pushes a value up to the '}' terminating character. Finally, there are arrays. So far, we've only discussed unboxed values, a boxed JAISbaL value is of the form `[<value>]` and they can be nested. An array is simply a list of boxed values, so the an array of the characters in "array" would look like this: `[a][r][r][a][y]`. Furthermore, these boxes can be nested to create array-arrays, like so: `[[a][r][r]][[r][a][y]]`. This is an array of the array "arr" and the array "ray".

##Language Concepts
JAISBaL is an imperative, procedural, functional language vaguely inspired by an OOP language. To explain, JAISBaL imperatively executes instructions, and can be written in a functional style, furthermore, the environment is heavily inspired by the Java JVM. 

###Environment
JAISBaL programs have a stack and registry. Values are manipulated and calculations are made on the stack, while variables are stored in the registry. JAISBaL controls what variables are available where with 'function contexts.' Every function context has its own stack and its own registry. It should be noted that individual functions do not necessarily have there own function contexts, and function contexts are not always created by just functions.

###Program Elements
JAISBaL programs are organized into three separate parts, snippets, functions, and the main function. Syntactically speaking, snippets are defined between '⦅' and '⦆' at the beginning of the program, functions are defined between '(' and ')' after the snippet block, and the main function is a list of instructions directly after the function block. Both snippets and functions are defined the same way. To save a couple bytes when golfing, if a function name is one character long, it can simply be prepended to the instruction list, for example, a verbose function printing "hello world," with the name 'h' would be:
```
h
    printterm hello world}
```
Of course, conventional functions will likely have names more than one character, so function names longer than a single character can be terminated with a ':' meaning that a function printing "hello world," with the name "hello" would be defined like so:
```
hello:
    printterm hello world}
```
This is where the similarities between snippets and functions end. Functions can accept parameters, whereas snippets cannot. Function arguments are defined directly after a functions name, and are terminated with a '}.' It should be noted that the terminating '}' can be excluded if the next character is not a type. A function accepting a single argument, and printing it, named "print" would be defined like so:
```
print:
?}
    popout
```
There are two types of arguments in JAISBaL, string, or "s" and number, or "n." The "?" represents an unknown type, and "a" represents an array. Array types are defined by "a" followed by another type, the type of the elements of the array. An array of any type would be "a?" an array of numbers would be "an" and an array of arrays of strings would be "aas." Furthermore, you can also require an array of a certain length by appending a number directly after an array, so a six-element array of numbers would be "a6n," a ten element array of six element arrays of strings would be "a10a6s." As an additional note, "?" will accept **any** type, not just "s" or "n," but also every array. There is also a so called "implicit" type, symbolized by "i," it does not request values, but rather indicates that if there is ever a stack underflow, input should be requested from the user. It works only in the function that declares it as an argument, and the other arguments given will still be requested from the parent stack. If the main function has no arguments, it will automatically become implicit.

Finally, multiple functions and snippets can be separated by ',' so two functions that print two different versions of hello world could be represented as so:
```
hello1:
    printterm Hello World}
,
hello2:
    printterm Hello\, World!}
```
note that the comma in the second hello world is escaped. This is required so that the parser does not start to read another function in the middle of the "printterm" instruction, however, if it was the main function escaping the comma would not be required.

So that's all the syntax out of the way, but what exactly are functions and snippets? Both functions and snippets are simply lists of instructions. Functions open their own function contexts, whereas snippets operate in the same function context as they are called in. Snippets cannot take arguments, because they have access to both the stack and register of their caller. Functions take arguments in reverse order from their caller's stack, and store them in their registers, starting at var0 and continuing up until every argument is stored. So a function defined like so:
```
func:
sn}
    load 0
    popoutln
    load 1
    popoutln
```
will load a string, print it, load a number, and print it. Furthermore, the caller of the function must have the top value of the stack as a number, and the second value of the stack a string.

The main function operates slightly differently. Instead of storing arguments in local variables, it instead pushes them to the stack, in reverse order. This means that its first argument will be on the top of the stack, the second argument the second value on the stack, so on and so forth.

Furthermore, there is one more special function. The "prep" function. The prep function is defined as a normal function, with the name "prep" and it may not have arguments. The prep function is directly after a program has been parsed, and is usually used to execute "import" and "importutf" statements.

##Examples
The most fleshed out example program currently written in JAISBaL is a [brainf**k](https://esolangs.org/wiki/Brainfuck) interpreter. The interpreter is available [here](https://github.com/SocraticPhoenix/JAISBaL/tree/master/src/examples/brainfk).
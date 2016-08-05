##The JAISBaL Command Line Tool
Arguments for the JAISBaL command line tool are entered in key-value pairs, such as "mode=file" or "action=exec." See the table below for arguments.

| Argument | Acceptable Values | Description | Optional? |
| -------- | ----------- | ---------- | ---------- |
|mode |file, input, gui | defines the input mode for the tool | true (input assumed)|
|content | JAISBaL program | defines the input for mode=input or mode=gui| false (when mode=input)|
|file | Existing File |defines the input for mode=file or mode=gui| false (when mode=file)|
|encoding| utf8, jaisbal| defines the character encoding for file=...| true (jaisbal assumed) |
|target-encoding | utf8, jaisbal | defines the target character encoding for mode=file | true (jaisbal assumed) |
|exec-number| integer | defines the number of times to run the program for action=exec| true (1 assumed) |
|exec-time| integer | defines the maximum runtime, in milliseconds, of the program for action=exec| true (infinite assumed |
|input[x] | A comma separated list of input| defines the input for the program for action=exec. There can be up to [exec-number] of these arguments, each one specifying the arguments for its given run. Indices start at 0, so input0 defines input for the first run | true |
|action | exec, minify, explain, encode| defines the action the tool should take| false |
|security  |  integer | defines the security level of the current program (see [environment](https://github.com/SocraticPhoenix/JAISBaL/wiki/Environment)) | false (100 assumed) |
###Actions
- exec : executes the program exec-number times, and exits after exec-time milliseconds have passed, or execution is finished
- minify : minifies the given program, and either outputs it to the screen (mode=input) or writes it to the file (mode=file)
- explain : expands and provides a step-by-step explanation for the given program, and either outputs it to the screen (mode=input) or writes it to the file (mode=file)
- encode : reads input as encoding, and writes it to target-encoding. Outputs the result to the screen (mode=input), or writes it to the file and outputs it to the screen (mode=file)

##The JAISBaL GUI
The JAISBaL GUI provides most of the functionality of the command line tool in a nice little window. It can be opened by either specifying no arguments when opening the command line tool (i.e. by double clicking the .jar), or by specifying mode=gui. The GUI will ignore any action=, input=, or input-file= arguments, but will load input from either content= or file=, and will take note of encoding= and target-encoding= arguments, using to open a file= and set the default save encoding. In the GUI, the top text area is the program, the middle is the output, and the small bottom one is the input. Pressing "enter" in the input box will send it's current content to the input queue. I'm no GUI wiz, so at the moment file names must be typed out in the file box at the bottom of the window if you want to save or load.

###Download
The JAISBaL command line tool has its entry point in the main [JAISBaL](https://github.com/SocraticPhoenix/JAISBaL/blob/master/src/main/java/com/gmail/socraticphoenix/jaisbal/JAISBaL.java) file, and a compiled version can be found published [here](https://dl.bintray.com/meguy26/Main/com/gmail/socraticphoenix/JAISBaL/)

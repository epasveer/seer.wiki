![alt](url)## Introduction

Seer supports most types of breakpoints that gdb provides.  Here is the supported list.

* [Breakpoints](#breakpoints) - Typical breakpoint that stops execution at a line of code.
* [Watchpoints](#watchpoints) - Stop execution if a variable is accessed (read, write, or read/write).
* [Printpoints](#printpoints) - Prints a "printf" style message at a line of code. The program then continues.
* [Catchpoints](#catchpoints) - Stop execution when a certain event happens.
    * C++ throw/rethrow/catch
    * Shared library load/unload
    * Ada exception/handlers/assert
    * Signal, fork, vfork, exec, and syscall
* [Tracepoints](#tracepoints) - Record data at a line of code without stopping. The program then continues.

Gdb's documentation on breakpoints: https://sourceware.org/gdb/current/onlinedocs/gdb.html/Breakpoints.html

### Breakpoints

This is the typical type of breakpoint. It stops the execution of your program when a ***location*** is reached. This is Seer's dialog to create a breakpoint.

![image](https://github.com/user-attachments/assets/6619d3ba-73d1-4148-be10-d7f45de6be7f)

The ***location*** of the breakpoint can be provided in one of 4 ways.

* A filename and line number.
* A function name. Execution stops just after the function is entered.
* A label. eg: a C/C++ label like "LOOP:". This can be used with Function for finer scoping. eg: A label within a certain function.
* An address. Execution stops when the address is reached.

The ***type*** of breakpoint specifies certain breakpoint attributes.

* Temporary - Create a temporary breakpoint. It is deleted after the breakpoint is reached.
* Hardware - Request a hardware breakpoint. This is off by default. If the target can't provide one, gdb reports an error.
* Pending - If the current debug information loaded from the executable doesn't know about the ***location***, then still allow the breakpoint. Useful for code in shared libraries that aren't loaded yet.
* Disabled - Create the breakpoint and mark it as disabled. It can be enabled later via the Breakpoints tab.
* Condition - Add a simple condition to the breakpoint. eg: break if ```loop == 10```.
* Ignore Count - Ignore the first N times the breakpoint is reached.
* Thread Id - The breakpoint applies to a specific thread id.

Condition and Ignore Count can also be changed after the breakpoint is created. See [Breakpoint Modifiers](#breakpoint-modifiers).

There are 3 ways to create a breakpoint.

* Double-click on a line of code. This will create a "quick" breakpoint.

![image](https://github.com/user-attachments/assets/0d6a89e5-2b53-43b6-b3a8-d9be8aed1d78)

* Right-click on a line of code. This will bring up the breakpoint dialog.

![image](https://github.com/user-attachments/assets/4696c2cc-92de-4e4f-b373-10466dbc9cef)

* Click on "Add a New Breakpoint" in the Breakpoints tab. This will bring up the breakpoint dialog.

![image](https://github.com/user-attachments/assets/d4f18b0b-d086-4ae5-be4a-8607b93b098e)

The created breakpoints will appear in the Breakpoints tab. They can be further modified by the controls on the right.

![image](https://github.com/user-attachments/assets/e2ac283a-6107-4442-8f8f-e5923d76022c)

They can also be saved to a file for later use by another debug session, and reloaded from the saved file.

![image](https://github.com/user-attachments/assets/7a04c449-f541-4a70-82a4-84342524a1fd)

Finally, if you click on the breakpoint icon in the source editor, you can bring up the breakpoint's details.

![image](https://github.com/user-attachments/assets/0cd58f0e-4ab1-4998-a6b3-f74e16b71b32)

### Watchpoints

A Watchpoint monitors if a variable (or expression) is accessed. If so, the execution is stopped at the line of code, including the machine language code if the Assembly tab is shown.

Create one from the Watchpoints tab. Enter the variable or expression to watch and pick one of these types of access.

* Read Access - If the variable is read from.
* Write Access - If the variable is written to.
* Read/Write Access - If the variable is read from or written to.

A message is printed to the Message tab if a Watchpoint is triggered.

### Printpoints

A Printpoint is a type of breakpoint that merely prints a message when a ***location*** is reached. The message is printed and the execution resumes. It's like adding a ```printf()``` to your code without recompiling. Gdb calls these "dprintf" breakpoints.

The ***location*** is given the same way as a breakpoint (filename and line number, function, or label). Then provide:

* Format - A ```printf()``` style format string. Don't forget the ```\n```. eg: ```"i=%d name=%s\n"```
* Arguments - The variables to print, separated by a space. eg: ```i name```

A Printpoint can also be Temporary, Conditional, Pending, Disabled, have an Ignore Count, or apply to a Thread Id. These work the same as for breakpoints.

The ***type*** of Printpoint decides where the message goes.

* gdb - Gdb prints the message. It goes to the Gdb output tab.
* call - Gdb calls a function in your program to print the message. eg: ```printf```, or ```fprintf``` with a ```stderr``` channel. It goes to the Seer Console.
* agent - The message is printed by the gdbserver (the remote agent).

### Catchpoints

A Catchpoint is a type of breakpoint that stops the execution if a certain event is encountered. Seer can catch these events.

* C++ ```throw```, ```rethrow```, and ```catch```.
* Shared library ```load``` and ```unload```.
* Ada ```exception```, ```handlers```, and ```assert```. See [Seer and Ada](https://github.com/epasveer/seer/wiki/Seer-and-Ada).
* ```signal```, ```fork```, ```vfork```, ```exec```, and ```syscall```.

Some events take optional arguments to narrow them down. eg: a signal name like ```SIGSEGV```, a syscall name like ```open```, or a library name. A Catchpoint can also be Temporary or Disabled.

### Tracepoints

A Tracepoint records data when it is reached and lets the program continue. Each hit saves a *snapshot* (gdb calls it a trace frame) that can be looked at later. Compare this to a breakpoint, which stops the program so it can be looked at now. This is handy for code that can't be stopped without changing its behavior, like timing sensitive or real-time code.

#### Requirements

Tracing needs a target that supports it. Gdb's native target doesn't. Normally, use a ```gdbserver``` and Seer's ```Connect``` mode. The gdbserver can be on the same machine.

```
$ gdbserver localhost:1234 myprogram
$ seergdb --connect localhost:1234 myprogram
```

#### Creating Tracepoints

<img width="653" height="699" alt="image" src="https://github.com/user-attachments/assets/908be949-ed00-4ad8-89f5-298c02551747" />

Add a Tracepoint from the Tracepoints tab or by right-clicking on a line in the source. The ***location*** is given the same way as a breakpoint (filename and line number, function, or label). A Tracepoint can also have:

* Condition - Only record if the condition is true.
* Pass Count - Stop tracing after this many hits.
* Pending - Allow the Tracepoint even if the location isn't known yet.
* Disabled - Create the Tracepoint and mark it as disabled.
* Fast - Use a fast Tracepoint. It's quicker but the program must be using gdb's in-process agent library.
* Actions - What to record, one action per line. Anything not collected shows as ```<unavailable>``` later.

Some example actions:

```
collect $args, $locals
collect v[0]@8
collect $regs
```

Once created, the Tracepoints tab can enable, disable, delete, and change the condition, pass count, and actions of a Tracepoint.

#### Tracing

<img width="897" height="258" alt="image" src="https://github.com/user-attachments/assets/bb921dd5-24b9-41cd-83eb-3a783bc43a82" />

* ```Start``` begins tracing (gdb's ```tstart```). Snapshots from an earlier trace are discarded.
* Continue the program. A breakpoint can be used to stop it. Or use Seer's Interupt menu to send a SIGINT to the program.
* ```Stop``` ends tracing (gdb's ```tstop```). Tracing also ends when a pass count is reached or the trace buffer is full.

Start and Stop while the program is paused.

#### Looking at Snapshots

<img width="897" height="258" alt="image" src="https://github.com/user-attachments/assets/76882463-7b22-43e8-a675-590ff0de56a5" />

The TracepointOutput tab shows the Tracepoint that is selected in the Tracepoints tab. The ```Show``` button goes there. Another Tracepoint can be picked from the list on the left. Its snapshots are listed next to it.

Click on a snapshot, or use the ```|<  <  >  >|``` buttons, to look at it (gdb's ```tfind```). These only move between the snapshots of this Tracepoint. The collected data is listed, and Seer's stack, variable, and register browsers show the snapshot too. The program itself doesn't move. Use ```Go``` to select any snapshot by its number.

Seer finds which snapshots belong to a Tracepoint by visiting them. With more than 100, it waits for the ```Load all``` button.

```Live``` returns to the running program. Seer does this automatically when the program is stepped or continued.

```Save...``` writes the snapshots to a file (gdb's ```tsave```). Use gdb's ```target tfile``` command to read it back later.

Gdb's documentation on Tracepoints: https://sourceware.org/gdb/current/onlinedocs/gdb.html/Tracepoints.html

## Breakpoint Modifiers

Once a breakpoint is created, you can further modify its behavior. This applies to most types of breakpoints (breakpoint, watchpoint, etc.).

Modifiers include:

1. Enable a previously disabled breakpoint.
2. Disable a previously enabled breakpoint.
3. Add a condition to a breakpoint. eg: "if x > 0"
4. Add an ignore count. eg: don't stop until the breakpoint has been hit N times.
5. Add a list of gdb commands to run if the breakpoint is hit.

![image](https://github.com/user-attachments/assets/2cd1a91c-f01b-4579-b73b-ba3dd12b8780)

### Enable ("1")

This enables a breakpoint. By default, breakpoints start as enabled. If the breakpoint is reached, the execution stops if the breakpoint is enabled.

### Disable ("2")

This disables a breakpoint. If the breakpoint is reached, it is ignored.

### Add a Condition ("3")

Simply, this is adding an "if statement" to the breakpoint. In this example, a condition of "i > 5" will stop execution for the breakpoint only when the value of "i" is greater than 5.

![image](https://github.com/user-attachments/assets/77b3042c-dbae-488f-82d4-df68c004a605)

### Add an Ignore Count ("4")

Another way to skip breakpoints. An ignore count of greater than 0 will skip the first N occurrences. After that, when the breakpoint is reached, execution stops.

![image](https://github.com/user-attachments/assets/8c2b9a8c-dadd-46cf-8450-3639f8d9f795)

### Add Commands ("5")

This adds a list of gdb commands to run when the breakpoint is triggered.

![image](https://github.com/user-attachments/assets/29feabe5-d878-47b5-a74b-633de90ff0b1)

Check the GDB tab for the "printf" messages after you run the program.

![image](https://github.com/user-attachments/assets/9628510a-dff1-4356-9fea-25897a0f8c73)

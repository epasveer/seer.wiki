## Introduction

Seer supports most types of breakpoints that gdb provides.  Here is the supported list.

* Breakpoints - Typical breakpoint that stops execution at a line of code.
* Watchpoints - Stop execution if a variable is accessed (read, write, or rw)
* Printpoints - Prints a "printf" style message at a line of code. The program then continues.
* Catchpoints - Stop execution on these conditions.
    * C++ throw/catch
    * Shared Library load
    * Ada exception/handle

Seer does not support, yet, this type of breakpoint.

* Tracepoint

### Breakpoints

The is the typical type of breakpoint. It stops the execution of your program when a ***location*** is reached. This is Seer's dialog to create a breakpoint.

![image](https://github.com/user-attachments/assets/6619d3ba-73d1-4148-be10-d7f45de6be7f)

The ***location*** of the breakpoint can be provided in one of 4 ways.

* A filename and line number.
* A function name. Execution stops just after function is entered.
* A label. eg: a C/C++ label like "LOOP:". This can be used with Function for finer scoping. eg: A label withing a certain function.
* An address. Execution stops after address is reached.


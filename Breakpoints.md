### Introduction

Seer supports most types of breakpoints that gdb provides.  Here is the supported list.

* Breakpoints - Typical breakpoint that stops execution at a line of code.
* Watchpoints - Stop execution if a variable is accessed (read, write, or rw)
* Printpoints - Prints a "printf" style message at a line of code. The program proceeds.
* Catchpoints - Stop execution on these conditions.
    * C++ throw/catch
    * Shared Library load
    * Ada exception/handle

Seer does not support, yet, this type of breakpoint.

* Tracepoint


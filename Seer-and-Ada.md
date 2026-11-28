### Introduction
Ada is an interesting language. So much so, the gdb debugger has extra commands just for it.


[Ada Exceptions](https://sourceware.org/gdb/current/onlinedocs/gdb.html/GDB_002fMI-Ada-Exceptions-Commands.html#GDB_002fMI-Ada-Exceptions-Commands)
<br>
[Ada Tasks](https://sourceware.org/gdb/current/onlinedocs/gdb.html/GDB_002fMI-Ada-Tasking-Commands.html#GDB_002fMI-Ada-Tasking-Commands)
<br>
[Ada Catchpoints](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Ada-Exception-GDB_002fMI-Catchpoint-Commands.html#Ada-Exception-GDB_002fMI-Catchpoint-Commands)

Seer has support for these extra commands in its gui.  Here's an image of Seer debugging a simple Ada program that uses Ada tasks.

![image](https://user-images.githubusercontent.com/44415985/229664392-7a4cef7d-1838-438c-86cc-ada83071ff8c.png)

### Ada Exceptions
The Ada Exception browser is located in the top-left part of Seer's gui, which is basically all the program's debug information.

![image](https://user-images.githubusercontent.com/44415985/229665079-a861c042-956e-45b1-8843-ae81d1481526.png)

There are two columns.  The exception name and the exception address.  If the list is long, you can narrow down the list by using a regex expression.

A gdb catchpoint can be easily created by selecting an exception and clicking on the 'add' button.  A catchpoint will cause gdb to stop the program when that exception is raised.

![image](https://user-images.githubusercontent.com/44415985/229665485-6f66adbb-dffe-43c4-aa46-916f40dbf462.png)

The catchpoint will then appear in the Catchpoints tab.

![image](https://user-images.githubusercontent.com/44415985/229665671-336445d0-7098-45c7-ba47-190cd98d672e.png)

### Ada Tasks
The Ada Task browser is located in the bottom-right part of Seer's gui, which is basically all the program's thread and inferior information.

![image](https://user-images.githubusercontent.com/44415985/230243935-2397bbf9-7332-41f3-99ad-bb5cda3f89c7.png)

There are 8 columns.

* Active flag (This field exists only for the current thread. It has the value ‘*’.)
* Id (The identifier that GDB uses to refer to the Ada task.)
* Task Id (The identifier that the target uses to refer to the Ada task.)
* Thread Id (The global thread identifier of the thread corresponding to the Ada task.)
* Parent Id (This field exists only when the task was created by another task. In this case, it provides the ID of the parent task.)
* Priority (The base priority of the task.)
* State (The current state of the task.)
* Name (The name of the task.)

For a detailed description of the possible states, see [Ada Task States](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Ada-Tasks.html#Ada-Tasks).

Double-clicking on an Ada task will make the thread for that task the current thread. Other parts of Seer will focus on that thread. This is shown in the Stack Info browser and Code manager.

![image](https://user-images.githubusercontent.com/44415985/230244481-ebca50d3-67f6-4daa-b9ea-096365f492bb.png)


### Ada Catchpoints
The Ada Catchpoint browser is located in the bottom-middle part of Seer's gui, which is basically all the breakpoints and logging information.

![image](https://user-images.githubusercontent.com/44415985/230664556-371d412a-5ec3-4007-b216-a482303741c0.png)

A catchpoint is a method for gdb to stop the program's execution when a certain event occurs. In the case of Ada, there are catchpoints for:

* Ada asserts
* Ada exceptions
* Ada handlers

Click on the 'Add a new catchpoint' button in the Catchpoints tab. It will bring up this dialog.

![image](https://user-images.githubusercontent.com/44415985/230664372-ee67beb7-bae4-4076-b5a0-e8e0d1fa061d.png)

You can select an Ada catchpoint and enter some other details (catchpoint name, disabled, etc). As well, you can later enable/disable them, or delete them with the other buttons.

### Feedback.
Create a [task](https://github.com/epasveer/seer/issues) on the Seer project page for errors, suggestions, etc.

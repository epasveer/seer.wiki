### Introduction
Ada is an interesting language. So much so, the gdb debugger has extra commands just for it.


[Ada Exceptions](https://sourceware.org/gdb/current/onlinedocs/gdb.html/GDB_002fMI-Ada-Exceptions-Commands.html#GDB_002fMI-Ada-Exceptions-Commands)
<br>
[Ada Tasks](https://sourceware.org/gdb/current/onlinedocs/gdb.html/GDB_002fMI-Ada-Tasking-Commands.html#GDB_002fMI-Ada-Tasking-Commands)
<br>
[Ada Catchpoints](https://sourceware.org/gdb/current/onlinedocs/gdb.html/Ada-Exception-GDB_002fMI-Catchpoint-Commands.html#Ada-Exception-GDB_002fMI-Catchpoint-Commands)

Seer has support for these extra command in it's gui.  Here's an image of Seer debugging a simple Ada program that uses Ada tasks.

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

There are 8 columns.

* Active flag
* Id
* Task Id
* Thread Id
* Parent Id
* Priority
* State
* Name




### Feedback.
Send me email or create a task for errors/suggestions/etc.

### Ada Exceptions
The Ada Exception browser is located in the top-left part of Seer's gui, which is basically all the program's debug information.


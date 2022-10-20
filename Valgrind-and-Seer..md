Valgrind is a great debugging tool for programmers to find (and fix) memory related errors in their code.

At one time, valgrind had a ```--db-attach``` option to launch a gdb session at the first error encountered when running the target program. This is now deprecated in favor of valgrind's version of a *gdbserver* called ```vdbg```.

Seer works well with this. This wiki describes how to do that.




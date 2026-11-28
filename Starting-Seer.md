
Seer is meant to easily start the program to debug from the command line. Gdb has multiple
methods for debugging a program, so Seer, naturally, does too.

    % seergdb --start  myprog arg1 arg2                 # Debug myprog with its arguments. Break in main().
    % seergdb --run    myprog arg1 arg2                 # Debug myprog with its arguments. Run it immediately without breaking.
    % seergdb --starti myprog arg1 arg2                 # Debug myprog with its arguments. Break at the first cpu instruction.
                                                        # Common for debugging Assembly programs.
    % seergdb --attach <pid>  myprog                    # Debug myprog by attaching to the currently running pid.
    % seergdb --attach <pid>                            # Debug by attaching to the currently running pid. "myprog" is determined
                                                        # by looking at /proc/<pid>/exe
    % seergdb --connect <host:port> myprog              # Debug myprog by connecting to the currently started gdbserver process.
    % seergdb --connect /dev/<serialdev> myprog         # Debug myprog by connecting to a gdbserver over a serial device.
    % seergdb --rr <trace-directory>                    # Debug a program by loading a previously recorded RR trace directory.
    % seergdb --core <corefile> myprog                  # Debug a corefile for myprog.

    % seergdb --project myproject.seer                  # Load a debug session from a project file.
                                                        # Define and save a project in the Debug dialog.

    % seergdb                                           # Bring up a Debug dialog to set the program and debug method.
    % seergdb myprog arg1 arg2                          # Bring up a Debug dialog to set the debug method.

    % seergdb --config                                  # Bring up Seer config dialog.
                                                        # Save settings with 'Settings->Save Configuration'.

A breakpoint file can be read for --run, --start, --attach, --connect, and --rr modes. This file contains previously saved
breakpoints (breakpoints, catchpoints, printpoints, etc.)

    % seergdb --run --bl myprog.brk  myprog arg1 arg2   # Debug myprog with its arguments.
                                                        # Run it immediately and break at points described in
                                                        # myprog.brk

A breakpoint function can be set for --start and --run modes. The function can be a function name or
an address (eg: _start or 0xadad23220)

    % seergdb --run --bf _start myprog arg1 arg2        # Debug myprog with its arguments.
                                                        # Run it immediately and break in the function '_start'.

A list of source file breakpoints can be set for --run, --start, --attach, --connect, and --rr modes.

    % seergdb --run --bs myprog.cpp:30,myprog.cpp:210 myprog arg1 arg2
                                                        # Debug myprog with its arguments.
                                                        # Run it immediately and break at lines 30 and 210 of myprog.cpp.

The Assembly Tab can be shown for --start and --run modes.

    % seergdb --start --sat yes myprog arg1 arg2        # Debug myprog with its arguments.
                                                        # Break in "main" and show the Assembly Tab.

The program's starting address can be randomized for --start and --run modes. Normally gdb runs the program
with no start address randomization.

    % seergdb --start --sar yes  myprog arg1 arg2       # Debug myprog with its arguments.
                                                        # The program's start address is randomized.

Non-stop mode can be turned on for --start and --run modes. Other threads continue to run when one thread stops at a breakpoint.

    % seergdb --start --nsm yes  myprog arg1 arg2       # Debug myprog with its arguments in non-stop mode.

The program's symbols can be taken from a separate file instead of the executable.

    % seergdb --sym myprog.dbg myprog arg1 arg2         # Debug myprog with its arguments.
                                                        # Take the symbols from myprog.dbg.

Gdb's working directory can be set.

    % seergdb --cwd /path/to/dir --start myprog         # Debug myprog with gdb running in /path/to/dir.

A different gdb, or different gdb arguments, can be used instead of what's set in Seer's configuration.

    % seergdb --gdb-program /usr/bin/rust-gdb --start myprog
    % seergdb --gdb-arguments "--interpreter=mi -nx" --start myprog

See "-h" for the full Seer help.

    % seergdb -h

**Some of the command line options can be permanently set in the Seer configuration.**

    % seergdb --config                                  # Bring up Seer config dialog.
                                                        # Save settings with 'Settings->Save Configuration'.

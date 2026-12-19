# GUI Overview

A tour of Seer's main window, dialogs, and views.

For the visualizers (Memory, Data Display, Array 2D/3D, Matrix, Struct, ParallelStacks, Image), see the
[Visualizers section](https://github.com/epasveer/seer#visualizers) of the main project page.

## Main View

The main view for Seer looks like this:

![](https://raw.githubusercontent.com/epasveer/seer/main/images/mainview.png)

### Source / Functions / Types / Variables / Libraries

* The list of source and header files that were used in the program.
    * The list can be searched. This will "shrink" the list of files shown.
    * Double clicking on a file will open it in the Code Manager.
* Search for Functions, Types, and Static Variables. Double clicking will open the source file.
* The list of shared libraries referenced by the program.

### Variable / Register Info

* Show variable and register values.
* **Logger** - log the value of a variable. Manually enter it or double click on the variable in the file
  that is opened in the Code Manager.
* **Tracker** - create a list of variables to show the value for whenever gdb reaches a stopping point
  (step, next, finish, etc.). When the stopping point is reached, all variables in the list will show
  their potentially new value.
* **Registers** - show the values of all cpu registers.

### Code Manager

* The large area in the middle part of the Seer gui.
* Source files are opened in this view.
* Text in a file can be searched for with `Ctrl+F`.
* Variables can be added to the **Logger** by double clicking the variable name.

    | Keys held while double clicking | Added to the Logger as |
    | --- | --- |
    | none        | `var`   |
    | Ctrl        | `*var`  |
    | Shift       | `&var`  |
    | Ctrl+Shift  | `*&var` |

* Variables can be added to the **Tracker** by selecting the variable name, then right-click and select
  "Add variable to Tracker".
* Variables can be added to the **Memory Visualizer** by selecting the variable name, then right-click and select
  "Add variable to Memory Visualizer".
* A breakpoint or printpoint can be created by right-clicking on a specific line.
* Execution can run to a specific line by right-clicking on that line.
* Tabs in this view can be detached by double clicking a tab.

### Breakpoints, Watchpoints, Catchpoints, Tracepoints, Printpoints, manual gdb commands, and logs

The area below the Code Manager. See also the [Breakpoints](https://github.com/epasveer/seer/wiki/Breakpoints) page.

* **Manual commands** - manually enter a gdb or gdbmi command. The commands are remembered for the next Seer use.
* **Breakpoint manager** - create and manage breakpoints.
* **Watchpoint manager** - create and manage watchpoints.
  A watchpoint monitors when a variable is accessed (read, write, read/write).
* **Catchpoint manager** - create and manage catchpoints.
  A catchpoint stops execution on a C++ throw/rethrow/catch call.
* **Tracepoint manager** - create and manage tracepoints.
  A tracepoint briefly stops execution at a point to gather variable/state information, then resumes.
  The variable/state information can be viewed later in the debugging session.
* **Printpoint manager** - create and manage printpoints.
  A printpoint is like a breakpoint, but it prints variables at that point. See gdb's `dprintf` command.
* **GDB output** - a log of any output from the gdb program itself.
* **Seer output** - a log of any output from the Seer program itself, as diagnostics.
* Tabs in this view can be detached by double clicking a tab.

### Stack frame information

* **Stack frame list** - a frame can be double clicked to change the scope (the current function).
* **Stack frame arguments** - for each frame, print the arguments passed to each function.
* **Stack locals** - for the current function, print the values of the local variables.

### Thread information

* **Thread ids** - a list of all threads. Double click on a thread id to change the scope (the current thread).
* **Thread frames** - for each thread, list its stack frames.

### Reverse debugging

Seer supports gdb's reverse debugging mode.

* Turn instruction recording on or off (**Record**).
* Set the playback direction to forward or reverse (**Direction**).

For recording a program once and replaying it, see also [Seer and RR](https://github.com/epasveer/seer/wiki/Seer-and-RR).

## Debug Dialog

`File->Debug...` brings up the Debug dialog. Choose the program to debug and the method to debug it
(run, start, attach, connect to gdbserver, RR, or core file). The settings can be saved as a project file.
See [Starting Seer](https://github.com/epasveer/seer/wiki/Starting-Seer) for the equivalent command line options.

![](https://raw.githubusercontent.com/epasveer/seer/main/images/opendialog.png)

## Seer Console

All text output from the program being debugged goes to the Seer console. Text input for the program
can be entered in the console too.

![](https://raw.githubusercontent.com/epasveer/seer/main/images/console.png)

## Assembly View

Normally Seer shows the source code as tabs in the Code Manager. The program's assembly can also be shown as a tab.

Select `View->Assembly View` and an extra tab will be shown alongside the source code tabs. It shows the
assembly currently being executed.

![](https://raw.githubusercontent.com/epasveer/seer/main/images/mainview_assemby.png)

* Like the source code tabs, breakpoints can be set in the assembly tab. The current instruction is highlighted.
* Double clicking on entries in the "Breakpoints" tab and the "Stack frames" tab will show the assembly for those addresses.
* "Nexti" and "Stepi" have hot-keys, as defined in your config settings. By default `Ctrl+F5` and `Ctrl+F6`.
* `Ctrl+F` in the assembly tab shows a search bar.

The Assembly tab can also be shown at startup with the `--sat yes` command line option.

## Settings

`Settings->Configuration...` (or `seergdb --config`) brings up Seer's settings. Save them with
`Settings->Save Configuration...`.

Seer | Editor | Source
--- | --- | ---
![](https://raw.githubusercontent.com/epasveer/seer/main/images/settingsdialog_seer.png) | ![](https://raw.githubusercontent.com/epasveer/seer/main/images/settingsdialog_editor.png) | ![](https://raw.githubusercontent.com/epasveer/seer/main/images/settingsdialog_source.png)

Assembly | Keys
--- | ---
![](https://raw.githubusercontent.com/epasveer/seer/main/images/settingsdialog_assembly.png) | ![](https://raw.githubusercontent.com/epasveer/seer/main/images/settingsdialog_keys.png)

See also [Light and Dark themes](https://github.com/epasveer/seer/wiki/Light-and-Dark-themes-for-Seer).

### Introduction
Rust is an up and coming language. Even Linus is adding it to the Linux kernel.

https://thenewstack.io/rust-in-the-linux-kernel/

Gdb's support for Rust has been improving rapidly.

https://rustc-dev-guide.rust-lang.org/debugging-support-in-rustc.html
<br>
https://sourceware.org/gdb/onlinedocs/gdb/Rust.html

Because gdb supports Rust, so does Seer. Here's a screenshot of Seer debugging a simple Rust program that uses threads.

![image](https://user-images.githubusercontent.com/44415985/235302064-a53c0996-5ebe-4915-8a9e-b2ad4391da98.png)


### Setting up Seer for Rust.

There's not much to do. Other than compiling your Rust program with debug turned on (-g), it is recommended to use the ```rust-gdb``` debugger instead of the regular ```gdb``` debugger. It handles some *Rust-isms* better than ```gdb```.

Set Seer to use ```rust-gdb``` in Seer's config dialog -- **Settings->Configuration**

Make sure to save the new configuration.

![image](https://user-images.githubusercontent.com/44415985/235302366-ba2cd551-5853-4dcd-91e7-c02d7443f207.png)

### Pretty Printers for Rust objects.

Seer supports Rust's pretty printers. They make Rust objects easier to read in Seer's variable views.

**Rust's own objects**, like ```String``` and ```Vec```, are handled by the pretty printers that come with Rust. Use ```rust-gdb```, as described above, and they are found automatically.

**Your own objects** can have a custom pretty printer, written in Python. Name the script with this line at the top of the crate's main .rs file (eg: ```main.rs```). It needs Rust 1.71 or newer.

```rust
#![debugger_visualizer(gdb_script_file = "hellorustvisualizer.py")]
```

The script can be given with a full path or with no path. With no path, it is looked for in the same directory as the .rs file.

The Rust compiler embeds the script in the executable. If you change the script, recompile your program.

See [Rust's embedded Pretty Print feature](https://doc.rust-lang.org/reference/attributes/debugger.html)

See [Gdb's Pretty Print feature](https://github.com/epasveer/seer/wiki/Gdb's-Pretty-Print-feature) for a reference to writing a pretty printer.

### Allow gdb to load the script.

By default, gdb declines to run a script that is embedded in an executable. The ```add-auto-load-safe-path``` gdb command is required to allow it. Give it the directory of the **executable**, which is not always the directory of the script. For example, Cargo puts the executable in ```target/debug```.

Add the command to the ```pregdbcommands``` in the Seer project file for the program being debugged.

```json
"pregdbcommands": [
    "add-auto-load-safe-path /path/to/myproject/target/debug"
],
```

A ```.``` can be used for the directory Seer is started from.

```json
"pregdbcommands": [
    "add-auto-load-safe-path ."
],
```

Then start Seer with the project file.

    % seergdb --project project.seer --gdb-program rust-gdb

Only do this for programs you trust. It allows gdb to run Python code that comes from the executable.

If your object isn't shown with its pretty printer, look for an ```auto-loading has been declined``` warning from gdb. It means the directory is missing or wrong.

A complete example, with a project file, is here:

https://github.com/epasveer/seer/tree/main/tests/hellorustvisualizer


### Feedback.
Create a [task](https://github.com/epasveer/seer/issues) on the Seer project page for errors, suggestions, etc.

Happy Rust debugging!


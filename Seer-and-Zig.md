### Introduction

Zig is a general-purpose programming language and toolchain for maintaining robust, optimal and reusable software.

Focus on debugging your application rather than debugging your programming language knowledge.

* No hidden control flow.
* No hidden memory allocations.
* No preprocessor, no macros.

A fresh approach to metaprogramming based on compile-time code execution and lazy evaluation.

* Call any function at compile-time.
* Manipulate types as values without runtime overhead.
* Comptime emulates the target architecture.

You can learn about it at this site: https://ziglang.org/

The gdb debugger supports debugging many languages. Seer can work happily debugging Zig programs because of this. This Wiki describes how to setup Seer to work with Zig.

Here's a screenshot of Seer debugging a simple Nim program.

<img alt="image" src="https://github.com/user-attachments/assets/8281fe1c-173b-4684-a4fe-28f04f4cc458" />

### Seer Setup

A couple things are needed to setup Seer to properly debug Zig programs.

Start Seer for the first time to bring up it's configuration dialog

```
    $ seergdb --config
```

First, tell Seer to use C/C++ syntax highlighting. The Zig syntax roughly looks like C/C++.

<img width="770" height="612" alt="image" src="https://github.com/user-attachments/assets/dc36ab2d-b6bc-4068-9896-6b3331b5d84a" />

Second, add Zig source files to the list of valid source file that Seer needs to know of.

<img width="770" height="612" alt="image" src="https://github.com/user-attachments/assets/fd420b98-5f98-4b88-9c12-9409281ebabd" />

Make sure to save the configuration changes:
```
    Settings -> Save Configuration...
```

Quit Seer and now you should be able debug something.

### Seer Debugging

Seer uses ```gdb``` under the hood to do the debugging. The only thing I noticed debugging Zig programs is there is no function called ```main```.  

Instead, the ```main``` entry function takes the form of ```myprogram.main```. Where ```myprogram``` is the name of your source file that has your ```main``` declared.

For example, take this simple program using slices. The source file is named "slices.zig".
```
const std = @import("std");
const print = std.debug.print;

const Slice = []bool;

pub fn main() !void {

    var array = [5]i32{ 1, 2, 3, 4, 5 };
    const end: usize = 4;
    const slice = array[1..end];

    print("len: {}\n", .{slice.len});
    print("first: {}\n", .{slice[0]});
    for (slice) |elem| {
        print("elem: {}\n", .{elem});
    }

    const ptr: *[3]i32 = array[1..4];

    print("len: {}\n", .{ptr.len});
    print("first: {}\n", .{ptr[0]});
    for (ptr) |elem| {
        print("elem: {}\n", .{elem});
    }
}
```
While it declares ```pub fn main()```, the actual main entry function that gdb sees is ```slices.main```.

So to start debugging this program, you can use Seer's ```--bf``` option to set the initial function to break at.

```
    $ seergdb -s --bf=slices.main slices
```
### Resources

https://ziglang.org/
<br>
https://zig-by-example.com/
<br>
https://github.com/zigcc/awesome-zig
<br>
https://pedropark99.github.io/zig-book/Chapters/02-debugging.html


### Feedback

I'm no Zig expert. If there are problems in Seer handling Zig programs, let me know. Also any feature improvements are always welcomed.

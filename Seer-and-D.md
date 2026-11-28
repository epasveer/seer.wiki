### Introduction

D (or DLang) seems to be an interesting language. Seer seems to work okay with it, at least I think so.

Here's a simple D program that benchmarks a linear and a parallel loop.
```
void main()
{
    import std.datetime.stopwatch : benchmark;
    import std.math, std.parallelism, std.stdio;

    auto logs = new double[100_000];
    auto bm = benchmark!({
        foreach (i, ref elem; logs)
            elem = log(1.0 + i);
    }, {
        foreach (i, ref elem; logs.parallel)
            elem = log(1.0 + i);
    })(100); // number of executions of each tested function
    writefln("Linear init: %s msecs", bm[0].total!"msecs");
    writefln("Parallel init: %s msecs", bm[1].total!"msecs");
}
```
In Seer, it looks like this:
<img width="1420" height="1002" alt="image" src="https://github.com/user-attachments/assets/c2ecf5bd-d049-40cd-ac20-6eaa75e2345e" />


You can learn about it at this site:  https://dlang.org/

The gdb debugger supports debugging many languages. Seer can work happily debugging D programs because of this.  This Wiki describes how to set up Seer to work with D.

### Seer Setup

A couple things are needed to set up Seer to properly debug D programs.

Start Seer for the first time to bring up its configuration dialog

```
    $ seergdb --config
```

First, tell Seer to use C/C++ syntax highlighting. The D syntax roughly looks like C/C++.

<img width="871" height="727" alt="image" src="https://github.com/user-attachments/assets/3b1bf1aa-0166-4dd0-aa1d-353cb4506433" />

Second, add D source files to the list of valid source files that Seer needs to know of.

<img width="871" height="727" alt="image" src="https://github.com/user-attachments/assets/3f6c4af7-2d7c-4038-87f1-ee1f73f42d89" />

Make sure to save the configuration changes:
```
    Settings -> Save Configuration...
```

Quit Seer and now you should be able to debug something.

### Seer Debugging

Seer uses ```gdb``` under the hood to do the debugging. And ```gdb``` seems to handle D programs okay.

With the simple program above, assuming it is called ```hellodlang```, debug it with this command:
```
seergdb -s ./hellodlang
```

### Resources

https://dlang.org/  
https://forum.dlang.org/  
https://forum.dlang.org/group/debugger  
https://github.com/ANtlord/gdb-ddemangle  

### Feedback

I'm no D expert. If there are problems in Seer handling D programs, let me know. Also any feature improvements are always welcomed.

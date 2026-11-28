### Introduction

Nim is a statically typed compiled systems programming language. It combines successful concepts from mature languages like Python, Ada and Modula.

You can learn about it at this site:  https://nim-lang.org/

The gdb debugger supports debugging many languages. Seer can work happily debugging Nim programs because of this.  This Wiki describes how to set up Seer to work with Nim.

Here's a screenshot of Seer debugging a simple Nim program.

![image](https://github.com/epasveer/seer/assets/44415985/92964126-efee-4ad1-8af7-0c9acf603032)

### Seer Setup

A couple things are needed to set up Seer to properly debug Nim programs.

Start Seer for the first time to bring up its configuration dialog

```
    $ seergdb --config
```

First, tell Seer to use the ```nim-gdb``` debugger.

![image](https://github.com/epasveer/seer/assets/44415985/4441f179-ae00-4882-ace3-50fb913946d0)

Second, add Nim source files to the list of valid source files that Seer needs to know of.

![image](https://github.com/epasveer/seer/assets/44415985/c639fe6b-4e7b-441b-89d8-1e5593143e9b)

Make sure to save the configuration changes:
```
    Settings -> Save Configuration...
```

Quit Seer and now you should be able to debug something.
```
    $ seergdb -s mynimprogram
```
### Resources

https://nim-lang.org/
<br>
https://nim-lang.org/blog/2017/10/02/documenting-profiling-and-debugging-nim-code.html
<br>
https://internet-of-tomohiro.netlify.app/nim/gdb.en.html
<br>
https://github.com/cooldome/Nim-gdb
<br>
https://github.com/nim-lang/Nim



### Feedback

I'm no Nim expert. If there are problems in Seer handling Nim programs, let me know. Also any feature improvements are always welcomed.

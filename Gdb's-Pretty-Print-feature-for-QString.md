## Introduction

There are a few resources for setting up gdb to work with Qt objects. This page is a supplement to the previous Pretty Print page, but only for Qt's QString object.

https://github.com/epasveer/seer/wiki/Gdb's-Pretty-Print-feature

I'll try to collect as many resources and put them here.  For now, this page will focus just on QString.

## Preparation

Below is a good Pretty Print script that works for Qt6 QString. Qt5's QString is laid out differently (it has no ```ptr``` member), so this script won't work for Qt5 as is.

```
import gdb

class QStringPrinter:

    def __init__(self, val):
        self.val = val

    def to_string(self):
        ret = ""

        # The QString object may not be initialized yet. In this case 'size' is a bogus value
        # and the following lines might throw a memory access error. Hence the try/except.
        try:
            size = self.val['d']['size']
            if size == 0:
                return ret

            dataAsCharPointer = self.val['d']['ptr'].cast(gdb.lookup_type("char").pointer())

            ret = dataAsCharPointer.string(encoding = 'UTF-16', length = size * 2)

        except Exception as e:
            # swallow the exception and return empty string
            # pass
            return str(e)
        return ret

    def display_hint (self):
        return 'string'

def QStringPrinter_func(val):
    if str(val.type) == 'QString':
        return QStringPrinter(val)

gdb.pretty_printers.append(QStringPrinter_func)
```

Save this file to "QString_pp.py" somewhere on your system.

## Test Program

Here's a simple test program to demonstrate simple QStrings. You can find it in the Seer release.
```
seer/tests/helloqstring
```
If you can get it to compile and link, you can debug the program with Seer.

## Debugging

Debug the test program with Seer.
```
$ seergdb -s helloqstring a b c
```
When Seer comes up, set a breakpoint on line 16 and hit "Continue". You should see this.

![image](https://github.com/user-attachments/assets/bf863f77-c900-4b2b-a365-4537a4959cdc)

Now enter "str" in the Logger to display the contents of the QString "str". You should see this.

![image](https://github.com/user-attachments/assets/b6f96da5-b46d-42f1-beb6-c163f6006bf5)

A lot of junk.

## Debugging with the QString Pretty Printer

In Seer's gdb input field, source the QString_pp.py file. Note, you may need to include a path depending on where you initially put it.

![image](https://github.com/user-attachments/assets/2853fe85-ac52-4f55-9d77-cf59e6f65d9d)

Now when you enter "str" in the Logger area, you will see this. Much more comfortable.

![image](https://github.com/user-attachments/assets/1f59646d-ecaf-42dd-9320-0ac8f33585fc)

## What to do with lots of Pretty Print scripts?

With Pretty Print scripts, it's easy to end up with lots of them. Think one script per object/class.

Seer has a feature which auto-loads all these Pretty Print scripts. I should mention these can also be loaded in your .gdbinit file. It's your choice.

Seer maintains settings in a file in your home directory. This is for config settings and themes, etc.
```
$ ls -1 ~/.config/seergdb/
scripts
seergdb.conf
```

```seergdb.conf``` holds all the settings for Seer. The ```scripts``` directory can be created by you and Pretty Print scripts can be moved there.

```
$ ls -1 ~/.config/seergdb/scripts/
QString_pp.py
```

Each time Seer is started, it will source all the scripts in that folder in alphabetical order.


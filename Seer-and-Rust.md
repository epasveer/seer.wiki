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

![image](https://user-images.githubusercontent.com/44415985/235302366-ba2cd551-5853-4dcd-91e7-c02d7443f207.png)

Make sure to save the new configuration.

Happy Rust debugging!

### Feedback.
Create a [task](https://github.com/epasveer/seer/issues) on the Seer project page for errors, suggestions, etc.

`the let mut guess = String::new();` line has created a mutable variable that is currently bound to a new, empty instance of a String.
Some languages call this a **static method**.

```
let mut guess = String::new();
```

In Rust, **variables are immutable by default**.

```
let foo = 5; // immutable
let mut bar = 5; // mutable
```

In Rust, packages of code are referred to as **crates**.

**println!** calls a **Rust macro**. If it called a function instead, it would be entered as **println** (without the !). 

### Writing and Running a Rust Program
The **main function is special**: it is always the first code that runs in every executable Rust program. 

```
fn main(){
    println!("Hello, world!")
}
```
```
C:\Users\dj_re\.cargo\bin\rustc main.rs
main.exe
```

### Title:	Install - Rust programming language
  * Url:	https://www.rust-lang.org/tools/install

To get started you need Cargo's bin directory (`%USERPROFILE%\.cargo\bin`) in
your PATH environment variable. Future applications will automatically have the
correct environment, but you may need to restart your current shell.

Rust also brings contemporary **developer tools** to the systems programming world:

* **Cargo**, the included **dependency manager and build tool**, makes adding, compiling, and managing dependencies painless and consistent across the Rust ecosystem.
* **Rustfmt** ensures a consistent **coding style** across developers.
* **The Rust Language Server** powers Integrated Development Environment (**IDE**) integration for code completion and inline error messages.

![](https://i.imgur.com/tDcxnNk.png)
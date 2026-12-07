# Rust — 100 Beginner Concepts

A practical introduction to Rust from scratch. Use stable Rust with edition 2024 (Rust 1.85 or newer). Unless otherwise stated, paste each complete Rust example into src/main.rs in the disposable learning project and run cargo run. Examples are independent. Shell commands use macOS/Linux conventions. Fixed-literal unwrap calls illustrate syntax; handle ordinary errors explicitly in real applications. The examples have not been compiled or executed during preparation.

## Contents

- 1–10: Installation and Cargo
- 11–20: Variables and data types
- 21–30: Operators and control flow
- 31–40: Functions and compound types
- 41–50: Ownership and memory
- 51–60: Borrowing, slices and lifetimes
- 61–70: Strings and collections
- 71–80: Structs, enums and matching
- 81–90: Errors, generics and traits
- 91–100: Practical development

## Installation and Cargo

### 1. Introduction to Rust

Rust is a compiled, statically typed language designed for performance and memory safety. Safe Rust prevents many memory errors without a tracing garbage collector.

```rust
fn main() { println!("Hello, Rust!"); }
```

### 2. Installation

Install rustup from https://rustup.rs/ using the instructions for your operating system. On macOS, install Xcode command-line tools if a linker is missing.

```bash
rustup update stable
rustc --version
cargo --version
```

### 3. Source files

Save this program as hello.rs. main is the entry point of an executable.

```rust
fn main() { println!("My first program"); }
```

### 4. Compilation

Run these commands in the folder containing hello.rs. The compiler produces a native executable. On Windows run hello.exe instead.

```bash
rustc hello.rs
./hello
```

### 5. Cargo project

Cargo manages dependencies and builds. Create a disposable learning project and edit src/main.rs.

```bash
cargo new rust_learning
cd rust_learning
cargo run
```

### 6. Project layout

Cargo.toml describes the package, src/main.rs contains the binary entry point, Cargo.lock records resolved dependencies, and target contains generated artifacts. Keep Cargo.lock for applications and ignore target.

```bash
ls
ls src
```

### 7. Cargo manifest

This minimal manifest uses Rust 2024, which requires Rust 1.85 or newer. The edition is not the compiler version.

```toml
[package]
name = "rust_learning"
version = "0.1.0"
edition = "2024"

[dependencies]
```

### 8. Build and check

cargo check checks compilation without generating the final executable. Release builds optimize by default.

```bash
cargo check
cargo build
cargo build --release
cargo run --release
```

### 9. Formatting and linting

rustfmt formats code; Clippy suggests improvements. Read the warnings rather than suppressing them indiscriminately.

```bash
rustup component add rustfmt clippy
cargo fmt
cargo clippy
```

### 10. Compiler diagnostics

Compiler errors identify a source location and often suggest a fix. E0382 describes use of a moved value.

```bash
rustc --explain E0382
```


## Variables and data types

### 11. Immutable bindings

let creates an immutable binding by default. Reassignment without mut is rejected.

```rust
fn main() {
    let count = 10; println!("{count}");
}
```

### 12. Mutable bindings

mut permits reassignment while retaining the original binding type.

```rust
fn main() {
    let mut count = 0; count += 1; println!("{count}");
}
```

### 13. Constants

const requires an explicit type and compile-time constant expression.

```rust
fn main() {
    const MAX_RETRIES: u32 = 3; println!("{MAX_RETRIES}");
}
```

### 14. Shadowing

A new let binding can reuse a name and change its type. Here the literal is known to parse successfully.

```rust
fn main() {
    let value = "42"; let value: i32 = value.parse().unwrap(); println!("{value}");
}
```

### 15. Signed integers

Signed integers represent negative and positive values. i32 is the usual default inferred integer type.

```rust
fn main() {
    let temperature: i32 = -5; println!("{temperature}");
}
```

### 16. Unsigned integers

Unsigned integers represent nonnegative values. usize is commonly used for indexing.

```rust
fn main() {
    let count: u64 = 100; let index: usize = 0; println!("{count} {index}");
}
```

### 17. Floating-point values

f32 and f64 approximate real numbers. f64 is the usual default float type.

```rust
fn main() {
    let x: f64 = 10.0 / 3.0; println!("{x:.2}");
}
```

### 18. Booleans

bool has exactly two values. Conditions must be boolean rather than using JavaScript-style truthiness.

```rust
fn main() {
    let ready = true; println!("{ready}");
}
```

### 19. Characters

char represents a Unicode scalar value, written in single quotes. It need not be an entire user-perceived character.

```rust
fn main() {
    let ch = 'λ'; println!("{ch}");
}
```

### 20. Checked numeric conversions

TryFrom checks whether a value fits the destination type. checked_add returns None on overflow; as casts may truncate.

```rust
fn main() {
    println!("{:?}", u8::try_from(300)); println!("{:?}", 255u8.checked_add(1));
}
```


## Operators and control flow

### 21. Arithmetic operators

Integer division truncates toward zero; % returns the remainder. This example prints 3 and 1.

```rust
fn main() {
    println!("{} {}", 7 / 2, 7 % 2);
}
```

### 22. Comparisons

Equality and ordering operators return bool values.

```rust
fn main() {
    let a = 10; println!("{} {}", a == 10, a > 20);
}
```

### 23. Logical operators

&& and || short-circuit; ! negates a boolean.

```rust
fn main() {
    let n = 5; println!("{}", n > 0 && n < 10);
}
```

### 24. Block expressions

A block returns the value of its final expression if it has no semicolon.

```rust
fn main() {
    let n = { let x = 2; x * 3 }; println!("{n}");
}
```

### 25. If and else

Choose a branch based on a boolean condition. Braces are required.

```rust
fn main() {
    let n = 7; if n % 2 == 0 { println!("even"); } else { println!("odd"); }
}
```

### 26. If expressions

Both branches must return compatible types when the result is assigned.

```rust
fn main() {
    let n = 7; let label = if n > 0 { "positive" } else { "other" }; println!("{label}");
}
```

### 27. Loop and break

loop repeats until control exits. break can return a value from a loop expression.

```rust
fn main() {
    let mut n = 0; let result = loop { n += 1; if n == 3 { break n * 2; } }; println!("{result}");
}
```

### 28. While loops

while repeats while its condition remains true.

```rust
fn main() {
    let mut n = 3; while n > 0 { println!("{n}"); n -= 1; }
}
```

### 29. For loops and ranges

A for loop iterates over values. 1..4 excludes 4; 1..=4 includes it.

```rust
fn main() {
    for n in 1..=3 { println!("{n}"); }
}
```

### 30. Continue

continue skips the remaining statements in the current iteration.

```rust
fn main() {
    for n in 1..=5 { if n % 2 == 0 { continue; } println!("{n}"); }
}
```


## Functions and compound types

### 31. Functions

fn defines reusable behavior. Call functions by name.

```rust
fn greet() { println!("Welcome"); }
fn main() { greet(); }
```

### 32. Parameters

Function parameters require explicit types. Here &str is a borrowed string slice.

```rust
fn greet(name: &str) { println!("Hello, {name}"); }
fn main() { greet("Developer"); }
```

### 33. Return values

An arrow declares the return type. The final expression without a semicolon supplies the return value.

```rust
fn add(a: i32, b: i32) -> i32 { a + b }
fn main() { println!("{}", add(2, 3)); }
```

### 34. Early return

return exits a function immediately and is useful for guard conditions.

```rust
fn classify(n: i32) -> &'static str { if n < 0 { return "negative"; } "non-negative" }
fn main() { println!("{}", classify(-1)); }
```

### 35. Unit type

Functions without an explicit return type return (), the unit value.

```rust
fn log() { println!("done"); }
fn main() { let result: () = log(); println!("{result:?}"); }
```

### 36. Tuples

Tuples group a fixed number of possibly different types. Access fields by numeric position.

```rust
fn main() {
    let record = ("api", 200); println!("{} {}", record.0, record.1);
}
```

### 37. Tuple destructuring

Patterns bind tuple elements to individual names.

```rust
fn main() {
    let (name, status) = ("worker", true); println!("{name}: {status}");
}
```

### 38. Arrays

Arrays hold a fixed number of same-type elements. Length is part of the type.

```rust
fn main() {
    let values: [i32; 3] = [10, 20, 30]; println!("{}", values[0]);
}
```

### 39. Array repetition

[value; count] repeats an initial value. len reports the number of elements.

```rust
fn main() {
    let zeros = [0; 4]; println!("{:?} {}", zeros, zeros.len());
}
```

### 40. Safe indexing

Direct indexing can panic out of bounds. get returns Option instead.

```rust
fn main() {
    let values = [10, 20]; println!("{:?}", values.get(5));
}
```


## Ownership and memory

### 41. Stack and heap

Fixed-size locals are often stored inline, while String owns a growable heap buffer. Actual placement can be optimized.

```rust
fn main() {
    let number = 5; let text = String::from("Rust"); println!("{number} {text}");
}
```

### 42. Ownership

An owned value is normally destroyed when its owner goes out of scope. String releases its allocation automatically.

```rust
fn main() {
    let name = String::from("worker"); println!("{name}");
}
```

### 43. Scope

An inner block creates a scope. Its local bindings cannot be accessed outside that block.

```rust
fn main() {
    { let text = String::from("temporary"); println!("{text}"); } println!("outside");
}
```

### 44. Moves

Assigning a non-Copy owned value usually transfers ownership. Using a after its move would fail compilation.

```rust
fn main() {
    let a = String::from("data"); let b = a; println!("{b}");
}
```

### 45. Copy types

Types implementing Copy are implicitly copied on assignment. Integers and bool are examples.

```rust
fn main() {
    let a = 10; let b = a; println!("{a} {b}");
}
```

### 46. Clone

Clone explicitly duplicates a value according to its implementation. Cloning String copies its buffer.

```rust
fn main() {
    let a = String::from("data"); let b = a.clone(); println!("{a} {b}");
}
```

### 47. Moving into functions

Passing a String by value transfers ownership into the called function. text cannot be used afterward.

```rust
fn consume(s: String) { println!("{s}"); }
fn main() { let text = String::from("hello"); consume(text); }
```

### 48. Returning ownership

A function returning an owned value transfers ownership to its caller.

```rust
fn create() -> String { String::from("new value") }
fn main() { let value = create(); println!("{value}"); }
```

### 49. Explicit drop

drop consumes an owned value, running its destructor when appropriate. This can release resources early.

```rust
fn main() {
    let data = String::from("temporary"); drop(data); println!("released");
}
```

### 50. RAII

Resource Acquisition Is Initialization ties cleanup to ownership. File handles close on normal drop; process abort does not guarantee destructors. This creates an empty file.

```rust
fn main() -> std::io::Result<()> { let file = std::fs::File::create("lesson.txt")?; drop(file); Ok(()) }
```


## Borrowing, slices and lifetimes

### 51. Shared references

&T borrows data without taking ownership. Multiple shared references may coexist.

```rust
fn length(s: &str) -> usize { s.len() }
fn main() { let s = String::from("Rust"); println!("{} {}", length(&s), s); }
```

### 52. Mutable references

&mut T gives exclusive mutable access during the borrow.

```rust
fn increase(n: &mut i32) { *n += 1; }
fn main() { let mut n = 5; increase(&mut n); println!("{n}"); }
```

### 53. Dereferencing

The star operator accesses the referenced value. Many method calls automatically dereference references.

```rust
fn main() {
    let n = 42; let r = &n; println!("{}", *r);
}
```

### 54. Borrowing rules

Ordinary references allow multiple shared borrows or an exclusive mutable borrow of the same data, not overlapping conflicting borrows.

```rust
fn main() {
    let mut n = 1; let r = &n; println!("{r}"); let m = &mut n; *m += 1; println!("{n}");
}
```

### 55. Non-lexical lifetimes

A borrow can end after its last use rather than at the end of the enclosing block.

```rust
fn main() {
    let mut s = String::from("hi"); let r = &s; println!("{r}"); s.push('!'); println!("{s}");
}
```

### 56. Dangling reference prevention

A reference cannot outlive the referent. Return an owned String instead of a reference to a local String.

```rust
fn make_text() -> String { let s = String::from("safe"); s }
fn main() { println!("{}", make_text()); }
```

### 57. Array slices

A slice borrows a contiguous part of a sequence. Its length is determined at runtime.

```rust
fn main() {
    let values = [10, 20, 30, 40]; let slice = &values[1..3]; println!("{slice:?}");
}
```

### 58. String slices

String slices borrow UTF-8 text. Byte slice indices must be valid character boundaries.

```rust
fn main() {
    let s = String::from("hello world"); let word = &s[..5]; println!("{word}");
}
```

### 59. Lifetime annotations

A lifetime parameter describes relationships between borrows rather than keeping values alive. The result is valid within the shared lifetime of the inputs.

```rust
fn longer<'a>(a: &'a str, b: &'a str) -> &'a str { if a.len() >= b.len() { a } else { b } }
fn main() { println!("{}", longer("short", "longer")); }
```

### 60. Lifetime elision

Simple signatures can omit lifetimes when the compiler's elision rules infer relationships. String literals are valid for the static lifetime.

```rust
fn first_word(s: &str) -> &str { s.split_whitespace().next().unwrap_or("") }
fn main() { let literal: &'static str = "hello world"; println!("{}", first_word(literal)); }
```


## Strings and collections

### 61. String and str

String owns growable UTF-8 text; &str borrows it. Prefer &str for read-only text parameters.

```rust
fn main() {
    let owned = String::from("hello"); let borrowed: &str = &owned; println!("{borrowed}");
}
```

### 62. Appending text

push adds a char; push_str appends a string slice.

```rust
fn main() {
    let mut s = String::from("Hello"); s.push(' '); s.push_str("Rust"); println!("{s}");
}
```

### 63. Formatting

format! creates an owned String; println! writes formatted text to standard output.

```rust
fn main() {
    let name = "api"; let status = 200; let s = format!("{name}: {status}"); println!("{s}");
}
```

### 64. UTF-8 bytes and characters

len counts bytes; chars counts Unicode scalar values. Neither necessarily counts grapheme clusters.

```rust
fn main() {
    let s = "é"; println!("{} {}", s.len(), s.chars().count());
}
```

### 65. Splitting and trimming

trim removes surrounding whitespace and split_whitespace iterates over words separated by whitespace.

```rust
fn main() {
    let s = "  hello rust  "; for word in s.trim().split_whitespace() { println!("{word}"); }
}
```

### 66. Vectors

Vec<T> owns a growable sequence of same-type elements. push appends an element.

```rust
fn main() {
    let mut v = vec![1, 2]; v.push(3); println!("{v:?}");
}
```

### 67. Vector capacity and removal

Capacity measures allocated room in elements; len counts stored elements. pop returns Option.

```rust
fn main() {
    let mut v = Vec::with_capacity(4); v.push(10); println!("{:?}", v.pop()); println!("{}", v.len());
}
```

### 68. HashMap

HashMap stores key-value pairs. get returns an optional reference; iteration order is unspecified.

```rust
fn main() {
    let mut scores = std::collections::HashMap::new(); scores.insert("api", 10); println!("{:?}", scores.get("api"));
}
```

### 69. Entry API

entry inserts a default or updates an existing value without a separate lookup.

```rust
fn main() {
    let mut counts = std::collections::HashMap::new(); for word in ["a", "b", "a"] { *counts.entry(word).or_insert(0) += 1; } println!("{}", counts["a"]);
}
```

### 70. HashSet

HashSet stores unique values. Inserting a duplicate does not increase its length.

```rust
fn main() {
    let mut seen = std::collections::HashSet::new(); seen.insert("api"); seen.insert("api"); println!("{}", seen.len());
}
```


## Structs, enums and matching

### 71. Named structs

Structs group named fields into custom types. Construct an instance by supplying field values.

```rust
fn main() {
    struct Device { name: String, online: bool } let d = Device { name: "router".into(), online: true }; println!("{} {}", d.name, d.online);
}
```

### 72. Mutable structs

A mutable binding allows fields to be updated, subject to ownership rules.

```rust
fn main() {
    struct Counter { value: u32 } let mut c = Counter { value: 0 }; c.value += 1; println!("{}", c.value);
}
```

### 73. Tuple structs and newtypes

Tuple structs use positional fields. A one-field newtype distinguishes IDs sharing the same primitive type.

```rust
fn main() {
    struct UserId(u64); let id = UserId(42); println!("{}", id.0);
}
```

### 74. Methods

impl defines behavior on a type. &self borrows an instance; &mut self permits mutation.

```rust
fn main() {
    struct Counter { n: u32 } impl Counter { fn increment(&mut self) { self.n += 1; } fn value(&self) -> u32 { self.n } } let mut c = Counter { n: 0 }; c.increment(); println!("{}", c.value());
}
```

### 75. Associated functions

Functions inside impl without self are called on the type. new is a convention, not a special keyword.

```rust
fn main() {
    struct Counter { n: u32 } impl Counter { fn new() -> Self { Self { n: 0 } } } println!("{}", Counter::new().n);
}
```

### 76. Derive attributes

derive generates supported trait implementations when fields permit them. Debug enables diagnostic formatting; PartialEq enables equality.

```rust
fn main() {
    #[derive(Debug, PartialEq)] struct Point { x: i32 } let p = Point { x: 1 }; println!("{p:?} {}", p == Point { x: 1 });
}
```

### 77. Enums

An enum represents one of several variants. Each variant can carry different data.

```rust
fn main() {
    enum Status { Ready, Failed(String) } for s in [Status::Ready, Status::Failed("timeout".into())] { match s { Status::Ready => println!("ready"), Status::Failed(msg) => println!("{msg}"), } }
}
```

### 78. Match expressions

match examines patterns and must cover every possible value. The wildcard matches remaining cases.

```rust
fn main() {
    let code = 404; let label = match code { 200 => "ok", 404 => "missing", _ => "other" }; println!("{label}");
}
```

### 79. If let

if let executes a block when a particular pattern matches.

```rust
fn main() {
    let value = Some(7); if let Some(n) = value { println!("{n}"); }
}
```

### 80. While let and match guards

while let repeats while a pattern matches. A guard adds a boolean condition to a match arm.

```rust
fn main() {
    let mut v = vec![1, 2]; while let Some(n) = v.pop() { match n { x if x > 1 => println!("large"), _ => println!("{n}"), } }
}
```


## Errors, generics and traits

### 81. Option

Option<T> represents Some(value) or None. Handle absence explicitly rather than assuming a value exists.

```rust
fn main() {
    let name: Option<&str> = None; println!("{}", name.unwrap_or("unknown"));
}
```

### 82. Result

Result<T,E> represents Ok success or Err failure. Match both variants for expected errors.

```rust
fn main() {
    match "abc".parse::<u32>() { Ok(n) => println!("{n}"), Err(e) => println!("invalid number: {e}"), }
}
```

### 83. Question-mark operator

The question mark propagates errors from compatible Result-returning functions, converting them when supported. It also works with Option.

```rust
fn parse_port(s: &str) -> Result<u16, std::num::ParseIntError> { let port = s.parse()?; Ok(port) }
fn main() { println!("{:?}", parse_port("8080")); }
```

### 84. Unwrap and expect

These methods panic on None or Err. Use them only for deliberately fatal or impossible failures, not ordinary invalid input.

```rust
fn main() {
    let n = "42".parse::<u32>().expect("fixed literal must be numeric"); println!("{n}");
}
```

### 85. Panic and assertions

panic signals failure in the current context. Assertions verify invariants rather than rejecting ordinary invalid input.

```rust
fn main() {
    let n = 2 + 2; assert_eq!(n, 4); println!("invariant holds");
}
```

### 86. Custom errors

An enum can represent meaningful error categories. Implement Display and Error to integrate with general error APIs.

```rust
#[derive(Debug)]
enum InputError { Empty }
impl std::fmt::Display for InputError { fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result { write!(f, "input is empty") } }
impl std::error::Error for InputError {}
fn validate(s: &str) -> Result<(), InputError> { if s.is_empty() { Err(InputError::Empty) } else { Ok(()) } }
fn main() { println!("{:?}", validate("")); }
```

### 87. Generic functions

A generic parameter lets a function work with several types, subject to trait bounds.

```rust
fn identity<T>(value: T) -> T { value }
fn main() { println!("{} {}", identity(5), identity("Rust")); }
```

### 88. Generic structs

A generic struct stores a type chosen when instantiated.

```rust
fn main() {
    struct Wrapper<T> { value: T } let a = Wrapper { value: 42 }; let b = Wrapper { value: "hello" }; println!("{} {}", a.value, b.value);
}
```

### 89. Traits

A trait defines shared behavior. Implement it for a concrete type to supply the behavior.

```rust
fn main() {
    trait Describe { fn describe(&self) -> &'static str; } struct Worker; impl Describe for Worker { fn describe(&self) -> &'static str { "background worker" } } println!("{}", Worker.describe());
}
```

### 90. Trait bounds

A bound specifies operations a generic type must support. Display enables ordinary text formatting.

```rust
fn show<T: std::fmt::Display>(value: T) { println!("{value}"); }
fn main() { show(42); show("ready"); }
```


## Practical development

### 91. Closures

Closures are anonymous functions that may capture variables from their environment.

```rust
fn main() {
    let factor = 3; let multiply = |n: i32| n * factor; println!("{}", multiply(4));
}
```

### 92. Iterators

iter borrows elements, iter_mut borrows mutably, and into_iter consumes an owned Vec. Adapters are lazy until consumed.

```rust
fn main() {
    let v = vec![1, 2, 3]; for n in v.iter() { println!("{n}"); } println!("{}", v.len());
}
```

### 93. Map filter and collect

map transforms items; filter retains matching items; collect gathers the output into a collection.

```rust
fn main() {
    let doubled: Vec<_> = (1..=5).filter(|n| n % 2 == 0).map(|n| n * 2).collect(); println!("{doubled:?}");
}
```

### 94. Modules and visibility

mod groups related code. Items are private by default; pub exposes an item subject to enclosing visibility.

```rust
mod math { pub fn double(n: i32) -> i32 { n * 2 } }
fn main() { println!("{}", math::double(5)); }
```

### 95. Crates and dependencies

A package is described by Cargo.toml and contains crate targets. A crate is a compilation unit. cargo add adds a dependency to the manifest. Network access is needed.

```bash
cargo add serde --features derive
cargo check
```

### 96. Command-line arguments

std::env::args reads Unicode arguments; args_os supports non-Unicode arguments. Run cargo run -- Rust to supply an argument.

```rust
fn main() {
    let name = std::env::args().nth(1).unwrap_or_else(|| "world".into()); println!("Hello, {name}");
}
```

### 97. Standard input

read_line appends input to a String and returns Result. trim removes surrounding whitespace.

```rust
fn main() -> std::io::Result<()> { let mut input = String::new(); std::io::stdin().read_line(&mut input)?; println!("You entered: {}", input.trim()); Ok(()) }
```

### 98. File I/O

The standard library provides helpers for small files. This creates or overwrites notes.txt and reads it back.

```rust
fn main() -> std::io::Result<()> { std::fs::write("notes.txt", "learning Rust")?; let text = std::fs::read_to_string("notes.txt")?; println!("{text}"); Ok(()) }
```

### 99. Unit tests

Save this example as src/lib.rs and run cargo test. The test verifies reusable logic using assert_eq!.

```rust
pub fn add(a: i32, b: i32) -> i32 { a + b }
#[cfg(test)]
mod tests { use super::*; #[test] fn adds_numbers() { assert_eq!(add(2, 3), 5); } }
```

### 100. Threads and channels

spawn creates an operating-system thread; join waits for completion. Channels transfer messages between threads. move transfers captured ownership when required.

```rust
fn main() {
    let (tx, rx) = std::sync::mpsc::channel(); let worker = std::thread::spawn(move || tx.send(42).unwrap()); println!("{}", rx.recv().unwrap()); worker.join().unwrap();
}
```

## Hands-on practice

1. Create a temperature converter using functions and floating-point arithmetic.
2. Read a number from stdin and handle invalid input using Result.
3. Move a String into a function, then rewrite the function to accept &str. Observe the compiler's behavior.
4. Count repeated words using HashMap and entry.
5. Model job states with an enum and match.
6. Write a command-line word counter using the example below.

### Mini-project: word-count CLI

```rust
use std::{env, fs, process};

fn run() -> Result<(), Box<dyn std::error::Error>> {
    let path = env::args().nth(1).ok_or("usage: rust_learning <file>")?;
    let text = fs::read_to_string(path)?;
    println!("Words: {}", text.split_whitespace().count());
    Ok(())
}

fn main() {
    if let Err(e) = run() {
        eprintln!("Error: {e}");
        process::exit(1);
    }
}
```

Create notes.txt containing hello rust. Run cargo run -- notes.txt. Expected output: Words: 2. Try a missing file to see error handling. Extract the word-count logic into src/lib.rs and write unit tests.

## Next steps

Study ten concepts per session; spend extra time on ownership and borrowing (41–60). After the basics, explore Box, Rc, Arc, Mutex, async/await with Tokio, Serde, HTTP APIs with Axum, integration tests and Cargo workspaces.

## Official references

- [Rust installation](https://rustup.rs/)
- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Cargo Book](https://doc.rust-lang.org/cargo/)
- [Standard library](https://doc.rust-lang.org/std/)
- [Rustlings](https://github.com/rust-lang/rustlings)

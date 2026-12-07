# Rust — 100 Intermediate Concepts (101–200)

Continue from the [beginner guide](rust-beginner-100-concepts.md). Each concept includes an explanation and a practical code, command, configuration or design example. Examples are independent unless explicitly linked; replace src/main.rs in a disposable learning project for runnable binary examples. Library, test, benchmark, configuration and SQL snippets require the indicated context. Examples have been reviewed for educational intent but not compiled or executed during preparation. Third-party APIs and tooling may change; consult their documentation. Do not use toy examples as production-ready systems.

## Setup

Use the beginner guide's Cargo project with Rust edition 2024. For third-party examples, add only the dependencies indicated: `cargo add serde --features derive`, `cargo add serde_json`, `cargo add clap --features derive`, `cargo add regex`, `cargo add anyhow`, `cargo add tokio --features macros,rt-multi-thread,time,sync,net`, `cargo add axum@0.8`, or `cargo add --dev proptest`. Workspace and feature examples belong in a separate disposable project.

## Contents

- 101–110: Ownership beyond the basics
- 111–120: Lifetimes and smart pointers
- 121–130: Traits and expressive types
- 131–140: Collections and iterators
- 141–150: Closures, matching and error composition
- 151–160: Modules, Cargo and maintainable projects
- 161–170: Testing and diagnostics
- 171–180: Serialization, I/O and command-line tools
- 181–190: Thread safety and shared state
- 191–200: Async Rust and practical web foundations

## Ownership beyond the basics

### 101. Partial moves

Moving one field out of a struct leaves other independently accessible fields usable, unless the type implements Drop.

```rust
fn main() {
    let pair = (String::from("a"), String::from("b")); let a = pair.0; println!("{a} {}", pair.1);
}
```

### 102. Destructuring by reference

Use ref or match a reference to inspect non-Copy fields without consuming the container.

```rust
fn main() {
    let pair = (String::from("a"), 7); let (ref name, n) = pair; println!("{name} {n} {:?}", pair);
}
```

### 103. Reborrowing

Passing &mut *r creates a shorter mutable borrow so the original reference can be reused afterward.

```rust
fn main() {
    fn increment(n: &mut i32) { *n += 1; } let mut n = 0; let r = &mut n; increment(&mut *r); increment(r); assert_eq!(n, 2);
}
```

### 104. Disjoint field borrows

Rust can borrow distinct struct fields mutably at the same time.

```rust
fn main() {
    let mut p = (1, 2); let a = &mut p.0; let b = &mut p.1; *a += 1; *b += 1; assert_eq!(p, (2, 3));
}
```

### 105. Splitting mutable slices

split_at_mut proves two ranges do not overlap and returns two mutable slices.

```rust
fn main() {
    let mut v = [1, 2, 3, 4]; let (a, b) = v.split_at_mut(2); a[0] = 9; b[0] = 8; assert_eq!(v, [9, 2, 8, 4]);
}
```

### 106. Replacing owned fields

mem::replace moves a value out while immediately leaving a replacement behind.

```rust
fn main() {
    let mut s = String::from("old"); let old = std::mem::replace(&mut s, String::from("new")); assert_eq!(old, "old");
}
```

### 107. Taking default values

mem::take replaces a field with Default::default and returns the former value.

```rust
fn main() {
    let mut queue = vec![1, 2]; let batch = std::mem::take(&mut queue); assert!(queue.is_empty()); assert_eq!(batch.len(), 2);
}
```

### 108. Swapping values

mem::swap exchanges two mutable locations without cloning either value.

```rust
fn main() {
    let mut a = String::from("left"); let mut b = String::from("right"); std::mem::swap(&mut a, &mut b); assert_eq!(a, "right");
}
```

### 109. Option take for ownership transfer

Option::take moves the value out and leaves None, useful for consuming an optional resource once.

```rust
fn main() {
    let mut token = Some(String::from("secret")); let owned = token.take(); assert!(token.is_none()); assert!(owned.is_some());
}
```

### 110. Borrowed versus owned API inputs

Use a borrowed input when the caller should retain ownership, and create an owned result only when needed.

```rust
fn main() {
    fn normalized(s: &str) -> String { s.trim().to_lowercase() } let original = String::from(" API "); assert_eq!(normalized(&original), "api");
}
```


## Lifetimes and smart pointers

### 111. Structs holding borrowed data

A struct lifetime ties its reference fields to the data from which they borrow.

```rust
fn main() {
    struct View<'a> { name: &'a str } let s = String::from("api"); let v = View { name: &s }; println!("{}", v.name);
}
```

### 112. Multiple independent lifetimes

Separate lifetime parameters avoid unnecessarily tying unrelated inputs together.

```rust
fn main() {
    fn first<'a, 'b>(a: &'a str, _: &'b str) -> &'a str { a } let name = String::from("api"); { let tmp = String::from("tmp"); assert_eq!(first(&name, &tmp), "api"); }
}
```

### 113. Lifetime bounds

T: 'a means the type contains no references shorter than 'a; it does not require the value itself to live that long.

```rust
fn main() {
    fn require_static<T: 'static>(_: T) {} require_static(String::from("owned"));
}
```

### 114. Methods returning borrowed fields

A method returning a reference can rely on lifetime elision to associate its result with self.

```rust
fn main() {
    struct Item(String); impl Item { fn name(&self) -> &str { &self.0 } } let x = Item("api".into()); println!("{}", x.name());
}
```

### 115. Box for recursive types

Box provides fixed-size owning indirection, allowing recursive data structures.

```rust
fn main() {
    enum List { Cons(i32, Box<List>), Nil } let x = List::Cons(1, Box::new(List::Nil)); if let List::Cons(n, tail) = x { assert_eq!(n, 1); assert!(matches!(*tail, List::Nil)); }
}
```

### 116. Rc shared ownership

Rc counts owners on one thread; cloning an Rc increments its count rather than copying its inner allocation.

```rust
fn main() {
    use std::rc::Rc; let a = Rc::new(String::from("shared")); let b = Rc::clone(&a); assert_eq!(Rc::strong_count(&b), 2);
}
```

### 117. Weak references

Weak does not keep the inner value alive. upgrade returns None when no strong owner remains.

```rust
fn main() {
    use std::rc::Rc; let a = Rc::new(1); let w = Rc::downgrade(&a); drop(a); assert!(w.upgrade().is_none());
}
```

### 118. Cell for Copy values

Cell allows mutation through shared references by moving values in and out, without returning borrowed access to its contents.

```rust
fn main() {
    use std::cell::Cell; let n = Cell::new(0); n.set(n.get() + 1); assert_eq!(n.get(), 1);
}
```

### 119. RefCell runtime borrowing

RefCell enforces borrowing rules at runtime. Use try_borrow_mut when contention should be handled without panic.

```rust
fn main() {
    use std::cell::RefCell; let x = RefCell::new(vec![1]); x.borrow_mut().push(2); assert_eq!(x.borrow().len(), 2);
}
```

### 120. Cow borrowed or owned

Cow avoids allocation until ownership or mutation is required.

```rust
fn main() {
    use std::borrow::Cow; let mut s: Cow<'_, str> = Cow::Borrowed("api"); s.to_mut().push_str("-v2"); assert_eq!(s, "api-v2");
}
```


## Traits and expressive types

### 121. Default implementations

A trait method can provide shared behavior that implementors may override.

```rust
fn main() {
    trait Health { fn healthy(&self) -> bool { true } } struct Worker; impl Health for Worker {} assert!(Worker.healthy());
}
```

### 122. Associated types

An associated type belongs to a trait implementation and avoids specifying an extra generic at every call site.

```rust
fn main() {
    trait Source { type Item; fn get(&self) -> Self::Item; } struct Count; impl Source for Count { type Item = u32; fn get(&self) -> u32 { 5 } } assert_eq!(Count.get(), 5);
}
```

### 123. Where clauses

Use where to keep signatures readable when several generic bounds are required.

```rust
fn main() {
    fn show<T>(x: T) where T: std::fmt::Display + Clone { println!("{}", x.clone()); } show("ready");
}
```

### 124. Impl Trait arguments

impl Trait in argument position expresses a generic bound without naming the type parameter.

```rust
fn main() {
    fn report(x: impl std::fmt::Display) { println!("{x}"); } report(42);
}
```

### 125. Impl Trait return values

Return-position impl Trait hides one concrete return type while exposing its trait capabilities.

```rust
fn main() {
    fn numbers() -> impl Iterator<Item=i32> { 1..=3 } assert_eq!(numbers().sum::<i32>(), 6);
}
```

### 126. Trait objects

dyn Trait enables runtime dispatch through a pointer, provided the trait is dyn-compatible.

```rust
fn main() {
    trait Run { fn run(&self) -> u32; } struct Task; impl Run for Task { fn run(&self) -> u32 { 7 } } let t: Box<dyn Run> = Box::new(Task); assert_eq!(t.run(), 7);
}
```

### 127. Supertraits

A supertrait requires implementors to implement another trait as well.

```rust
fn main() {
    trait Named: std::fmt::Debug { fn name(&self) -> &str; } #[derive(Debug)] struct Api; impl Named for Api { fn name(&self) -> &str { "api" } } println!("{:?} {}", Api, Api.name());
}
```

### 128. Blanket implementations

A blanket impl supplies a trait implementation to every type satisfying a bound; respect coherence rules.

```rust
fn main() {
    trait Label { fn label(&self) -> String; } impl<T: std::fmt::Display> Label for T { fn label(&self) -> String { self.to_string() } } assert_eq!(42.label(), "42");
}
```

### 129. From and Into

Implement From for an infallible conversion; Into is then provided by a blanket implementation.

```rust
fn main() {
    struct Port(u16); impl From<u16> for Port { fn from(n: u16) -> Self { Self(n) } } let p: Port = 8080u16.into(); assert_eq!(p.0, 8080);
}
```

### 130. Custom Display formatting

Display controls user-facing formatting, unlike Debug which is aimed at developers.

```rust
fn main() {
    struct Status(u16); impl std::fmt::Display for Status { fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result { write!(f, "HTTP {}", self.0) } } assert_eq!(Status(200).to_string(), "HTTP 200");
}
```


## Collections and iterators

### 131. BTreeMap sorted keys

BTreeMap maintains keys in sorted order and supports range queries.

```rust
fn main() {
    let m = std::collections::BTreeMap::from([(3, "c"), (1, "a"), (2, "b")]); assert_eq!(m.keys().copied().collect::<Vec<_>>(), vec![1, 2, 3]);
}
```

### 132. VecDeque queues

VecDeque supports efficient insertion and removal at both ends.

```rust
fn main() {
    let mut q = std::collections::VecDeque::from([1, 2]); q.push_front(0); assert_eq!(q.pop_back(), Some(2));
}
```

### 133. BinaryHeap priority queues

BinaryHeap is a max-heap by default; use Reverse for minimum-first behavior.

```rust
fn main() {
    let mut h = std::collections::BinaryHeap::from([2, 7, 1]); assert_eq!(h.pop(), Some(7));
}
```

### 134. Sorting with keys

sort_by_key orders values by a derived comparable key; it is stable.

```rust
fn main() {
    let mut names = vec!["long", "a", "mid"]; names.sort_by_key(|s| s.len()); assert_eq!(names, vec!["a", "mid", "long"]);
}
```

### 135. Retaining elements

retain removes elements that fail a predicate without creating a new collection.

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4]; v.retain(|n| n % 2 == 0); assert_eq!(v, [2, 4]);
}
```

### 136. Drain and splice

drain removes a range and yields its elements; splice can replace a range with new elements.

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4]; let removed: Vec<_> = v.drain(1..3).collect(); assert_eq!(removed, [2, 3]); assert_eq!(v, [1, 4]);
}
```

### 137. Iterator enumerate and zip

enumerate attaches indices and zip combines two sequences until the shorter one ends.

```rust
fn main() {
    let pairs: Vec<_> = ["a", "b"].into_iter().zip([10, 20]).enumerate().collect(); assert_eq!(pairs[1], (1, ("b", 20)));
}
```

### 138. Fold and reduce

fold starts with an accumulator; reduce combines items and returns None for an empty iterator.

```rust
fn main() {
    let sum = (1..=4).fold(0, |acc, n| acc + n); assert_eq!(sum, 10);
}
```

### 139. Flat map and flatten

flat_map maps each input into an iterable and then flattens one level.

```rust
fn main() {
    let all: Vec<_> = [2, 3].into_iter().flat_map(|n| 0..n).collect(); assert_eq!(all, [0, 1, 0, 1, 2]);
}
```

### 140. Custom iterator implementation

Implement Iterator::next to yield successive items. Consumers gain the standard adapter methods.

```rust
fn main() {
    struct Countdown(u32); impl Iterator for Countdown { type Item = u32; fn next(&mut self) -> Option<u32> { if self.0 == 0 { None } else { let n = self.0; self.0 -= 1; Some(n) } } } assert_eq!(Countdown(3).collect::<Vec<_>>(), [3, 2, 1]);
}
```


## Closures, matching and error composition

### 141. Fn closure trait

Fn represents closures callable through a shared reference; they do not require mutating captured state.

```rust
fn main() {
    fn twice(f: impl Fn(i32) -> i32) -> i32 { f(f(1)) } assert_eq!(twice(|n| n + 1), 3);
}
```

### 142. FnMut closure trait

FnMut allows mutation of captured state and requires mutable access to the closure.

```rust
fn main() {
    let mut count = 0; let mut f = || { count += 1; count }; assert_eq!(f(), 1); assert_eq!(f(), 2);
}
```

### 143. FnOnce closure trait

FnOnce can consume captured state and is callable at least once.

```rust
fn main() {
    let s = String::from("owned"); let f = move || s; assert_eq!(f(), "owned");
}
```

### 144. Move closures

move captures values by value; it does not necessarily make a closure FnOnce-only.

```rust
fn main() {
    let s = String::from("api"); let f = move || s.len(); assert_eq!(f(), 3); assert_eq!(f(), 3);
}
```

### 145. Let else

let-else binds a successful pattern or executes a diverging else block.

```rust
fn main() {
    let input = Some(42); let Some(n) = input else { return; }; assert_eq!(n, 42);
}
```

### 146. Or patterns and binding patterns

Use an or-pattern to combine alternatives and @ to bind the matched value.

```rust
fn main() {
    let status = 201; match status { n @ (200 | 201) => println!("success {n}"), _ => println!("other") }
}
```

### 147. Range patterns

Range patterns match inclusive ranges of supported scalar types.

```rust
fn main() {
    let n = 404; let kind = match n { 200..=299 => "success", 400..=499 => "client error", _ => "other" }; assert_eq!(kind, "client error");
}
```

### 148. Option combinators

map transforms a present value; and_then chains a computation that can return None.

```rust
fn main() {
    let x = Some("42").and_then(|s| s.parse::<u32>().ok()).map(|n| n + 1); assert_eq!(x, Some(43));
}
```

### 149. Result combinators

map transforms success, map_err transforms errors, and and_then chains fallible operations.

```rust
fn main() {
    let x = "4".parse::<u32>().map(|n| n * 2).map_err(|e| e.to_string()); assert_eq!(x, Ok(8));
}
```

### 150. Collecting fallible iterators

Collect into Result<Vec<_>, _> to stop at the first error while parsing a sequence.

```rust
fn main() {
    let x: Result<Vec<u32>, _> = ["1", "x", "3"].into_iter().map(str::parse).collect(); assert!(x.is_err());
}
```


## Modules, Cargo and maintainable projects

### 151. Separate library and binary targets

Keep reusable logic in src/lib.rs and call its public API from src/main.rs, for a package named rust_learning.

```text
src/lib.rs: pub fn double(n: i32) -> i32 { n * 2 }
src/main.rs: fn main() { println!("{}", rust_learning::double(3)); }
```

### 152. File-based modules

Declare mod parser; in the crate root and put the module's code in src/parser.rs or src/parser/mod.rs, not both.

```text
src/main.rs: mod parser; fn main() { println!("{}", parser::parse()); }
src/parser.rs: pub fn parse() -> u32 { 42 }
```

### 153. Restricted visibility

pub(crate) limits visibility to the current crate, while pub(super) exposes an item to its parent module.

```rust
fn main() {
    mod inner { pub(crate) fn value() -> u32 { 5 } } assert_eq!(inner::value(), 5);
}
```

### 154. Public re-exports

pub use exposes an item through a convenient public path without duplicating its definition.

```rust
fn main() {
    mod internal { pub struct Config; } pub use internal::Config; let _ = Config;
}
```

### 155. Cargo workspaces

A workspace groups packages with a shared lockfile and output directory by default. Place the shown manifest at the workspace root.

```toml
[workspace]
members = ["app", "core_lib"]
resolver = "3"
```

### 156. Optional dependencies and features

Declare optional dependencies with features. Cargo features are additive, so avoid assuming feature combinations are mutually exclusive.

```toml
[dependencies]
serde = { version = "1", optional = true }
[features]
serialization = ["dep:serde"]
```

### 157. Conditional compilation

cfg gates items by compile-time conditions such as target OS or feature flags.

```rust
fn main() {
    #[cfg(target_os = "macos")] println!("macOS"); #[cfg(not(target_os = "macos"))] println!("other OS");
}
```

### 158. Dependency inspection

Inspect dependency trees and duplicate versions before optimizing dependency footprint.

```bash
cargo tree
cargo tree -d
cargo metadata --format-version 1
```

### 159. Locked dependency builds

Use --locked in CI to reject unexpected changes to the resolved dependency graph.

```bash
cargo build --locked
cargo test --locked
```

### 160. Build profiles

Profiles set optimization and debug information. Add this configuration to Cargo.toml for a release binary with debug symbols.

```toml
[profile.release]
debug = 1
opt-level = 3
```


## Testing and diagnostics

### 161. Integration test files

Integration tests use public APIs from an external crate perspective. With rust_learning::double exported, save this in tests/double.rs.

```rust
#[test] fn doubles() { assert_eq!(rust_learning::double(4), 8); }
```

### 162. Documentation tests

Rust examples inside documentation comments can be compiled and run as doctests. Save this in src/lib.rs.

```rust
/// Doubles a number.
///
/// ```
/// assert_eq!(rust_learning::double(4), 8);
/// ```
pub fn double(n: i32) -> i32 { n * 2 }
```

### 163. Expected panic tests

should_panic checks a deliberate panic, preferably with a message constraint. Save in src/lib.rs.

```rust
#[test] #[should_panic(expected = "invalid size")] fn rejects_zero() { panic!("invalid size"); }
```

### 164. Result-returning tests

A test can return Result, allowing the question-mark operator instead of repeated unwrap calls. Save in src/lib.rs.

```rust
#[test] fn parses() -> Result<(), std::num::ParseIntError> { assert_eq!("42".parse::<u32>()?, 42); Ok(()) }
```

### 165. Test filtering and output

Filter tests by name, display captured output, and limit test threads when debugging shared external resources.

```bash
cargo test parses
cargo test -- --nocapture
cargo test -- --test-threads=1
```

### 166. Table-driven tests

Iterate over input-output pairs to test several cases concisely.

```rust
fn main() {
    let cases = [(0, 0), (2, 4), (3, 6)]; for (n, expected) in cases { assert_eq!(n * 2, expected); }
}
```

### 167. Property testing

Test a general invariant across generated values. Add proptest as a dev dependency and place the example in src/lib.rs.

```rust
proptest::proptest! { #[test] fn reverse_twice(v in proptest::collection::vec(0i32..100, 0..32)) { let mut copy = v.clone(); copy.reverse(); copy.reverse(); proptest::prop_assert_eq!(v, copy); } }
```

### 168. Debug macro and locations

dbg! prints the expression, location and Debug value to stderr, then returns the value. It may move non-Copy inputs.

```rust
fn main() {
    let n = dbg!(2 + 3); assert_eq!(n, 5);
}
```

### 169. Backtrace diagnostics

Enable backtraces when investigating a panic. Do not expose sensitive traces in public responses.

```bash
RUST_BACKTRACE=1 cargo run
```

### 170. Documentation generation

Generate local API documentation, including private items when useful for an internal project.

```bash
cargo doc --no-deps --open
cargo doc --document-private-items
```


## Serialization, I/O and command-line tools

### 171. Buffered readers

BufReader reduces underlying read operations for incremental input processing.

```rust
fn main() {
    use std::io::{BufRead, BufReader}; let input = BufReader::new(&b"one
    two
    "[..]); let lines: Vec<_> = input.lines().collect::<Result<_, _>>().unwrap(); assert_eq!(lines, ["one", "two"]);
}
```

### 172. Buffered writers

BufWriter batches writes. Explicitly flush and handle errors when durability or delivery matters.

```rust
fn main() {
    use std::io::{BufWriter, Write}; let mut out = Vec::new(); { let mut w = BufWriter::new(&mut out); w.write_all(b"hello").unwrap(); w.flush().unwrap(); } assert_eq!(out, b"hello");
}
```

### 173. Paths and path buffers

Path borrows an OS-native path; PathBuf owns a path and supports platform-aware joining.

```rust
fn main() {
    let p = std::path::PathBuf::from("data").join("report.txt"); assert_eq!(p.file_name().unwrap(), "report.txt");
}
```

### 174. Environment configuration

Use environment variables for runtime configuration. Parse and validate values rather than assuming they exist.

```rust
fn main() {
    let port = std::env::var("APP_PORT").ok().and_then(|v| v.parse::<u16>().ok()).unwrap_or(8080); println!("{port}");
}
```

### 175. Serde JSON serialization

Add serde with derive and serde_json to the manifest. Derive serialization traits on data models.

```rust
fn main() {
    #[derive(serde::Serialize)] struct Device { name: String } let d = Device { name: "router".into() }; println!("{}", serde_json::to_string(&d).unwrap());
}
```

### 176. Serde JSON deserialization

Deserialize into a typed struct to validate the expected field types. Add serde with derive and serde_json.

```rust
fn main() {
    #[derive(serde::Deserialize)] struct Device { name: String } let d: Device = serde_json::from_str(r#"{"name":"router"}"#).unwrap(); assert_eq!(d.name, "router");
}
```

### 177. Serde field attributes

Use rename and default for deliberate wire-format compatibility. Add serde with derive and serde_json.

```rust
fn main() {
    #[derive(serde::Deserialize)] struct Config { #[serde(rename = "deviceName")] name: String, #[serde(default)] enabled: bool } let c: Config = serde_json::from_str(r#"{"deviceName":"r1"}"#).unwrap(); assert_eq!(c.name, "r1"); assert!(!c.enabled);
}
```

### 178. CLI parsing with clap

Add clap with derive to define a typed CLI. Run cargo run -- --name Rust.

```rust
use clap::Parser;
#[derive(Parser)] struct Args { #[arg(long)] name: String }
fn main() { let a = Args::parse(); println!("Hello, {}", a.name); }
```

### 179. Regular expressions

Add regex to search text with a compiled pattern. Regex syntax is not a substitute for a full structured parser.

```rust
fn main() {
    let re = regex::Regex::new(r"\d+").unwrap(); assert_eq!(re.find("HTTP 200").unwrap().as_str(), "200");
}
```

### 180. Contextual application errors

Add anyhow for application-level error context. Libraries often expose typed errors instead.

```rust
use anyhow::Context;
fn main() -> anyhow::Result<()> { let _ = std::fs::read_to_string("config.toml").context("reading application configuration")?; Ok(()) }
```


## Thread safety and shared state

### 181. Arc thread-safe shared ownership

Arc atomically counts strong references; it does not make arbitrary inner mutation thread-safe.

```rust
fn main() {
    use std::sync::Arc; let a = Arc::new(42); let b = Arc::clone(&a); let t = std::thread::spawn(move || *b); assert_eq!(t.join().unwrap(), 42);
}
```

### 182. Mutex protected state

Mutex gives exclusive access via a guard; keep critical sections short and consider poisoning explicitly.

```rust
fn main() {
    use std::sync::Mutex; let x = Mutex::new(0); { let mut guard = x.lock().unwrap(); *guard += 1; } assert_eq!(*x.lock().unwrap(), 1);
}
```

### 183. Arc plus Mutex

Combine shared ownership with synchronized mutation across threads.

```rust
fn main() {
    use std::sync::{Arc, Mutex}; let n = Arc::new(Mutex::new(0)); let c = n.clone(); std::thread::spawn(move || *c.lock().unwrap() += 1).join().unwrap(); assert_eq!(*n.lock().unwrap(), 1);
}
```

### 184. RwLock multiple readers

RwLock permits simultaneous readers or one writer. Fairness depends on the implementation; benchmark rather than assuming it is faster.

```rust
fn main() {
    let lock = std::sync::RwLock::new(1); { let mut w = lock.write().unwrap(); *w = 2; } assert_eq!(*lock.read().unwrap(), 2);
}
```

### 185. Atomic counters

AtomicUsize supports atomic operations; Relaxed is sufficient for a standalone counter that does not synchronize other data.

```rust
fn main() {
    use std::sync::atomic::{AtomicUsize, Ordering}; let n = AtomicUsize::new(0); n.fetch_add(1, Ordering::Relaxed); assert_eq!(n.load(Ordering::Relaxed), 1);
}
```

### 186. Scoped threads

thread::scope allows threads to borrow local data because all scoped threads finish before scope returns.

```rust
fn main() {
    let data = vec![1, 2, 3]; std::thread::scope(|s| { s.spawn(|| assert_eq!(data.len(), 3)); });
}
```

### 187. Bounded synchronous channels

sync_channel limits queued messages and blocks senders when the queue is full, providing backpressure.

```rust
fn main() {
    let (tx, rx) = std::sync::mpsc::sync_channel(1); tx.send(7).unwrap(); assert_eq!(rx.recv().unwrap(), 7);
}
```

### 188. Receive timeouts

recv_timeout bounds waiting for a message. Distinguish timeout from disconnected sender.

```rust
fn main() {
    let (_tx, rx) = std::sync::mpsc::channel::<u32>(); assert!(matches!(rx.recv_timeout(std::time::Duration::from_millis(1)), Err(std::sync::mpsc::RecvTimeoutError::Timeout)));
}
```

### 189. OnceLock initialization

OnceLock safely initializes a shared value once, including across threads.

```rust
fn main() {
    static CONFIG: std::sync::OnceLock<String> = std::sync::OnceLock::new(); assert_eq!(CONFIG.get_or_init(|| "ready".into()), "ready");
}
```

### 190. Send and Sync basics

Send permits moving a type between threads; Sync permits sharing references across threads. Bounds let the compiler enforce these capabilities.

```rust
fn main() {
    fn thread_safe<T: Send + Sync>(_: T) {} thread_safe(std::sync::Arc::new(42));
}
```


## Async Rust and practical web foundations

### 191. Async functions and futures

An async fn returns a lazy future. A runtime polls it; constructing the future alone does not run its body. Add Tokio with macros and rt-multi-thread.

```rust
async fn answer() -> u32 { 42 }
#[tokio::main] async fn main() { assert_eq!(answer().await, 42); }
```

### 192. Async timers

Use nonblocking timers within a runtime rather than blocking an async worker thread. Add Tokio time feature.

```rust
#[tokio::main] async fn main() { tokio::time::sleep(std::time::Duration::from_millis(10)).await; println!("ready"); }
```

### 193. Spawning async tasks

Tokio spawn schedules a future and returns a JoinHandle. Await it and handle task failure.

```rust
#[tokio::main] async fn main() { let t = tokio::spawn(async { 7 }); assert_eq!(t.await.unwrap(), 7); }
```

### 194. Concurrent futures with join

Tokio join polls multiple futures concurrently on the current task, not necessarily on separate threads.

```rust
#[tokio::main] async fn main() { let (a, b) = tokio::join!(async { 1 }, async { 2 }); assert_eq!(a + b, 3); }
```

### 195. Async timeouts

Wrap a future with timeout to bound waiting. Dropping a timed-out future does not undo external side effects.

```rust
#[tokio::main] async fn main() { let r = tokio::time::timeout(std::time::Duration::from_millis(1), tokio::time::sleep(std::time::Duration::from_secs(1))).await; assert!(r.is_err()); }
```

### 196. Async bounded channels

Tokio mpsc send awaits capacity rather than blocking a runtime thread. Add Tokio sync feature.

```rust
#[tokio::main] async fn main() { let (tx, mut rx) = tokio::sync::mpsc::channel(1); tx.send(42).await.unwrap(); assert_eq!(rx.recv().await, Some(42)); }
```

### 197. Blocking work isolation

spawn_blocking moves synchronous blocking work to a separate pool. Long-running blocking work requires its own shutdown strategy.

```rust
#[tokio::main] async fn main() { let result = tokio::task::spawn_blocking(|| (1u64..=1000).sum::<u64>()).await.unwrap(); assert_eq!(result, 500500); }
```

### 198. TCP client basics

TcpStream connects to a TCP server. Set timeouts and define framing; TCP is a byte stream. Run only against a local test server on port 9000.

```rust
fn main() -> std::io::Result<()> { let s = std::net::TcpStream::connect("127.0.0.1:9000")?; s.set_read_timeout(Some(std::time::Duration::from_secs(2)))?; println!("{}", s.peer_addr()?); Ok(()) }
```

### 199. Basic HTTP with Axum

Add axum 0.8 and Tokio with macros, rt-multi-thread and net features. Start this local endpoint and curl /health from another terminal.

```rust
use axum::{Router, routing::get};
#[tokio::main] async fn main() -> std::io::Result<()> { let app = Router::new().route("/health", get(|| async { "ok" })); let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await?; axum::serve(listener, app).await }
```

### 200. JSON HTTP responses

Add axum, serde derive and Tokio as above. Json serializes a response and sets its content type.

```rust
use axum::{Router, Json, routing::get};
#[derive(serde::Serialize)] struct Health { status: &'static str }
#[tokio::main] async fn main() -> std::io::Result<()> { let app = Router::new().route("/health", get(|| async { Json(Health { status: "ok" }) })); let l = tokio::net::TcpListener::bind("127.0.0.1:3000").await?; axum::serve(l, app).await }
```


## Practice project

Build a JSON-reading CLI with typed errors, a tested parser library, and a local Axum endpoint. Add a bounded async job queue and verify that invalid inputs, full queues and missing files are handled deliberately.

## References

- [Rust Book](https://doc.rust-lang.org/book/)
- [Rust Reference](https://doc.rust-lang.org/reference/)
- [Standard library](https://doc.rust-lang.org/std/)
- [Cargo Book](https://doc.rust-lang.org/cargo/)
- [Rustonomicon](https://doc.rust-lang.org/nomicon/)
- [Tokio tutorial](https://tokio.rs/tokio/tutorial)
- [Crate documentation](https://docs.rs/)

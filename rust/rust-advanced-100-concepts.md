# Rust — 100 Advanced Concepts (201–300)

Continue from the [beginner guide](rust-beginner-100-concepts.md) and [intermediate guide](rust-intermediate-100-concepts.md). Each concept includes an explanation and a practical code, command, configuration or design example. Examples are independent unless explicitly linked; replace src/main.rs in a disposable learning project for runnable binary examples. Library, test, benchmark, configuration and SQL snippets require the indicated context. Examples have been reviewed for educational intent but not compiled or executed during preparation. Third-party APIs and tooling may change; consult their documentation. Do not use toy examples as production-ready systems.

## Setup

Use a recent stable Rust toolchain with edition 2024 (the as_chunks and Waker::noop examples require newer stable compilers than the minimum edition version). Nightly is needed only for explicitly marked tooling. Add dependencies as needed: bumpalo, rayon, futures-util, tracing, tracing-subscriber, serde with derive, serde_json, axum@0.8, tokio with macros,rt-multi-thread,time,sync,net,signal, tokio-util with rt, sqlx with runtime-tokio and postgres. Add loom and criterion as dev dependencies. Check crate documentation for compatible versions and features. For Criterion use [[bench]] with name = "sum" and harness = false. The proc-macro example belongs in a separate proc-macro crate.

## Contents

- 201–210: Advanced type system and abstraction
- 211–220: Unsafe Rust and memory correctness
- 221–230: Memory optimization and allocation
- 231–240: Concurrency and memory ordering
- 241–250: Async internals and resilient orchestration
- 251–260: Performance engineering
- 261–270: Production web services and observability
- 271–280: Distributed systems and persistence
- 281–290: Macros, FFI and library design
- 291–300: Architecture, security and release engineering

## Advanced type system and abstraction

### 201. Const generics

Const parameters carry compile-time values into types and functions. Use them for fixed-size buffers without dynamic allocation.

```rust
fn main() {
    fn sum<const N: usize>(a: [i32; N]) -> i32 { a.into_iter().sum() } assert_eq!(sum([1, 2, 3]), 6);
}
```

### 202. Generic associated types

GATs allow an associated type to depend on lifetimes or other generic parameters. They can represent lending APIs that borrow from their receiver.

```rust
fn main() {
    trait Lending { type Item<'a> where Self: 'a; fn get(&self) -> Self::Item<'_>; } struct Data(String); impl Lending for Data { type Item<'a> = &'a str; fn get(&self) -> &str { &self.0 } } assert_eq!(Data("x".into()).get(), "x");
}
```

### 203. Higher-ranked trait bounds

for<'a> requires a bound to hold for every appropriate lifetime rather than one chosen lifetime. Useful for callbacks borrowing temporary inputs.

```rust
fn main() {
    fn apply(f: impl for<'a> Fn(&'a str) -> usize) -> usize { let s = String::from("api"); f(&s) } assert_eq!(apply(str::len), 3);
}
```

### 204. PhantomData and marker types

PhantomData communicates logical ownership, variance and auto-trait relationships without storing an actual value.

```rust
fn main() {
    use std::marker::PhantomData; struct Id<T>(u64, PhantomData<T>); struct User; let id = Id::<User>(42, PhantomData); assert_eq!(id.0, 42);
}
```

### 205. Typestate design

Encode transitions in distinct types so invalid operations cannot be called in the wrong state. This example exposes approve only on Draft.

```rust
fn main() {
    struct Draft(String); struct Approved(String); impl Draft { fn approve(self) -> Approved { Approved(self.0) } } let a = Draft("proposal".into()).approve(); assert_eq!(a.0, "proposal");
}
```

### 206. Sealed traits

Use an inaccessible supertrait to restrict external implementations while exposing a public trait. This is a library evolution technique.

```rust
mod api { mod private { pub trait Sealed {} impl Sealed for u32 {} } pub trait Token: private::Sealed {} impl Token for u32 {} }
fn main() { fn accept(_: impl api::Token) {} accept(1u32); }
```

### 207. Coherence and orphan rule

A trait implementation generally requires either a local trait or a suitable local type. Wrap an external type to implement external behavior legally.

```rust
fn main() {
    struct Port(u16); impl std::fmt::Display for Port { fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result { write!(f, "{}", self.0) } } assert_eq!(Port(80).to_string(), "80");
}
```

### 208. Static versus dynamic dispatch

Generic calls are typically monomorphized; trait objects use dynamic dispatch and may reduce duplicated machine code. Benchmark actual workloads.

```rust
fn main() {
    fn generic(x: &impl std::fmt::Display) -> String { x.to_string() } fn dynamic(x: &dyn std::fmt::Display) -> String { x.to_string() } assert_eq!(generic(&42), dynamic(&42));
}
```

### 209. Object-safe API design

A dyn-compatible trait avoids unconstrained generic methods and restricts uses of Self. Put static-only methods behind Self: Sized.

```rust
fn main() {
    trait Service { fn call(&self) -> u32; fn new() -> Self where Self: Sized; } struct Api; impl Service for Api { fn call(&self) -> u32 { 1 } fn new() -> Self { Self } } let s: Box<dyn Service> = Box::new(Api::new()); assert_eq!(s.call(), 1);
}
```

### 210. Uninhabited types and Infallible

An uninhabited error type describes operations that cannot return an error through their declared interface.

```rust
fn main() {
    fn identity(n: u32) -> Result<u32, std::convert::Infallible> { Ok(n) } let Ok(n) = identity(7); assert_eq!(n, 7);
}
```


## Unsafe Rust and memory correctness

### 211. Unsafe boundary design

unsafe permits specific operations whose safety the compiler cannot prove. Keep unsafe blocks small and document invariants. This raw pointer is derived from a live reference.

```rust
fn main() {
    let value = 42; let p = &value as *const i32; // SAFETY: p points to a live initialized i32.
    assert_eq!(unsafe { *p }, 42);
}
```

### 212. Raw mutable pointers

Raw pointers may bypass borrow checking; dereferencing requires validity, alignment and appropriate aliasing. Avoid conflicting references while accessing the pointer.

```rust
fn main() {
    let mut n = 1; let p = &mut n as *mut i32; // SAFETY: p comes from an exclusive borrow and remains valid.
    unsafe { *p = 2; } assert_eq!(n, 2);
}
```

### 213. MaybeUninit

MaybeUninit represents storage that may not yet contain a valid T. assume_init requires a fully initialized valid value.

```rust
fn main() {
    let mut slot = std::mem::MaybeUninit::<u32>::uninit(); slot.write(42); // SAFETY: write initialized the slot.
    assert_eq!(unsafe { slot.assume_init() }, 42);
}
```

### 214. NonNull pointers

NonNull represents a non-null raw pointer. Non-null does not prove dereferenceability or ownership.

```rust
fn main() {
    let mut n = 9; let p = std::ptr::NonNull::from(&mut n); // SAFETY: original exclusive access is valid and no conflicting access occurs.
    assert_eq!(unsafe { *p.as_ptr() }, 9);
}
```

### 215. UnsafeCell and interior mutability

UnsafeCell is the primitive enabling interior mutation; callers still need aliasing and synchronization invariants. Prefer Cell, RefCell or Mutex.

```rust
fn main() {
    let c = std::cell::UnsafeCell::new(1); // SAFETY: this is local and no conflicting access exists.
    unsafe { *c.get() = 2; } assert_eq!(c.into_inner(), 2);
}
```

### 216. Manual destructor control

ManuallyDrop suppresses automatic destruction. Explicitly dropping twice or accessing a dropped value is invalid. Prefer ordinary RAII where possible.

```rust
fn main() {
    let mut value = std::mem::ManuallyDrop::new(String::from("x")); // SAFETY: dropped exactly once and never used afterward.
    unsafe { std::mem::ManuallyDrop::drop(&mut value); }
}
```

### 217. Layout and alignment

size_of and align_of expose type layout properties; default Rust representation does not promise stable field order for ABI use.

```rust
fn main() {
    println!("size={} align={}", std::mem::size_of::<(u8, u32)>(), std::mem::align_of::<(u8, u32)>());
}
```

### 218. repr C

Use repr(C) for C-compatible layout when exchanging supported fields. It does not make every Rust type FFI-safe.

```rust
fn main() {
    #[repr(C)] struct Header { kind: u32, len: u32 } assert_eq!(std::mem::size_of::<Header>(), 8);
}
```

### 219. Pointer provenance and slice construction

Raw slice construction requires a valid allocation, correct alignment, initialized elements and a bounded length. Do not reconstruct arbitrary integer addresses.

```rust
fn main() {
    let a = [1u32, 2, 3]; // SAFETY: pointer and length come from the same live array.
    let s = unsafe { std::slice::from_raw_parts(a.as_ptr(), a.len()) }; assert_eq!(s, &a);
}
```

### 220. Miri validation

Miri detects many categories of undefined behavior in executed Rust paths. It is not a formal proof and requires a compatible nightly toolchain.

```bash
rustup +nightly component add miri
cargo +nightly miri test
```


## Memory optimization and allocation

### 221. Pin and address-sensitive values

Pin restricts moving a pinned !Unpin value through safe APIs. It is central to self-referential futures and address-sensitive structures.

```rust
fn main() {
    let p = Box::pin(std::marker::PhantomPinned); let _r = p.as_ref();
}
```

### 222. Unpin semantics

Most ordinary types implement Unpin, so pinning them does not prevent safe movement out of the pin wrapper.

```rust
fn main() {
    let p = Box::pin(42); let b = std::pin::Pin::into_inner(p); assert_eq!(*b, 42);
}
```

### 223. Zero-sized types

Marker types such as () can occupy no storage. Do not infer allocation or pointer uniqueness from element count for ZSTs.

```rust
fn main() {
    assert_eq!(std::mem::size_of::<()>(), 0); let v = vec![(); 100]; assert_eq!(v.len(), 100);
}
```

### 224. Niche optimization

Some enum layouts reuse invalid bit patterns of their payloads. Option<NonZeroU32> has a guaranteed compact representation; do not assume arbitrary enums do.

```rust
fn main() {
    use std::num::NonZeroU32; assert_eq!(std::mem::size_of::<Option<NonZeroU32>>(), std::mem::size_of::<u32>());
}
```

### 225. Preallocation strategy

Reserve capacity when a trustworthy size estimate exists. Avoid blindly allocating according to untrusted input lengths.

```rust
fn main() {
    let mut v = Vec::with_capacity(1024); v.extend(0..1024); assert_eq!(v.len(), 1024);
}
```

### 226. Fallible allocation reservation

try_reserve reports capacity overflow or allocation failure rather than panicking for those conditions.

```rust
fn main() {
    let mut v: Vec<u8> = Vec::new(); assert!(v.try_reserve(1024).is_ok());
}
```

### 227. Compact slice ownership

Box<[T]> owns a fixed-length slice without a separate capacity field. Use it for finalized collections.

```rust
fn main() {
    let values: Box<[u32]> = vec![1, 2, 3].into_boxed_slice(); assert_eq!(values.len(), 3);
}
```

### 228. Arena allocation strategy

An arena groups allocations by lifetime and releases them together. Example uses bumpalo; values allocated with alloc are not individually dropped automatically.

```rust
fn main() {
    let arena = bumpalo::Bump::new(); let a = arena.alloc(42u32); assert_eq!(*a, 42);
}
```

### 229. Struct of arrays versus array of structs

Separate columns can improve locality for workloads scanning one field; row-oriented storage can suit full-record access. Measure both.

```rust
fn main() {
    let timestamps = [1u64, 2, 3]; let bytes = [10u64, 20, 30]; assert_eq!(timestamps.len(), bytes.len()); assert_eq!(bytes.iter().sum::<u64>(), 60);
}
```

### 230. Allocation reuse in hot paths

Clear and refill a buffer to reuse capacity, reducing allocator traffic when retention is acceptable.

```rust
fn main() {
    let mut buf = Vec::with_capacity(128); for _ in 0..10 { buf.clear(); buf.extend_from_slice(b"record"); } assert_eq!(&buf, b"record");
}
```


## Concurrency and memory ordering

### 231. Acquire and release ordering

A release store and an acquire load observing it establish synchronization. Use Relaxed only when ordering of other data is unnecessary.

```rust
fn main() {
    use std::sync::atomic::{AtomicBool, Ordering}; let flag = AtomicBool::new(false); flag.store(true, Ordering::Release); assert!(flag.load(Ordering::Acquire));
}
```

### 232. Sequential consistency

SeqCst adds a single total order for sequentially consistent operations. It simplifies some reasoning but is not a cure for protocol errors.

```rust
fn main() {
    use std::sync::atomic::{AtomicUsize, Ordering}; let n = AtomicUsize::new(0); n.fetch_add(1, Ordering::SeqCst); assert_eq!(n.load(Ordering::SeqCst), 1);
}
```

### 233. Compare-and-exchange

Atomic compare_exchange updates only if the observed value matches the expected one. Retry or handle failure explicitly.

```rust
fn main() {
    use std::sync::atomic::{AtomicUsize, Ordering}; let n = AtomicUsize::new(0); assert_eq!(n.compare_exchange(0, 1, Ordering::AcqRel, Ordering::Acquire), Ok(0));
}
```

### 234. Atomic retry loops

Use compare_exchange_weak in a retry loop, accounting for spurious failure. For simple arithmetic prefer fetch_add.

```rust
fn main() {
    use std::sync::atomic::{AtomicUsize, Ordering}; let n = AtomicUsize::new(0); let mut old = n.load(Ordering::Relaxed); loop { match n.compare_exchange_weak(old, old + 1, Ordering::Relaxed, Ordering::Relaxed) { Ok(_) => break, Err(v) => old = v } } assert_eq!(n.load(Ordering::Relaxed), 1);
}
```

### 235. Condition variables

Condvar coordinates waiting on a predicate protected by Mutex. Recheck the predicate because wakeups may be spurious.

```rust
fn main() {
    use std::sync::{Condvar, Mutex}; let ready = Mutex::new(true); let cv = Condvar::new(); let g = cv.wait_while(ready.lock().unwrap(), |r| !*r).unwrap(); assert!(*g);
}
```

### 236. Barrier synchronization

Barrier waits for a fixed number of participants to reach a phase boundary. Every participant must arrive.

```rust
fn main() {
    let b = std::sync::Barrier::new(2); std::thread::scope(|s| { s.spawn(|| { b.wait(); }); b.wait(); });
}
```

### 237. Lock ordering

Acquire multiple locks in a consistent global order to avoid circular waits. Never assume one fixed order protects unrelated code that uses another order.

```rust
fn main() {
    let a = std::sync::Mutex::new(1); let b = std::sync::Mutex::new(2); let x = a.lock().unwrap(); let y = b.lock().unwrap(); assert_eq!(*x + *y, 3);
}
```

### 238. Mutex poisoning recovery

Poisoning warns that a panic occurred while a guard was held. Inspect and repair invariants before clearing poison; never blindly ignore it.

```rust
fn main() {
    let lock = std::sync::Mutex::new(0); let result = lock.lock(); match result { Ok(mut guard) => *guard += 1, Err(poison) => { let mut guard = poison.into_inner(); *guard = 0; lock.clear_poison(); } }
}
```

### 239. Loom concurrency model testing

Loom explores interleavings of its instrumented synchronization primitives. Add loom as a dev dependency and run this as a test.

```rust
#[test] fn increment() { loom::model(|| { let n = loom::sync::Arc::new(loom::sync::atomic::AtomicUsize::new(0)); let c = n.clone(); let t = loom::thread::spawn(move || { c.fetch_add(1, loom::sync::atomic::Ordering::Relaxed); }); t.join().unwrap(); assert_eq!(n.load(loom::sync::atomic::Ordering::Relaxed), 1); }); }
```

### 240. Parallel iteration with Rayon

Add rayon and use parallel iterators for CPU-bound independent work. Avoid relying on reduction order for non-associative operations.

```rust
fn main() {
    use rayon::prelude::*; let total: u64 = (1u64..=1000).into_par_iter().sum(); assert_eq!(total, 500500);
}
```


## Async internals and resilient orchestration

### 241. Future polling model

Future::poll returns Ready or Pending. A pending future must arrange for a wakeup when progress becomes possible. This immediate future needs no wakeup.

```rust
use std::{future::Future, pin::Pin, task::{Context, Poll}};
struct Ready; impl Future for Ready { type Output = u32; fn poll(self: Pin<&mut Self>, _: &mut Context<'_>) -> Poll<u32> { Poll::Ready(42) } }
#[tokio::main] async fn main() { assert_eq!(Ready.await, 42); }
```

### 242. Waker and task scheduling

A Waker notifies the executor to poll a task again. Use runtime primitives instead of busy-polling or waking unconditionally.

```rust
fn main() {
    let w = std::task::Waker::noop(); let _ctx = std::task::Context::from_waker(w);
}
```

### 243. Cancellation safety

Dropping a future cancels local polling, not already performed side effects. Tokio mpsc recv is cancellation-safe in select.

```rust
#[tokio::main] async fn main() { let (tx, mut rx) = tokio::sync::mpsc::channel(1); tx.send(1).await.unwrap(); tokio::select! { n = rx.recv() => assert_eq!(n, Some(1)), _ = tokio::time::sleep(std::time::Duration::from_secs(1)) => {} } }
```

### 244. Structured task ownership with JoinSet

JoinSet tracks spawned tasks and aborts remaining tasks when dropped. Explicitly join or shut down tasks to observe results.

```rust
#[tokio::main] async fn main() { let mut set = tokio::task::JoinSet::new(); set.spawn(async { 7 }); assert_eq!(set.join_next().await.unwrap().unwrap(), 7); }
```

### 245. Cooperative cancellation tokens

Add tokio-util with rt feature. CancellationToken broadcasts a cancellation request; tasks must cooperate and release resources.

```rust
#[tokio::main] async fn main() { let token = tokio_util::sync::CancellationToken::new(); let child = token.clone(); let t = tokio::spawn(async move { child.cancelled().await; }); token.cancel(); t.await.unwrap(); }
```

### 246. Semaphore concurrency limits

A semaphore bounds concurrently admitted work; holding a permit represents capacity. Add Tokio sync feature.

```rust
#[tokio::main] async fn main() { let sem = tokio::sync::Semaphore::new(2); let _permit = sem.acquire().await.unwrap(); assert_eq!(sem.available_permits(), 1); }
```

### 247. Bounded asynchronous fan-out

Use buffer_unordered with a concurrency cap rather than spawning a task for every record. Add futures-util.

```rust
use futures_util::{stream, StreamExt};
#[tokio::main] async fn main() { let results: Vec<_> = stream::iter(0..10).map(|n| async move { n * 2 }).buffer_unordered(3).collect().await; assert_eq!(results.len(), 10); }
```

### 248. Watch channels

Watch keeps the latest value instead of every intermediate update. Use it for configuration and state snapshots.

```rust
#[tokio::main] async fn main() { let (tx, mut rx) = tokio::sync::watch::channel(0); tx.send(2).unwrap(); rx.changed().await.unwrap(); assert_eq!(*rx.borrow_and_update(), 2); }
```

### 249. Broadcast lag handling

Broadcast distributes events to subscribers using a bounded buffer. Lagging receivers must handle missed events explicitly.

```rust
#[tokio::main] async fn main() { let (tx, mut rx) = tokio::sync::broadcast::channel(1); tx.send(1).unwrap(); tx.send(2).unwrap(); assert!(matches!(rx.recv().await, Err(tokio::sync::broadcast::error::RecvError::Lagged(_)))); assert_eq!(rx.recv().await.unwrap(), 2); }
```

### 250. Graceful runtime shutdown

Stop accepting new work, request cancellation, drain within a deadline and abort remaining tasks deliberately. This example demonstrates a bounded join.

```rust
#[tokio::main] async fn main() { let mut task = tokio::spawn(async { tokio::time::sleep(std::time::Duration::from_secs(10)).await; }); if tokio::time::timeout(std::time::Duration::from_millis(5), &mut task).await.is_err() { task.abort(); let _ = task.await; } }
```


## Performance engineering

### 251. Microbenchmarking with Criterion

Add criterion as a dev dependency and define a [[bench]] target with harness=false in Cargo.toml. Save this in benches/sum.rs; use cargo bench.

```rust
use criterion::{criterion_group, criterion_main, Criterion};
fn bench(c: &mut Criterion) { c.bench_function("sum", |b| b.iter(|| (0..std::hint::black_box(1000u64)).sum::<u64>())); }
criterion_group!(benches, bench); criterion_main!(benches);
```

### 252. Black box optimization barriers

black_box helps prevent optimizations from making benchmark work disappear. It is best-effort and not a security primitive.

```rust
fn main() {
    let input = std::hint::black_box(100u64); let output = std::hint::black_box(input * 2); assert_eq!(output, 200);
}
```

### 253. CPU profiling

Profile optimized binaries with symbols and representative workloads. On Linux, perf availability and permissions vary; on macOS use Instruments.

```bash
cargo build --release
perf record -g -- target/release/rust_learning
perf report
```

### 254. Assembly inspection

Emit assembly to inspect hot loops. Inspect actual generated code before adding unsafe optimizations.

```bash
cargo rustc --release -- --emit=asm
```

### 255. Code size inspection

LTO and monomorphization influence binary size. cargo-bloat is an external tool; install it only when needed.

```bash
cargo install cargo-bloat
cargo bloat --release -n 20
```

### 256. Link-time optimization

LTO enables optimization across compilation units at the cost of build time. Compare measured size and performance.

```toml
[profile.release]
lto = "thin"
codegen-units = 1
```

### 257. Target CPU specialization

target-cpu=native can enable local CPU features but may produce a binary incompatible with older deployment machines.

```bash
RUSTFLAGS="-C target-cpu=native" cargo build --release
```

### 258. Cache-friendly traversal

Sequential traversal can improve locality compared with scattered accesses. Benchmark representative data layouts.

```rust
fn main() {
    let values: Vec<u64> = (0..1000).collect(); assert_eq!(values.iter().sum::<u64>(), 499500);
}
```

### 259. Portable SIMD-friendly chunks

Fixed-size chunks can help expose opportunities for compiler vectorization without unstable portable SIMD. Inspect assembly to confirm.

```rust
fn main() {
    let values = [1u32, 2, 3, 4, 5]; let (chunks, rest) = values.as_chunks::<2>(); let total: u32 = chunks.iter().map(|c| c[0] + c[1]).sum::<u32>() + rest.iter().sum::<u32>(); assert_eq!(total, 15);
}
```

### 260. Tail latency measurement

Averages hide slow requests. Use a histogram or a defined percentile method and report sample size and workload. This nearest-rank example uses sorted measurements.

```rust
fn main() {
    let mut samples = [10, 12, 14, 80, 100]; samples.sort_unstable(); let rank = (95 * samples.len()).div_ceil(100); assert_eq!(samples[rank - 1], 100);
}
```


## Production web services and observability

### 261. Typed Axum application state

Share immutable application configuration through State. Add Axum 0.8 and Tokio macros, rt-multi-thread, net.

```rust
use axum::{Router, extract::State, routing::get};
async fn health(State(name): State<String>) -> String { name }
#[tokio::main] async fn main() -> std::io::Result<()> { let app = Router::new().route("/health", get(health)).with_state("ready".to_owned()); let l = tokio::net::TcpListener::bind("127.0.0.1:3000").await?; axum::serve(l, app).await }
```

### 262. Typed request extraction

Axum Path extracts path parameters using a typed model. Invalid input receives an extractor rejection. Use Axum 0.8 brace syntax.

```rust
use axum::{Router, extract::Path, routing::get};
async fn item(Path(id): Path<u64>) -> String { format!("item {id}") }
#[tokio::main] async fn main() -> std::io::Result<()> { let app = Router::new().route("/items/{id}", get(item)); let l = tokio::net::TcpListener::bind("127.0.0.1:3000").await?; axum::serve(l, app).await }
```

### 263. Domain errors mapped to HTTP

Map expected domain errors to deliberate HTTP responses. Do not return internal stack traces or secret-bearing error strings. Add axum and serde.

```rust
use axum::{http::StatusCode, response::{IntoResponse, Response}};
enum AppError { Missing } impl IntoResponse for AppError { fn into_response(self) -> Response { match self { Self::Missing => (StatusCode::NOT_FOUND, "not found").into_response() } } }
fn main() { assert_eq!(AppError::Missing.into_response().status(), StatusCode::NOT_FOUND); }
```

### 264. Middleware and request limits

Limit body size before parsing to reduce resource exhaustion. Axum DefaultBodyLimit applies to participating extractors, not all streaming bodies.

```rust
use axum::{Router, extract::DefaultBodyLimit, routing::post};
#[tokio::main] async fn main() -> std::io::Result<()> { let app = Router::new().route("/echo", post(|body: String| async move { body })).layer(DefaultBodyLimit::max(64 * 1024)); let l = tokio::net::TcpListener::bind("127.0.0.1:3000").await?; axum::serve(l, app).await }
```

### 265. Tracing structured events

Add tracing and tracing-subscriber. Record structured fields rather than string concatenation, avoiding secrets and high-cardinality labels.

```rust
fn main() {
    tracing_subscriber::fmt::init(); tracing::info!(request_id = "demo-1", status = 200, "request complete");
}
```

### 266. Instrumenting async spans

Use tracing instrumentation on futures so context follows their polling across await points. Add tracing, tracing-subscriber and Tokio.

```rust
use tracing::Instrument;
#[tokio::main] async fn main() { tracing_subscriber::fmt::init(); async { tracing::info!("working"); }.instrument(tracing::info_span!("job", job_id = 7)).await; }
```

### 267. Metrics cardinality control

Keep metrics labels bounded; IDs belong in logs or traces. This local example maps arbitrary response codes to a small set of classes.

```rust
fn main() {
    fn label(code: u16) -> &'static str { match code { 200..=299 => "2xx", 400..=499 => "4xx", 500..=599 => "5xx", _ => "other" } } assert_eq!(label(503), "5xx");
}
```

### 268. Readiness versus liveness

Liveness answers whether the process should restart; readiness answers whether it should receive traffic. Do not make transient dependency failure automatically trigger restart loops.

```rust
fn main() {
    let process_healthy = true; let dependency_ready = false; assert!(process_healthy && !dependency_ready);
}
```

### 269. Request deadline budgets

Propagate remaining time across dependencies rather than resetting full timeouts at every hop. Instant is monotonic for elapsed-time calculations.

```rust
fn main() {
    let deadline = std::time::Instant::now() + std::time::Duration::from_secs(2); let remaining = deadline.saturating_duration_since(std::time::Instant::now()); assert!(remaining <= std::time::Duration::from_secs(2));
}
```

### 270. HTTP server graceful shutdown

Use Axum graceful shutdown with Tokio signal support. Ensure the deployment also bounds termination time.

```rust
use axum::{Router, routing::get};
#[tokio::main] async fn main() -> std::io::Result<()> { let app = Router::new().route("/health", get(|| async { "ok" })); let l = tokio::net::TcpListener::bind("127.0.0.1:3000").await?; axum::serve(l, app).with_graceful_shutdown(async { let _ = tokio::signal::ctrl_c().await; }).await }
```


## Distributed systems and persistence

### 271. Idempotency keys

Use a stable operation identity to deduplicate retries. This in-memory illustration is not durable or atomic across processes; production needs a transactional unique key.

```rust
fn main() {
    let mut processed = std::collections::HashSet::new(); assert!(processed.insert("event-1")); assert!(!processed.insert("event-1"));
}
```

### 272. Exponential backoff with cap

Increase retry intervals up to a cap. Add jitter in production and retry only operations safe to retry.

```rust
fn main() {
    let delays: Vec<_> = (0u32..6).map(|n| 100u64.saturating_mul(2u64.saturating_pow(n)).min(1000)).collect(); assert_eq!(delays, [100, 200, 400, 800, 1000, 1000]);
}
```

### 273. Retry classification

Retry transient errors selectively; validation failures should usually fail immediately. A timeout does not prove an operation had no effect.

```rust
fn main() {
    enum Error { Timeout, Invalid } fn retryable(e: Error) -> bool { matches!(e, Error::Timeout) } assert!(retryable(Error::Timeout)); assert!(!retryable(Error::Invalid));
}
```

### 274. Circuit breaker state machine

Track closed, open and half-open states; production needs synchronization, a cooldown and limited probe concurrency.

```rust
fn main() {
    enum State { Closed, Open, HalfOpen } fn permits(s: &State) -> bool { matches!(s, State::Closed | State::HalfOpen) } assert!(!permits(&State::Open));
}
```

### 275. Bulkhead isolation

Separate concurrency budgets for independent workloads so saturation in one cannot consume every permit. Add Tokio sync.

```rust
#[tokio::main] async fn main() { let reports = tokio::sync::Semaphore::new(1); let interactive = tokio::sync::Semaphore::new(2); let _busy = reports.acquire().await.unwrap(); assert!(reports.try_acquire().is_err()); assert!(interactive.try_acquire().is_ok()); }
```

### 276. Transactional outbox

Commit domain state and an outbox event together, then publish asynchronously. Consumers must still deduplicate because publishing can repeat. This is SQL for PostgreSQL.

```sql
BEGIN;
UPDATE jobs SET status = 'done' WHERE id = 42;
INSERT INTO outbox(event_id, payload) VALUES ('job-42-done', '{"job":42}');
COMMIT;
```

### 277. Optimistic concurrency control

Use a version predicate and check affected rows to reject stale updates. This SQL assumes a jobs table with a version column.

```sql
UPDATE jobs SET status = 'done', version = version + 1 WHERE id = 42 AND version = 7;
```

### 278. Parameterized SQL with SQLx

Add sqlx with runtime-tokio and postgres features, plus Tokio. Bind parameters instead of concatenating untrusted input. DATABASE_URL must refer to an authorized test database.

```rust
#[tokio::main] async fn main() -> Result<(), Box<dyn std::error::Error>> { let url = std::env::var("DATABASE_URL")?; let pool = sqlx::PgPool::connect(&url).await?; let n: i32 = sqlx::query_scalar("SELECT $1::int").bind(42i32).fetch_one(&pool).await?; assert_eq!(n, 42); Ok(()) }
```

### 279. TCP length-prefixed framing

Validate declared lengths before allocating and read exactly the expected bytes. This decoder works on a reader and bounds frame size.

```rust
fn main() {
    use std::io::{self, Read}; fn read_frame(mut r: impl Read) -> io::Result<Vec<u8>> { let mut h = [0; 4]; r.read_exact(&mut h)?; let n = u32::from_be_bytes(h) as usize; if n > 4096 { return Err(io::Error::new(io::ErrorKind::InvalidData, "oversized frame")); } let mut v = vec![0; n]; r.read_exact(&mut v)?; Ok(v) } assert_eq!(read_frame(&[0, 0, 0, 2, 65, 66][..]).unwrap(), b"AB");
}
```

### 280. Schema evolution and compatibility

Use optional or defaulted fields for additive changes only when old readers and writers accept them. Test both directions with real fixtures. Add serde derive and serde_json.

```rust
fn main() {
    #[derive(serde::Deserialize)] struct Event { id: u64, #[serde(default)] source: String } let e: Event = serde_json::from_str(r#"{"id":7}"#).unwrap(); assert_eq!(e.id, 7); assert!(e.source.is_empty());
}
```


## Macros, FFI and library design

### 281. Declarative macros

macro_rules matches token patterns and expands code at compile time. Use ordinary functions where they are sufficient.

```rust
fn main() {
    macro_rules! twice { ($e:expr) => {{ let x = $e; x + x }}; } assert_eq!(twice!(3), 6);
}
```

### 282. Macro repetition

Repetition matches a variable number of inputs. Use a separator and optional trailing comma for ergonomic syntax.

```rust
fn main() {
    macro_rules! list { ($($x:expr),* $(,)?) => { vec![$($x),*] }; } assert_eq!(list![1, 2, 3,], vec![1, 2, 3]);
}
```

### 283. Macro hygiene

Names introduced in a declarative macro generally do not collide with caller-local variables. Pass identifiers explicitly when interaction is intended.

```rust
fn main() {
    macro_rules! compute { ($e:expr) => {{ let value = 1; value + $e }}; } let value = 5; assert_eq!(compute!(value), 6);
}
```

### 284. Procedural macro architecture

A proc-macro crate transforms token streams at compile time. This example requires a separate crate with proc-macro=true in its library manifest.

```rust
use proc_macro::TokenStream;
#[proc_macro_attribute] pub fn passthrough(_: TokenStream, item: TokenStream) -> TokenStream { item }
```

### 285. C-compatible exported functions

Expose a C ABI using extern C and an unmangled symbol. Rust 2024 requires unsafe(no_mangle); ensure exported names do not collide. Use a cdylib crate type for a shared library.

```rust
#[unsafe(no_mangle)] pub extern "C" fn add_i32(a: i32, b: i32) -> i32 { a.wrapping_add(b) }
```

### 286. C strings at FFI boundaries

CString guarantees no interior NUL and supplies a terminated C representation. Borrowed pointers must not outlive the CString.

```rust
fn main() {
    let text = std::ffi::CString::new("api").unwrap(); let p = text.as_ptr(); // SAFETY: p is valid while text remains alive.
    let c = unsafe { std::ffi::CStr::from_ptr(p) }; assert_eq!(c.to_bytes(), b"api");
}
```

### 287. Opaque handles for FFI

Expose an opaque pointer rather than Rust-owned layout. This local demonstration reconstructs the Box exactly once; a real C API needs a documented create/free contract.

```rust
fn main() {
    let p = Box::into_raw(Box::new(42u32)); // SAFETY: p originated from Box::into_raw and has not been freed.
    let value = unsafe { Box::from_raw(p) }; assert_eq!(*value, 42);
}
```

### 288. Non-exhaustive public enums

non_exhaustive allows a library to add variants without requiring downstream matches to list every current variant. External matches need a wildcard.

```rust
fn main() {
    #[non_exhaustive] enum Status { Ready } let s = Status::Ready; match s { Status::Ready => println!("ready"), #[allow(unreachable_patterns)] _ => println!("other") }
}
```

### 289. Builder design with validation

Builders can collect optional configuration and validate required invariants at construction. Avoid returning invalid instances.

```rust
fn main() {
    struct Builder { port: Option<u16> } impl Builder { fn port(mut self, p: u16) -> Self { self.port = Some(p); self } fn build(self) -> Result<u16, &'static str> { self.port.filter(|p| *p != 0).ok_or("invalid port") } } assert_eq!(Builder { port: None }.port(8080).build(), Ok(8080));
}
```

### 290. Opaque error boundaries

Expose stable public error categories while retaining an internal source chain. Avoid leaking private implementation details through public types.

```rust
#[derive(Debug)] struct ReadError(std::io::Error); impl std::fmt::Display for ReadError { fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result { f.write_str("cannot read input") } } impl std::error::Error for ReadError { fn source(&self) -> Option<&(dyn std::error::Error + 'static)> { Some(&self.0) } }
fn main() { let e = ReadError(std::io::Error::other("internal")); assert_eq!(e.to_string(), "cannot read input"); }
```


## Architecture, security and release engineering

### 291. Hexagonal architecture

Separate domain logic from I/O through ports and adapters. A small trait allows tests to supply an in-memory implementation.

```rust
fn main() {
    trait Store { fn count(&self) -> u32; } struct Memory(u32); impl Store for Memory { fn count(&self) -> u32 { self.0 } } fn report(s: &impl Store) -> u32 { s.count() } assert_eq!(report(&Memory(3)), 3);
}
```

### 292. Dependency inversion for clocks

Inject a clock or time source when business logic depends on time. This avoids sleeping in tests and makes expiry deterministic.

```rust
fn main() {
    trait Clock { fn now(&self) -> u64; } struct Fake(u64); impl Clock for Fake { fn now(&self) -> u64 { self.0 } } fn expired(c: &impl Clock, deadline: u64) -> bool { c.now() >= deadline } assert!(expired(&Fake(10), 9));
}
```

### 293. Configuration validation boundary

Validate configuration once before constructing the service. Represent valid configuration with a distinct type to prevent accidental unchecked use.

```rust
fn main() {
    struct ValidPort(u16); impl TryFrom<u16> for ValidPort { type Error = &'static str; fn try_from(n: u16) -> Result<Self, Self::Error> { if n == 0 { Err("zero port") } else { Ok(Self(n)) } } } assert_eq!(ValidPort::try_from(8080).unwrap().0, 8080);
}
```

### 294. Secret redaction

Implement Debug that omits secret contents. Redaction is not memory zeroization or access control. Avoid logging secrets in every path.

```rust
fn main() {
    struct Secret(String); impl std::fmt::Debug for Secret { fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result { f.write_str("[REDACTED]") } } let s = Secret("example".into()); assert_eq!(format!("{s:?}"), "[REDACTED]"); assert_eq!(s.0.len(), 7);
}
```

### 295. Defensive integer arithmetic

Use checked operations and enforce domain limits when sizes originate from untrusted input.

```rust
fn main() {
    let count = usize::MAX; assert!(count.checked_mul(8).is_none());
}
```

### 296. Fuzz testing parsers

Use cargo-fuzz with a compatible nightly toolchain. Initialize a fuzz target and exercise the parser with arbitrary input; do not assume fuzzing proves correctness.

```bash
cargo install cargo-fuzz
cargo +nightly fuzz init
cargo +nightly fuzz run fuzz_target_1 -- -max_total_time=30
```

### 297. Dependency vulnerability audits

cargo-audit checks the lockfile against the RustSec advisory database. Findings require review; a clean audit is not a security guarantee.

```bash
cargo install cargo-audit --locked
cargo audit
```

### 298. Cross-compilation targets

rustup can install target standard libraries; some targets also require a compatible linker and native dependencies. Example targets Linux musl on x86-64.

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
```

### 299. Reproducible CI checks

Pin a toolchain when repeatability matters, use the lockfile and run formatting, lint and test gates. Environment and native tools also affect reproducibility.

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
```

### 300. Production capstone and failure testing

Build a bounded telemetry ingestion service with typed events, durable storage, idempotent writes, graceful shutdown and observable failure handling. This acceptance invariant checks duplicate logical events in a toy model.

```rust
fn main() {
    let mut ids = std::collections::HashSet::new(); let accepted = ["a", "b", "a"]; for id in accepted { ids.insert(id); } assert_eq!(ids.len(), 2);
}
```


## Practice project

Extend the intermediate service into a bounded, observable ingestion pipeline. Test duplicate delivery, downstream interruption, cancellation, overload, and restart recovery. Benchmark representative payloads, measure p95/p99 latency and memory, and document the architecture trade-offs. Use durable storage and transactions before claiming production readiness.

## References

- [Rust Book](https://doc.rust-lang.org/book/)
- [Rust Reference](https://doc.rust-lang.org/reference/)
- [Standard library](https://doc.rust-lang.org/std/)
- [Cargo Book](https://doc.rust-lang.org/cargo/)
- [Rustonomicon](https://doc.rust-lang.org/nomicon/)
- [Tokio tutorial](https://tokio.rs/tokio/tutorial)
- [Crate documentation](https://docs.rs/)

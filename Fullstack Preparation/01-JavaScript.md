# JavaScript — 100 Conceptual Interview Questions

Read each question and answer aloud before reviewing the visible explanation. Examples are illustrative; no output-prediction exercises are included. Code snippets are short demonstrations; some use surrounding application variables or browser APIs.

## Fundamentals (Q1–25)

### Q1. How does JavaScript execute code?

**Answer:** One job executes at a time per agent; hosts coordinate asynchronous operations and workers can run separately.

Run-to-completion means another job cannot interrupt the current synchronous code. CPU-heavy work can therefore delay other jobs.

**Practical example:** Fetch metrics without blocking during network I/O.

**Simple code example:**

```javascript
fetch('/api/metrics').then(r => r.json()).then(console.log);
```

**Memory keywords:** Agent, host, event loop

### Q2. What are JavaScript's primitive types?

**Answer:** Undefined, null, boolean, number, bigint, string and symbol are immutable primitive values.

A primitive assignment copies the value itself. Objects instead have observable identity.

**Practical example:** Use bigint for exact large integer counters.

**Simple code example:**

```javascript
const count = 9007199254740993n;
```

**Memory keywords:** Primitive, immutable, bigint

### Q3. How are arguments passed to functions?

**Answer:** Arguments are passed by value; an object value refers to an object, so mutations can be shared but parameter reassignment cannot replace the caller's binding.

Reassigning a parameter affects only its local binding. Copy an object first if the original must remain unchanged.

**Practical example:** A helper modifies a shared filter object.

**Simple code example:**

```javascript
const x = { count: 1 };
function inc(o) { o.count++; } inc(x);
```

**Memory keywords:** Identity, value, mutation

### Q4. How do var, let and const differ?

**Answer:** var is function-scoped or scoped to its global/module context; let and const are block-scoped. const prevents binding reassignment, not object mutation.

Prefer const by default and let when reassignment is needed. A block limits the visibility of lexical declarations.

**Practical example:** Use const for configuration and let for a changing counter.

**Simple code example:**

```javascript
const config = { limit: 10 };
let page = 1; page++;
```

**Memory keywords:** Scope, binding, reassignment

### Q5. What happens during hoisting?

**Answer:** Bindings are established before statements execute, with initialization rules depending on declaration kind.

Hoisting describes behavior, not a physical rearrangement of source code. Function declarations are generally initialized before body execution.

**Practical example:** var starts undefined, while let remains uninitialized until its declaration.

**Simple code example:**

```javascript
console.log(total); var total = 10; // undefined
```

**Memory keywords:** Declaration, initialization, binding

### Q6. What is the temporal dead zone?

**Answer:** A lexical binding cannot be accessed before initialization; doing so throws ReferenceError.

This behavior catches accidental access to uninitialized variables. Even typeof throws for an uninitialized lexical binding.

**Practical example:** A local let shadows an outer binding before the declaration runs.

**Simple code example:**

```javascript
{ /* console.log(n); would throw */ let n = 10; }
```

**Memory keywords:** TDZ, shadowing, ReferenceError

### Q7. What is lexical scope?

**Answer:** Outer variable lookup follows where a function is defined, not where it is called.

An inner binding can shadow a binding with the same name in an outer scope.

**Practical example:** A module helper accesses module configuration.

**Simple code example:**

```javascript
const region = 'US';
function label() { return region; }
```

**Memory keywords:** Scope chain, environment

### Q8. What is an execution context?

**Answer:** It represents the state required to evaluate code, including environments and relevant this information.

When a function returns, its active context is removed, but captured bindings may remain reachable.

**Practical example:** A function call pushes an execution context onto the stack.

**Simple code example:**

```javascript
function outer() { return inner(); } function inner() { return 1; }
```

**Memory keywords:** Context, stack, bindings

### Q9. What is a closure?

**Answer:** A function retains access to enclosing lexical bindings even after the enclosing call returns.

Closures capture bindings rather than necessarily taking a snapshot of their values. They are useful for private state and factories.

**Practical example:** A request factory captures a base URL.

**Simple code example:**

```javascript
function counter() { let n = 0; return () => ++n; } const next = counter();
```

**Memory keywords:** Capture, lexical environment, factory

### Q10. How do strict and loose equality differ?

**Answer:** Strict equality avoids coercion; loose equality follows conversion rules. Neither deeply compares objects.

Use Object.is when distinguishing signed zero or comparing NaN with itself matters. Object equality compares identity.

**Practical example:** Compare string IDs using strict equality.

**Simple code example:**

```javascript
0 == false; // true; 0 === false; // false
```

**Memory keywords:** Coercion, identity, equality

### Q11. What are truthy and falsy values?

**Answer:** Boolean conversion treats false, numeric zero, zero bigint, empty string, null, undefined and NaN as falsy; ordinary objects are truthy.

An empty array and an empty object are both truthy. Do not use truthiness to test whether a collection contains elements.

**Practical example:** Check zero metrics explicitly rather than treating them as missing.

**Simple code example:**

```javascript
const hasData = records.length > 0;
```

**Memory keywords:** Boolean, zero, NaN

### Q12. How do null and undefined differ?

**Answer:** These are distinct primitives; null conventionally signals intentional absence, undefined often signals a missing value.

Default parameters apply when an argument is undefined, not when it is explicitly null.

**Practical example:** An API returns null for an unavailable reading.

**Simple code example:**

```javascript
function greet(name = 'Guest') { return name; } greet(undefined);
```

**Memory keywords:** Absence, optionality, contract

### Q13. How do logical OR and nullish coalescing differ?

**Answer:** OR falls back for any falsy value; nullish coalescing only for null or undefined.

This distinction matters for valid false, empty strings and zero-valued metrics.

**Practical example:** Preserve a valid zero count with nullish coalescing.

**Simple code example:**

```javascript
const rate = 0;
const shown = rate ?? 100; // 0
```

**Memory keywords:** Fallback, falsy, nullish

### Q14. How does optional chaining work?

**Answer:** It short-circuits an optional access or call when the receiver is nullish; it does not suppress arbitrary exceptions.

It is not a substitute for validating an external response. Optional calls still fail if a non-nullish target is not callable.

**Practical example:** Read optional device metadata safely.

**Simple code example:**

```javascript
const region = device.metadata?.region ?? 'Unknown';
```

**Memory keywords:** Short circuit, receiver, nullish

### Q15. What determines this in ordinary functions?

**Answer:** It depends on invocation form, including method calls, explicit binding and construction; strict standalone calls receive undefined.

Extracting an ordinary method into a variable may lose its receiver. Explicit binding can preserve it.

**Practical example:** Bind a method before passing it as a callback.

**Simple code example:**

```javascript
const user = { name: 'Alex', get() { return this.name; } };
const get = user.get.bind(user);
```

**Memory keywords:** Receiver, call site, strict

### Q16. How do arrow functions differ from ordinary functions?

**Answer:** Arrows capture lexical this, lack their own arguments binding and cannot be constructors.

An arrow is useful for callbacks but is often unsuitable as an object method that needs a dynamic receiver.

**Practical example:** Use an arrow callback to retain surrounding context.

**Simple code example:**

```javascript
const team = { name: 'UI', labels() { return [1].map(() => this.name); } };
```

**Memory keywords:** Lexical this, callback, constructor

### Q17. How do call, apply and bind differ?

**Answer:** call invokes with explicit arguments and receiver, apply accepts an array-like argument list, and bind creates a bound function.

Binding returns a different function identity, which matters when removing event listeners.

**Practical example:** Bind a handler once when a stable receiver is needed.

**Simple code example:**

```javascript
function add(a, b) { return this.base + a + b; } add.call({ base: 1 }, 2, 3);
```

**Memory keywords:** Receiver, invocation, bind

### Q18. How does prototype inheritance work?

**Answer:** Objects delegate missing property lookup through a prototype chain.

Own properties take precedence over inherited properties. Object.hasOwn distinguishes own properties from inherited ones.

**Practical example:** Instances share methods on a class prototype.

**Simple code example:**

```javascript
const child = Object.create({ role: 'viewer' }); Object.hasOwn(child, 'role'); // false
```

**Memory keywords:** Delegation, prototype, inheritance

### Q19. How do classes relate to prototypes?

**Answer:** Classes build on prototypes and add semantics such as private fields and strict class bodies.

Instance methods normally live on the prototype, while instance fields are initialized on each instance.

**Practical example:** A parser class shares methods while hiding internal state.

**Simple code example:**

```javascript
class Counter { #n = 0; next() { return ++this.#n; } }
```

**Memory keywords:** Class, prototype, private field

### Q20. What is a higher-order function?

**Answer:** These accept or return functions to enable behavior composition.

Functions are first-class values, so behavior can be passed into reusable helpers.

**Practical example:** A logging wrapper returns an instrumented operation.

**Simple code example:**

```javascript
const twice = fn => x => fn(fn(x));
const addTwo = twice(x => x + 1);
```

**Memory keywords:** First-class function, wrapper, composition

### Q21. How do map, filter and reduce differ?

**Answer:** map transforms, filter selects, and reduce accumulates values.

These methods return new arrays for map and filter, but their callbacks can still introduce side effects.

**Practical example:** Transform samples, remove invalid readings and compute totals.

**Simple code example:**

```javascript
const total = [1, 2, 3].filter(n => n > 1).map(n => n * 2).reduce((a, b) => a + b, 0);
```

**Memory keywords:** Transform, select, accumulate

### Q22. What is destructuring?

**Answer:** It extracts values from objects or iterables into bindings, with optional defaults and renaming.

Defaults in destructuring apply to undefined, not null.

**Practical example:** Extract device ID and status from a record.

**Simple code example:**

```javascript
const { id, status = 'unknown' } = { id: 7 };
```

**Memory keywords:** Pattern, default, rename

### Q23. How do rest and spread differ?

**Answer:** Rest collects remaining values; spread expands iterables or copies enumerable own properties in suitable contexts.

Object spread is shallow and is commonly used for immutable updates.

**Practical example:** Collect extra arguments or build updated options.

**Simple code example:**

```javascript
const update = { ...config, limit: 20 };
const sum = (...ns) => ns.reduce((a,b) => a+b, 0);
```

**Memory keywords:** Collect, expand, shallow

### Q24. What is shallow versus deep copying?

**Answer:** Shallow copying preserves nested references; deep copying recreates supported nested values.

structuredClone supports many built-in types and cycles but not functions. Avoid deep cloning when only one branch changes.

**Practical example:** Copy a changed filter branch instead of cloning all state.

**Simple code example:**

```javascript
const copy = structuredClone({ filters: { region: 'US' } });
```

**Memory keywords:** Reference, clone, sharing

### Q25. What makes a function pure?

**Answer:** They return predictable results from inputs without observable side effects.

A pure function avoids observable changes to external state and is easier to test independently.

**Practical example:** Test bandwidth unit conversion without network access.

**Simple code example:**

```javascript
const toMbps = bitsPerSecond => bitsPerSecond / 1e6;
```

**Memory keywords:** Determinism, side effects, testing

## Intermediate and internal mechanisms (Q26–50)

### Q26. How does the browser event loop work?

**Answer:** It coordinates tasks, microtask checkpoints and rendering opportunities; jobs run to completion.

Promise reactions enter the microtask queue; timers schedule tasks. Rendering is controlled by the browser.

**Practical example:** A promise callback typically runs before a later eligible timer task.

**Simple code example:**

```javascript
console.log('sync'); Promise.resolve().then(() => console.log('microtask')); setTimeout(() => console.log('task'), 0);
```

**Memory keywords:** Task, microtask, rendering

### Q27. What is microtask starvation?

**Answer:** Continuously queued microtasks can delay subsequent tasks and rendering because checkpoints drain the queue.

Using await on an already resolved promise does not necessarily yield to input or rendering. Yield to a task when appropriate.

**Practical example:** Break lengthy promise-driven work into chunks that yield to tasks.

**Simple code example:**

```javascript
setTimeout(processNextChunk, 0);
```

**Memory keywords:** Microtask, starvation, yield

### Q28. What are Promise states?

**Answer:** Pending, fulfilled and rejected; fulfilled and rejected are settled. Resolution can adopt another promise's eventual state.

A promise can settle only once. It is not inherently a cancellation mechanism.

**Practical example:** A request promise stays pending while its result is unknown.

**Simple code example:**

```javascript
const p = fetch('/api/metrics'); p.then(console.log).catch(console.error);
```

**Memory keywords:** Pending, settled, adoption

### Q29. How does Promise chaining propagate results?

**Answer:** Each then returns a promise adopting the callback result or rejecting when it throws; missing handlers pass settlement through.

Returning another promise from a handler keeps the chain connected to that operation.

**Practical example:** Chain fetching, parsing and normalization.

**Simple code example:**

```javascript
fetch('/api/metrics').then(r => { if (!r.ok) throw Error('HTTP failure'); return r.json(); }).catch(console.error);
```

**Memory keywords:** Chain, adoption, rejection

### Q30. How do Promise combinators differ?

**Answer:** all requires every fulfillment, allSettled reports outcomes, race settles with the first settlement, any fulfills with the first fulfillment.

The combinators do not automatically cancel losing or pending operations. Choose based on whether partial success is acceptable.

**Practical example:** Use allSettled for independent widgets where partial success is acceptable.

**Simple code example:**

```javascript
const outcomes = await Promise.allSettled([loadTraffic(), loadRoutes()]);
```

**Memory keywords:** all, allSettled, race, any

### Q31. What does async/await actually do?

**Answer:** Async functions return promises; await suspends their continuation without blocking the entire agent.

Independent operations can be started together instead of awaiting them one by one.

**Practical example:** Await a response before parsing while other work proceeds.

**Simple code example:**

```javascript
const [traffic, routes] = await Promise.all([loadTraffic(), loadRoutes()]);
```

**Memory keywords:** Suspension, promise, continuation

### Q32. How should asynchronous errors be handled?

**Answer:** Await promises within try/catch or attach rejection handlers; a synchronous catch cannot catch a later unobserved rejection.

A fetch promise normally fulfills for HTTP error responses, so check response.ok separately.

**Practical example:** Handle failed metrics requests at the API boundary.

**Simple code example:**

```javascript
try { const r = await fetch('/api/metrics'); if (!r.ok) throw Error('HTTP error'); } catch (e) { console.error(e); }
```

**Memory keywords:** Rejection, catch, boundary

### Q33. How do finally blocks and Promise.finally differ?

**Answer:** A language finally runs when leaving try and can override completion; Promise.finally normally preserves settlement unless cleanup fails.

Avoid returning from a finally block because it can mask an earlier failure.

**Practical example:** Release resources without accidentally suppressing errors.

**Simple code example:**

```javascript
try { await run(); } finally { release(); }
```

**Memory keywords:** Cleanup, completion, rejection

### Q34. What is asynchronous iteration?

**Answer:** Async iterators return promises for iteration results, allowing incremental asynchronous consumption.

A consumer can stop early, and a well-designed iterator can release resources when iteration ends.

**Practical example:** Consume paginated records without collecting all pages first.

**Simple code example:**

```javascript
for await (const record of source) { consume(record); }
```

**Memory keywords:** Async iterator, streaming, for await

### Q35. What are generators useful for?

**Answer:** Generators suspend at yield and resume on demand while retaining execution state.

Generators are lazy; calling the generator function creates an iterator without running the body immediately.

**Practical example:** Generate batches of sample records lazily.

**Simple code example:**

```javascript
function* ids() { yield 1; yield 2; } const iterator = ids();
```

**Memory keywords:** Yield, iterator, lazy

### Q36. What is a race condition?

**Answer:** Correctness depends on the relative order of competing operations.

A sequence guard is useful even when obsolete work cannot be canceled.

**Practical example:** An old filter response overwrites a new chart; guard by request identity.

**Simple code example:**

```javascript
let version = 0; async function refresh() { const v = ++version;
const data = await load(); if (v === version) render(data); }
```

**Memory keywords:** Ordering, freshness, coordination

### Q37. How does AbortController work?

**Answer:** It broadcasts an abort signal to supporting APIs; it cannot forcibly stop arbitrary JavaScript or guarantee remote work stops.

Cancellation is cooperative. Create a fresh controller for a new operation after aborting the previous one.

**Practical example:** Abort an obsolete fetch and guard late results.

**Simple code example:**

```javascript
const controller = new AbortController(); fetch('/api/metrics', { signal: controller.signal }).catch(console.error); controller.abort();
```

**Memory keywords:** Signal, cancellation, stale response

### Q38. How do Map and ordinary objects differ?

**Answer:** Map supports arbitrary key values and collection APIs; objects suit structured records with string or symbol property keys.

Map preserves insertion order and exposes size directly. Plain objects are convenient for JSON-shaped records.

**Practical example:** Index records by device ID in a Map.

**Simple code example:**

```javascript
const byId = new Map(); byId.set('device-1', { rate: 100 });
```

**Memory keywords:** Key, collection, identity

### Q39. When should Set be used?

**Answer:** Set represents unique values with SameValueZero equality and insertion order; objects compare by identity.

A Set is useful for membership checks as well as deduplication.

**Practical example:** Deduplicate selected device IDs.

**Simple code example:**

```javascript
const unique = [...new Set(['a', 'b', 'a'])];
```

**Memory keywords:** Uniqueness, membership, identity

### Q40. How do WeakMap and WeakSet affect object lifetime?

**Answer:** They do not strongly retain eligible keys or members solely through the collection and are not enumerable.

Weak collections are not general-purpose enumerable caches and do not guarantee immediate collection.

**Practical example:** Associate metadata with temporary DOM elements.

**Simple code example:**

```javascript
const metadata = new WeakMap();
const node = {}; metadata.set(node, { active: true });
```

**Memory keywords:** Weak reference, lifetime, metadata

### Q41. What are property descriptors?

**Answer:** They define value/writable or getter/setter attributes plus enumerable and configurable flags.

A non-enumerable property is still accessible directly. Non-enumerability is not a security boundary.

**Practical example:** Make internal metadata non-enumerable.

**Simple code example:**

```javascript
const obj = {}; Object.defineProperty(obj, 'id', { value: 1, enumerable: false });
```

**Memory keywords:** Descriptor, enumerable, configurable

### Q42. How do freeze, seal and preventExtensions differ?

**Answer:** preventExtensions blocks new own properties; seal prevents removal and reconfiguration; freeze additionally makes own data properties non-writable. All are shallow.

Freezing an outer object does not recursively freeze nested objects.

**Practical example:** Freeze flat defaults.

**Simple code example:**

```javascript
const cfg = Object.freeze({ nested: { n: 1 } }); cfg.nested.n = 2;
```

**Memory keywords:** Extensibility, seal, freeze

### Q43. What are symbols used for?

**Answer:** Symbols are unique primitive identifiers useful as keys; well-known symbols customize protocols.

Two symbols created with Symbol are distinct even when their descriptions match.

**Practical example:** Use Symbol.iterator to expose collection iteration.

**Simple code example:**

```javascript
const key = Symbol('metadata');
const obj = { [key]: 42 };
```

**Memory keywords:** Unique key, protocol, symbol

### Q44. What are Proxy and Reflect used for?

**Answer:** Proxy intercepts object operations; Reflect supplies standard operations suitable for forwarding behavior.

Proxy traps must respect language invariants. Reflect helps forward operations with appropriate receiver semantics.

**Practical example:** Instrument property access in a diagnostic wrapper.

**Simple code example:**

```javascript
const p = new Proxy({}, { get(target, key, receiver) { return Reflect.get(target, key, receiver); } });
```

**Memory keywords:** Trap, forwarding, invariant

### Q45. How do ES modules and CommonJS differ?

**Answer:** ES modules have static import/export declarations and live bindings; CommonJS commonly uses runtime require and module.exports. Interop depends on host.

Module syntax and resolution depend on the host and project configuration. ES module imports are read-only bindings in the importing module.

**Practical example:** Use ES modules for frontend code and adapt legacy dependencies.

**Simple code example:**

```javascript
// ESM: export const limit = 10; // CommonJS: module.exports = { limit: 10 };
```

**Memory keywords:** ESM, CommonJS, live binding

### Q46. How can circular module dependencies cause failures?

**Answer:** Cycles may expose uninitialized ES module bindings or partially initialized CommonJS exports depending on evaluation order.

Avoid relying on initialization order in a dependency cycle. Extract shared contracts or redesign the dependency direction.

**Practical example:** Move shared contracts to a lower-level module.

**Simple code example:**

```javascript
// A and B both import shared.js instead of importing each other.
```

**Memory keywords:** Cycle, initialization, dependency

### Q47. What is dynamic import?

**Answer:** It loads a module asynchronously and returns a promise for its namespace; bundlers can use it as a split point.

Dynamic import may reject due to loading or evaluation failures; handle those failures at the feature boundary.

**Practical example:** Load an advanced chart editor on demand.

**Simple code example:**

```javascript
const charts = await import('./charts.js'); charts.render();
```

**Memory keywords:** Import, lazy load, chunk

### Q48. How do ArrayBuffer and typed arrays relate?

**Answer:** ArrayBuffer holds raw bytes; typed arrays interpret those bytes as numeric elements.

Multiple views can share a buffer. Changing one view can affect overlapping bytes read through another view.

**Practical example:** Store large numeric samples in Float64Array.

**Simple code example:**

```javascript
const bytes = new ArrayBuffer(16);
const values = new Float64Array(bytes); values[0] = 42;
```

**Memory keywords:** Buffer, view, numeric storage

### Q49. Why is Number unsuitable for some exact integers?

**Answer:** IEEE 754 binary64 cannot represent all integers beyond the safe range; BigInt supports arbitrary-size integers with distinct operations.

BigInt cannot be directly mixed with Number in ordinary arithmetic. JSON serialization needs an explicit conversion strategy.

**Practical example:** Transport large packet counters as decimal strings.

**Simple code example:**

```javascript
const packets = 9007199254740993n;
const payload = { packets: packets.toString() };
```

**Memory keywords:** Safe integer, IEEE 754, BigInt

### Q50. What are JSON serialization limitations?

**Answer:** JSON cannot preserve arbitrary JavaScript types, circular references or identity; unsupported values may be omitted, transformed or rejected.

Dates usually serialize as strings and functions are omitted from object properties. JSON is not a general cloning mechanism.

**Practical example:** Define timestamp and large integer serialization explicitly.

**Simple code example:**

```javascript
const json = JSON.stringify({ at: new Date(), count: 0 });
const data = JSON.parse(json);
```

**Memory keywords:** JSON, serialization, contract

## Senior performance and troubleshooting (Q51–75)

### Q51. How does garbage collection determine liveness?

**Answer:** Modern engines trace reachability from roots; unreachable objects become eligible for collection.

Circular references alone do not cause leaks when the entire cycle is unreachable. Collection timing is not guaranteed.

**Practical example:** A disposed chart is collectible once unwanted references disappear.

**Simple code example:**

```javascript
let record = { id: 1 }; record = null; // eligible if no other references remain
```

**Memory keywords:** Reachability, roots, lifetime

### Q52. What is generational garbage collection?

**Answer:** Engines can manage young and old allocations differently because many objects die young; algorithms vary.

Young-generation collection can reduce the cost of reclaiming short-lived allocations. Exact algorithms and thresholds vary by engine.

**Practical example:** Temporary transformation objects may be collected differently from long-lived caches.

**Memory keywords:** Generation, promotion, allocation

### Q53. How do stack and heap relate to memory?

**Answer:** Execution stacks track calls, while managed memory holds runtime allocations. Exact physical placement is engine-specific.

Avoid assuming all primitive values live on the stack. Engines may optimize representations and allocation.

**Practical example:** Deep recursion may exhaust the call stack despite free heap memory.

**Simple code example:**

```javascript
function recurse(n) { return n === 0 ? 0 : recurse(n - 1); }
```

**Memory keywords:** Stack, heap, implementation

### Q54. What is JIT compilation?

**Answer:** Just-in-time compilation translates code during execution using runtime observations; engines may use several tiers.

JIT optimization depends on workload behavior, and warm-up can influence benchmark results.

**Practical example:** A hot aggregation loop may be optimized after repeated execution.

**Simple code example:**

```javascript
// Benchmark representative calls after warm-up, not just a single invocation.
```

**Memory keywords:** JIT, profiling, optimization

### Q55. What are hidden classes and inline caches?

**Answer:** Some engines track shapes and cache property access information; these are implementation techniques, not language guarantees.

Consistent property initialization can help some engines, but readability and measured performance take priority.

**Practical example:** Consistent record shapes may help hot loops; measure first.

**Simple code example:**

```javascript
const makeRecord = (id, rate) => ({ id, rate });
```

**Memory keywords:** Shape, inline cache, engine

### Q56. What causes deoptimization?

**Answer:** An engine can abandon optimized code when speculative assumptions fail or other conditions require fallback.

Deoptimization is not necessarily a bug; it is part of speculative execution. Profile before trying to stabilize hot inputs.

**Practical example:** Unexpected input shapes can invalidate a hot function's optimization.

**Simple code example:**

```javascript
const add = (a, b) => a + b; add(1, 2); add('a', 'b');
```

**Memory keywords:** Speculation, assumption, fallback

### Q57. How do you diagnose browser memory leaks?

**Answer:** Reproduce interactions, compare heap snapshots and inspect retaining paths after comparable collection opportunities.

Look for retained objects and growing post-collection baselines rather than relying on a single heap measurement.

**Practical example:** Open and close chart panels repeatedly and examine retained instances.

**Memory keywords:** Heap snapshot, retaining path, baseline

### Q58. How do you prevent listener-related leaks?

**Answer:** Remove listeners using appropriate identity and options or supported abort signals; clean up subscriptions when ownership ends.

Cleanup should occur when the owning feature is destroyed. An abort signal can simplify removal of multiple listeners.

**Practical example:** Dispose resize listeners on panel removal.

**Simple code example:**

```javascript
const c = new AbortController(); window.addEventListener('resize', onResize, { signal: c.signal }); c.abort();
```

**Memory keywords:** Listener, cleanup, lifecycle

### Q59. Why can closures retain excessive memory?

**Answer:** A reachable closure can retain captured bindings and reachable objects; exact retention is engine-dependent.

Keep long-lived callbacks focused on the smallest necessary state and release subscriptions when no longer needed.

**Practical example:** Capture a record ID rather than an entire dataset when possible.

**Simple code example:**

```javascript
const makeHandler = id => () => selectDevice(id);
```

**Memory keywords:** Capture, reachability, lifetime

### Q60. How should a memory cache be bounded?

**Answer:** Set an entry or byte budget, define eviction and expiration, and monitor memory and hit rate.

TTL alone may allow a large burst of entries, so combine expiry with a capacity limit where necessary.

**Practical example:** Evict old query results when reaching the cache limit.

**Simple code example:**

```javascript
const cache = new Map(); cache.set(key, value); if (cache.size > 100) cache.delete(cache.keys().next().value); // FIFO
```

**Memory keywords:** LRU, TTL, budget

### Q61. How do debounce and throttle differ?

**Answer:** Debounce waits for a quiet interval; throttle limits invocation frequency according to a policy.

Debounce can delay continuous input indefinitely unless a maximum wait is configured. Throttle may need leading/trailing behavior.

**Practical example:** Debounce search input and throttle resize processing.

**Simple code example:**

```javascript
let timer;
function onSearch(q) { clearTimeout(timer); timer = setTimeout(() => search(q), 300); }
```

**Memory keywords:** Inactivity, frequency, scheduling

### Q62. What is event delegation?

**Answer:** Handle descendant events at an ancestor through propagation and target matching.

Use closest to match an intended descendant; not all events bubble.

**Practical example:** Use one table-level click listener for dynamic rows.

**Simple code example:**

```javascript
table.addEventListener('click', e => { const row = e.target.closest('tr'); if (row && table.contains(row)) selectRow(row); });
```

**Memory keywords:** Bubbling, target, delegation

### Q63. How do capture and bubbling differ?

**Answer:** Capture traverses ancestors toward the target; bubbling returns through ancestors for events that bubble.

stopPropagation affects traversal; preventDefault affects the default action when cancelable.

**Practical example:** Use delegated click handling at a container.

**Simple code example:**

```javascript
container.addEventListener('click', handler, { capture: true });
```

**Memory keywords:** Capture, target, bubble

### Q64. How do passive listeners improve responsiveness?

**Answer:** They promise not to cancel default actions, allowing supported input handling to proceed without waiting for cancellation.

Calling preventDefault inside a passive listener cannot cancel the event. Use passive only when cancellation is not needed.

**Practical example:** Use passive touch listeners when preventDefault is unnecessary.

**Simple code example:**

```javascript
window.addEventListener('touchmove', trackTouch, { passive: true });
```

**Memory keywords:** Passive, scrolling, default action

### Q65. What causes layout thrashing?

**Answer:** Repeatedly interleaving DOM writes and layout-dependent reads can force synchronous layout work.

Batching reads and writes reduces unnecessary forced layout calculations.

**Practical example:** Batch size reads before updating chart dimensions.

**Simple code example:**

```javascript
const width = panel.offsetWidth; chart.style.width = width + 'px';
```

**Memory keywords:** Layout, DOM reads, DOM writes

### Q66. What is requestAnimationFrame used for?

**Answer:** It schedules callbacks before rendering opportunities, making it useful for visual updates rather than precise timers.

It is usually paused or throttled in background tabs, so avoid using it for reliable background polling.

**Practical example:** Coalesce chart animation updates into frame callbacks.

**Simple code example:**

```javascript
requestAnimationFrame(() => updateChart());
```

**Memory keywords:** Frame, rendering, animation

### Q67. How do long tasks affect responsiveness?

**Answer:** Long main-thread tasks delay input and rendering; split work or offload suitable computation.

Measure long tasks and interaction delays using browser performance tools. Yield between chunks rather than monopolizing the thread.

**Practical example:** Chunk a large transformation so filters remain responsive.

**Simple code example:**

```javascript
function step() { if (queue.length) { process(queue.shift()); setTimeout(step, 0); } }
```

**Memory keywords:** Long task, responsiveness, yield

### Q68. When should Web Workers be used?

**Answer:** Use workers for suitable CPU-heavy tasks without direct DOM access, accounting for messaging and startup costs.

Workers are particularly useful when computation is expensive enough to justify messaging overhead.

**Practical example:** Compute a histogram in a worker and return compact results.

**Simple code example:**

```javascript
const worker = new Worker('./aggregate.js'); worker.postMessage(samples);
```

**Memory keywords:** Worker, parallelism, messaging

### Q69. How do transferables reduce worker overhead?

**Answer:** Supported transferables move ownership rather than clone contents; transferring an ArrayBuffer detaches it at the sender.

Transfer is different from sharing: the sender cannot keep using a detached ArrayBuffer.

**Practical example:** Transfer a numeric buffer when the sender no longer needs it.

**Simple code example:**

```javascript
const buffer = new ArrayBuffer(1024); worker.postMessage(buffer, [buffer]);
```

**Memory keywords:** Transfer, ownership, detachment

### Q70. How should large datasets be processed efficiently?

**Answer:** Reduce data near the source, choose suitable algorithms, minimize allocations and process incrementally.

Pagination, aggregation and typed representations can lower memory and transfer costs. Preserve the required accuracy.

**Practical example:** Request time-bucket aggregates instead of every raw record.

**Simple code example:**

```javascript
const totals = new Map(); for (const r of rows) totals.set(r.id, (totals.get(r.id) ?? 0) + r.bytes);
```

**Memory keywords:** Aggregation, algorithm, incremental

### Q71. Why does algorithmic complexity matter?

**Answer:** Inefficient algorithms can dominate latency as input grows regardless of micro-optimizations.

Algorithmic improvements usually matter more than changing minor syntax in a large loop.

**Practical example:** Index devices rather than repeatedly scanning all records.

**Simple code example:**

```javascript
const byId = new Map(records.map(r => [r.id, r]));
const match = byId.get(id);
```

**Memory keywords:** Complexity, indexing, scale

### Q72. What are memoization trade-offs?

**Answer:** Memoization avoids repeated computation but adds lookup cost, memory and invalidation complexity.

Memoize stable, expensive computations and define cache lifetime. Avoid caching cheap work without evidence.

**Practical example:** Cache expensive grouping only when inputs repeat reliably.

**Simple code example:**

```javascript
const cache = new Map();
function square(n) { if (!cache.has(n)) cache.set(n, n*n); return cache.get(n); }
```

**Memory keywords:** Cache key, invalidation, cost

### Q73. What is code splitting?

**Answer:** Divide a bundle into chunks loaded on demand, trading lower initial cost for later fetch and execution overhead.

Too many tiny chunks can create network overhead. Choose split points based on usage and bundle analysis.

**Practical example:** Split an infrequently used screen from startup code.

**Simple code example:**

```javascript
const openEditor = async () => (await import('./editor.js')).open();
```

**Memory keywords:** Chunk, startup, lazy

### Q74. What is tree shaking?

**Answer:** Build tools use analyzable module structure and side-effect information to eliminate unused code where safe.

Tree shaking depends on build configuration and side-effect behavior, not just using import syntax.

**Practical example:** Verify unused chart utilities are absent from the production bundle.

**Simple code example:**

```javascript
import { formatRate } from './formatters.js'; // unused exports may be removed
```

**Memory keywords:** Dead code, ESM, side effects

### Q75. How should performance improvements be validated?

**Answer:** Baseline representative workloads, profile, change relevant factors and compare results and regressions.

Use repeatable tests and representative data. A faster microbenchmark does not guarantee a better user experience.

**Practical example:** Compare interaction latency before and after grouping optimization.

**Simple code example:**

```javascript
performance.mark('start'); transform(rows); performance.mark('end'); performance.measure('transform', 'start', 'end');
```

**Memory keywords:** Baseline, profile, regression

## Architect-level design and reliability (Q76–100)

### Q76. What is bounded concurrency?

**Answer:** Limit operations in flight according to resource capacity rather than starting everything simultaneously.

Choose concurrency based on service limits, latency and resource usage. Avoid treating Promise.all as a limiter.

**Practical example:** Process thousands of requests through an adjustable worker pool.

**Simple code example:**

```javascript
for (let i = 0; i < items.length; i += 5) await Promise.all(items.slice(i, i+5).map(processItem));
```

**Memory keywords:** Concurrency limit, capacity, queue

### Q77. What is backpressure?

**Answer:** Communicate consumer capacity upstream so producers slow down or follow a bounded buffering or overflow policy.

Backpressure requires the producer or transport to respect capacity signals. Buffering without limits only delays overload.

**Practical example:** Pause stream consumption when a processing queue fills.

**Simple code example:**

```javascript
for await (const chunk of stream) { await consume(chunk); }
```

**Memory keywords:** Producer, consumer, flow control

### Q78. How should retries be designed?

**Answer:** Retry suitable transient failures with bounded attempts, backoff, jitter and deadlines, considering operation semantics.

Respect Retry-After where applicable and avoid retrying unsafe writes without an appropriate idempotency mechanism.

**Practical example:** Retry a safe read after a temporary failure rather than blindly repeating writes.

**Simple code example:**

```javascript
const delayMs = Math.min(1000 * 2 ** attempt, 10000) * (0.5 + Math.random());
```

**Memory keywords:** Retry budget, jitter, idempotency

### Q79. What is a circuit breaker?

**Answer:** Temporarily stop calls to a repeatedly failing dependency, then allow controlled recovery probes.

The breaker complements timeouts and retries. Define opening thresholds and recovery behavior based on dependency characteristics.

**Practical example:** Return a degraded response instead of repeatedly calling an unavailable service.

**Memory keywords:** Open, half-open, isolation

### Q80. How should deadlines propagate through workflows?

**Answer:** Use an overall time budget and pass remaining time or cancellation signals downstream.

Use a shared cancellation signal across related operations and distinguish an overall deadline from per-attempt timeouts.

**Practical example:** Cancel widget requests when the page deadline expires.

**Simple code example:**

```javascript
const signal = AbortSignal.timeout(5000);
await fetch('/api/metrics', { signal });
```

**Memory keywords:** Deadline, cancellation, budget

### Q81. How do you design polling without overlap?

**Answer:** Schedule the next request after the current one settles or enforce single-flight behavior with cancellation and backoff.

Completion-based scheduling avoids overlapping requests, but the interval becomes dependent on operation duration.

**Practical example:** Refresh metrics without accumulating slow polls.

**Simple code example:**

```javascript
async function poll() { try { await refresh(); } finally { if (active) setTimeout(poll, 1000); } }
```

**Memory keywords:** Polling, single-flight, backoff

### Q82. When should polling, SSE and WebSocket be selected?

**Answer:** Polling suits periodic reads; SSE suits server-to-client streams; WebSocket suits bidirectional messaging. Consider infrastructure and reconnection.

Choose the simplest transport that meets latency, direction and recovery requirements. All require failure handling.

**Practical example:** Use SSE for ongoing notifications without bidirectional messaging.

**Simple code example:**

```javascript
const events = new EventSource('/api/events'); events.onmessage = e => handle(JSON.parse(e.data));
```

**Memory keywords:** Polling, SSE, WebSocket

### Q83. How do you handle out-of-order stream events?

**Answer:** Use sequence numbers or defined timestamps, deduplication and gap recovery.

Define sequence scope and how to recover after reconnecting. Timestamps alone may be ambiguous under clock skew.

**Practical example:** Ignore duplicates and refetch a snapshot after a missing sequence.

**Simple code example:**

```javascript
if (event.seq > lastSeq) { apply(event); lastSeq = event.seq; } // add gap detection for ordered streams
```

**Memory keywords:** Sequence, deduplication, recovery

### Q84. How should errors cross module boundaries?

**Answer:** Use consistent categories, preserve causes and expose safe context without leaking secrets.

Preserve the original cause for diagnostics but return only safe public error messages.

**Practical example:** Distinguish timeout, authorization and validation failures.

**Simple code example:**

```javascript
throw new Error('Metrics request failed', { cause: originalError });
```

**Memory keywords:** Taxonomy, cause, safe context

### Q85. How can partial dashboard failures be isolated?

**Answer:** Separate independent features, provide local recovery and avoid unnecessary request coupling.

Avoid making unrelated widgets depend on one all-or-nothing request result. Display failures locally where possible.

**Practical example:** Display available charts while one widget offers retry.

**Simple code example:**

```javascript
const results = await Promise.allSettled([loadChart(), loadTable()]);
```

**Memory keywords:** Isolation, partial success, recovery

### Q86. How should application state be structured?

**Answer:** Separate domain data, UI state and transient operations by ownership; minimize duplicated derived state.

A single source of truth reduces synchronization bugs. Derive values when recomputation is inexpensive.

**Practical example:** Keep filters separate from fetched records and derive display totals.

**Simple code example:**

```javascript
const visible = records.filter(r => r.region === selectedRegion);
```

**Memory keywords:** Ownership, derived state, normalization

### Q87. What is structural sharing?

**Answer:** Create new containers along modified paths while retaining unchanged references.

Structural sharing avoids copying unchanged branches but requires disciplined immutable updates.

**Practical example:** Update one record without recreating all other records.

**Simple code example:**

```javascript
const next = { ...state, filters: { ...state.filters, region: 'EU' } };
```

**Memory keywords:** Immutable update, identity, changed path

### Q88. How do composition and inheritance compare?

**Answer:** Composition combines behaviors using collaborators; inheritance shares behavior through a hierarchy. Choose based on relationships and coupling.

Prefer composition when behaviors vary independently; inheritance is useful when a stable substitutable relationship exists.

**Practical example:** Compose formatting helpers instead of deep chart hierarchies.

**Simple code example:**

```javascript
const format = value => addUnit(round(value));
```

**Memory keywords:** Composition, inheritance, coupling

### Q89. How does dependency injection improve design?

**Answer:** Pass collaborators explicitly rather than constructing every dependency internally, improving substitution and testing.

Explicit dependencies also make configuration and ownership easier to understand.

**Practical example:** Inject a fetch client so tests can provide a fake.

**Simple code example:**

```javascript
const makeService = request => ({ load: () => request('/api/metrics') });
```

**Memory keywords:** Dependency, substitution, testing

### Q90. What is the adapter pattern?

**Answer:** Translate one interface into another expected by a consumer, isolating integration differences.

Keep the adapter small and avoid hiding important differences between implementations.

**Practical example:** Normalize chart library configuration behind an application contract.

**Simple code example:**

```javascript
const adapt = row => ({ id: row.device_id, value: row.bytes });
```

**Memory keywords:** Adapter, boundary, translation

### Q91. What is the observer pattern?

**Answer:** Subscribers receive notifications from a publisher; manage subscription lifetimes and failure semantics.

Define subscription cleanup and avoid assuming subscribers execute without errors.

**Practical example:** Notify widgets of filter changes and unsubscribe on disposal.

**Simple code example:**

```javascript
const listeners = new Set();
const subscribe = fn => { listeners.add(fn); return () => listeners.delete(fn); };
```

**Memory keywords:** Publisher, subscriber, lifecycle

### Q92. How should feature modules expose public APIs?

**Answer:** Expose small stable entry points, hide internals and enforce dependency direction.

Public entry points should provide stable contracts and keep consumers independent of private folder layout.

**Practical example:** Export a query interface rather than exposing internal helpers.

**Simple code example:**

```javascript
export { loadTraffic } from './traffic-service.js';
```

**Memory keywords:** Encapsulation, public API, dependency

### Q93. How should shared utilities be governed?

**Answer:** Extract proven common behavior, document contracts, assign ownership and avoid domain coupling.

Add shared code only after identifying stable common requirements. Version or coordinate changes when contracts evolve.

**Practical example:** Share cancellation helpers but keep device rules within their feature.

**Memory keywords:** Ownership, reuse, cohesion

### Q94. How do you prevent prototype pollution?

**Answer:** Validate untrusted keys and structures, avoid unsafe recursive merges, use appropriate dictionaries or Maps and patch dependencies.

Reject dangerous or unexpected keys at trust boundaries instead of relying on shallow filters for arbitrary nested input.

**Practical example:** Reject unexpected configuration keys before merging settings.

**Simple code example:**

```javascript
const safe = new Map(); if (allowedKeys.has(key)) safe.set(key, value);
```

**Memory keywords:** Untrusted input, merge, prototype

### Q95. How do you mitigate DOM-based XSS?

**Answer:** Avoid unsafe HTML insertion; use safe sinks, context-appropriate escaping or vetted sanitization, plus defense in depth such as CSP.

For untrusted plain text, use textContent rather than innerHTML. HTML sanitization needs a vetted library and appropriate configuration.

**Practical example:** Render untrusted labels as text.

**Simple code example:**

```javascript
label.textContent = deviceName;
```

**Memory keywords:** XSS, sanitization, safe sink

### Q96. Why is client validation insufficient for security?

**Answer:** Clients can be bypassed or modified; servers must enforce authorization, constraints and business rules.

The server must validate every request against its own authorization and input rules even when UI controls enforce limits.

**Practical example:** Validate tenant access and filter ranges in the API.

**Simple code example:**

```javascript
// Server-side: if (!canAccess(user, deviceId)) throw new Error('Forbidden');
```

**Memory keywords:** Trust boundary, authorization, validation

### Q97. How do you test asynchronous behavior?

**Answer:** Test observable outcomes with controlled dependencies, await completion and use fake clocks selectively.

Test rejected promises and stale responses as well as successful calls. Ensure asynchronous assertions are awaited.

**Practical example:** Verify an obsolete response cannot overwrite a newer result.

**Simple code example:**

```javascript
const result = await service.load(); if (result.id !== 1) throw Error('Unexpected result');
```

**Memory keywords:** Async test, controlled dependency, race

### Q98. How should frontend telemetry be designed?

**Answer:** Capture useful errors, timings and correlation context with privacy controls, sampling and bounded overhead.

Use consistent correlation IDs and avoid collecting tokens, sensitive URLs or unrestricted payloads.

**Practical example:** Attach a correlation ID to failed chart loads without logging sensitive payloads.

**Simple code example:**

```javascript
reportError({ operation: 'loadMetrics', requestId, category: 'timeout' });
```

**Memory keywords:** Telemetry, correlation, privacy

### Q99. How do you manage runtime compatibility?

**Answer:** Define supported environments, distinguish syntax transpilation from API polyfills and test real targets.

Transpilation changes syntax, while polyfills provide missing runtime functionality. Verify both against your support policy.

**Practical example:** Check a required browser API or provide a fallback.

**Simple code example:**

```javascript
if (typeof structuredClone === 'function') { copy = structuredClone(data); }
```

**Memory keywords:** Target, transpilation, polyfill

### Q100. How should a large JavaScript application evolve safely?

**Answer:** Use explicit boundaries, incremental migration, automated checks, observability and reversible rollout strategies.

Use small reversible changes with measurable outcomes instead of a single high-risk rewrite. Feature flags may assist rollout but need cleanup.

**Practical example:** Introduce a query client behind an adapter and migrate gradually.

**Simple code example:**

```javascript
const client = flags.useNewClient ? newClient : oldClient;
```

**Memory keywords:** Migration, contract, rollback


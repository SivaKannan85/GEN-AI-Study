# JavaScript — 100 Conceptual Interview Questions

Answer aloud before expanding each answer. Examples are illustrative; no output-prediction exercises are included.

## Fundamentals (Q1–25)

### Q1. How does JavaScript execute code?

<details>
<summary>Reveal answer</summary>

**Answer:** One job executes at a time per agent; hosts coordinate asynchronous operations and workers can run separately.

**Practical example:** Fetch metrics without blocking during network I/O.

**Memory keywords:** Agent, host, event loop

</details>

### Q2. What are JavaScript's primitive types?

<details>
<summary>Reveal answer</summary>

**Answer:** Undefined, null, boolean, number, bigint, string and symbol are immutable primitive values.

**Practical example:** Use bigint for exact large integer counters.

**Memory keywords:** Primitive, immutable, bigint

</details>

### Q3. How are arguments passed to functions?

<details>
<summary>Reveal answer</summary>

**Answer:** Arguments are passed by value; an object value refers to an object, so mutations can be shared but parameter reassignment cannot replace the caller's binding.

**Practical example:** A helper modifies a shared filter object.

**Memory keywords:** Identity, value, mutation

</details>

### Q4. How do var, let and const differ?

<details>
<summary>Reveal answer</summary>

**Answer:** var is function-scoped or scoped to its global/module context; let and const are block-scoped. const prevents binding reassignment, not object mutation.

**Practical example:** Use const for configuration and let for a changing counter.

**Memory keywords:** Scope, binding, reassignment

</details>

### Q5. What happens during hoisting?

<details>
<summary>Reveal answer</summary>

**Answer:** Bindings are established before statements execute, with initialization rules depending on declaration kind.

**Practical example:** var starts undefined, while let remains uninitialized until its declaration.

**Memory keywords:** Declaration, initialization, binding

</details>

### Q6. What is the temporal dead zone?

<details>
<summary>Reveal answer</summary>

**Answer:** A lexical binding cannot be accessed before initialization; doing so throws ReferenceError.

**Practical example:** A local let shadows an outer binding before the declaration runs.

**Memory keywords:** TDZ, shadowing, ReferenceError

</details>

### Q7. What is lexical scope?

<details>
<summary>Reveal answer</summary>

**Answer:** Outer variable lookup follows where a function is defined, not where it is called.

**Practical example:** A module helper accesses module configuration.

**Memory keywords:** Scope chain, environment

</details>

### Q8. What is an execution context?

<details>
<summary>Reveal answer</summary>

**Answer:** It represents the state required to evaluate code, including environments and relevant this information.

**Practical example:** A function call pushes an execution context onto the stack.

**Memory keywords:** Context, stack, bindings

</details>

### Q9. What is a closure?

<details>
<summary>Reveal answer</summary>

**Answer:** A function retains access to enclosing lexical bindings even after the enclosing call returns.

**Practical example:** A request factory captures a base URL.

**Memory keywords:** Capture, lexical environment, factory

</details>

### Q10. How do strict and loose equality differ?

<details>
<summary>Reveal answer</summary>

**Answer:** Strict equality avoids coercion; loose equality follows conversion rules. Neither deeply compares objects.

**Practical example:** Compare string IDs using strict equality.

**Memory keywords:** Coercion, identity, equality

</details>

### Q11. What are truthy and falsy values?

<details>
<summary>Reveal answer</summary>

**Answer:** Boolean conversion treats false, numeric zero, zero bigint, empty string, null, undefined and NaN as falsy; ordinary objects are truthy.

**Practical example:** Check zero metrics explicitly rather than treating them as missing.

**Memory keywords:** Boolean, zero, NaN

</details>

### Q12. How do null and undefined differ?

<details>
<summary>Reveal answer</summary>

**Answer:** These are distinct primitives; null conventionally signals intentional absence, undefined often signals a missing value.

**Practical example:** An API returns null for an unavailable reading.

**Memory keywords:** Absence, optionality, contract

</details>

### Q13. How do logical OR and nullish coalescing differ?

<details>
<summary>Reveal answer</summary>

**Answer:** OR falls back for any falsy value; nullish coalescing only for null or undefined.

**Practical example:** Preserve a valid zero count with nullish coalescing.

**Memory keywords:** Fallback, falsy, nullish

</details>

### Q14. How does optional chaining work?

<details>
<summary>Reveal answer</summary>

**Answer:** It short-circuits an optional access or call when the receiver is nullish; it does not suppress arbitrary exceptions.

**Practical example:** Read optional device metadata safely.

**Memory keywords:** Short circuit, receiver, nullish

</details>

### Q15. What determines this in ordinary functions?

<details>
<summary>Reveal answer</summary>

**Answer:** It depends on invocation form, including method calls, explicit binding and construction; strict standalone calls receive undefined.

**Practical example:** Bind a method before passing it as a callback.

**Memory keywords:** Receiver, call site, strict

</details>

### Q16. How do arrow functions differ from ordinary functions?

<details>
<summary>Reveal answer</summary>

**Answer:** Arrows capture lexical this, lack their own arguments binding and cannot be constructors.

**Practical example:** Use an arrow callback to retain surrounding context.

**Memory keywords:** Lexical this, callback, constructor

</details>

### Q17. How do call, apply and bind differ?

<details>
<summary>Reveal answer</summary>

**Answer:** call invokes with explicit arguments and receiver, apply accepts an array-like argument list, and bind creates a bound function.

**Practical example:** Bind a handler once when a stable receiver is needed.

**Memory keywords:** Receiver, invocation, bind

</details>

### Q18. How does prototype inheritance work?

<details>
<summary>Reveal answer</summary>

**Answer:** Objects delegate missing property lookup through a prototype chain.

**Practical example:** Instances share methods on a class prototype.

**Memory keywords:** Delegation, prototype, inheritance

</details>

### Q19. How do classes relate to prototypes?

<details>
<summary>Reveal answer</summary>

**Answer:** Classes build on prototypes and add semantics such as private fields and strict class bodies.

**Practical example:** A parser class shares methods while hiding internal state.

**Memory keywords:** Class, prototype, private field

</details>

### Q20. What is a higher-order function?

<details>
<summary>Reveal answer</summary>

**Answer:** These accept or return functions to enable behavior composition.

**Practical example:** A logging wrapper returns an instrumented operation.

**Memory keywords:** First-class function, wrapper, composition

</details>

### Q21. How do map, filter and reduce differ?

<details>
<summary>Reveal answer</summary>

**Answer:** map transforms, filter selects, and reduce accumulates values.

**Practical example:** Transform samples, remove invalid readings and compute totals.

**Memory keywords:** Transform, select, accumulate

</details>

### Q22. What is destructuring?

<details>
<summary>Reveal answer</summary>

**Answer:** It extracts values from objects or iterables into bindings, with optional defaults and renaming.

**Practical example:** Extract device ID and status from a record.

**Memory keywords:** Pattern, default, rename

</details>

### Q23. How do rest and spread differ?

<details>
<summary>Reveal answer</summary>

**Answer:** Rest collects remaining values; spread expands iterables or copies enumerable own properties in suitable contexts.

**Practical example:** Collect extra arguments or build updated options.

**Memory keywords:** Collect, expand, shallow

</details>

### Q24. What is shallow versus deep copying?

<details>
<summary>Reveal answer</summary>

**Answer:** Shallow copying preserves nested references; deep copying recreates supported nested values.

**Practical example:** Copy a changed filter branch instead of cloning all state.

**Memory keywords:** Reference, clone, sharing

</details>

### Q25. What makes a function pure?

<details>
<summary>Reveal answer</summary>

**Answer:** They return predictable results from inputs without observable side effects.

**Practical example:** Test bandwidth unit conversion without network access.

**Memory keywords:** Determinism, side effects, testing

</details>

## Intermediate and internal mechanisms (Q26–50)

### Q26. How does the browser event loop work?

<details>
<summary>Reveal answer</summary>

**Answer:** It coordinates tasks, microtask checkpoints and rendering opportunities; jobs run to completion.

**Practical example:** A promise callback typically runs before a later eligible timer task.

**Memory keywords:** Task, microtask, rendering

</details>

### Q27. What is microtask starvation?

<details>
<summary>Reveal answer</summary>

**Answer:** Continuously queued microtasks can delay subsequent tasks and rendering because checkpoints drain the queue.

**Practical example:** Break lengthy promise-driven work into chunks that yield to tasks.

**Memory keywords:** Microtask, starvation, yield

</details>

### Q28. What are Promise states?

<details>
<summary>Reveal answer</summary>

**Answer:** Pending, fulfilled and rejected; fulfilled and rejected are settled. Resolution can adopt another promise's eventual state.

**Practical example:** A request promise stays pending while its result is unknown.

**Memory keywords:** Pending, settled, adoption

</details>

### Q29. How does Promise chaining propagate results?

<details>
<summary>Reveal answer</summary>

**Answer:** Each then returns a promise adopting the callback result or rejecting when it throws; missing handlers pass settlement through.

**Practical example:** Chain fetching, parsing and normalization.

**Memory keywords:** Chain, adoption, rejection

</details>

### Q30. How do Promise combinators differ?

<details>
<summary>Reveal answer</summary>

**Answer:** all requires every fulfillment, allSettled reports outcomes, race settles with the first settlement, any fulfills with the first fulfillment.

**Practical example:** Use allSettled for independent widgets where partial success is acceptable.

**Memory keywords:** all, allSettled, race, any

</details>

### Q31. What does async/await actually do?

<details>
<summary>Reveal answer</summary>

**Answer:** Async functions return promises; await suspends their continuation without blocking the entire agent.

**Practical example:** Await a response before parsing while other work proceeds.

**Memory keywords:** Suspension, promise, continuation

</details>

### Q32. How should asynchronous errors be handled?

<details>
<summary>Reveal answer</summary>

**Answer:** Await promises within try/catch or attach rejection handlers; a synchronous catch cannot catch a later unobserved rejection.

**Practical example:** Handle failed metrics requests at the API boundary.

**Memory keywords:** Rejection, catch, boundary

</details>

### Q33. How do finally blocks and Promise.finally differ?

<details>
<summary>Reveal answer</summary>

**Answer:** A language finally runs when leaving try and can override completion; Promise.finally normally preserves settlement unless cleanup fails.

**Practical example:** Release resources without accidentally suppressing errors.

**Memory keywords:** Cleanup, completion, rejection

</details>

### Q34. What is asynchronous iteration?

<details>
<summary>Reveal answer</summary>

**Answer:** Async iterators return promises for iteration results, allowing incremental asynchronous consumption.

**Practical example:** Consume paginated records without collecting all pages first.

**Memory keywords:** Async iterator, streaming, for await

</details>

### Q35. What are generators useful for?

<details>
<summary>Reveal answer</summary>

**Answer:** Generators suspend at yield and resume on demand while retaining execution state.

**Practical example:** Generate batches of sample records lazily.

**Memory keywords:** Yield, iterator, lazy

</details>

### Q36. What is a race condition?

<details>
<summary>Reveal answer</summary>

**Answer:** Correctness depends on the relative order of competing operations.

**Practical example:** An old filter response overwrites a new chart; guard by request identity.

**Memory keywords:** Ordering, freshness, coordination

</details>

### Q37. How does AbortController work?

<details>
<summary>Reveal answer</summary>

**Answer:** It broadcasts an abort signal to supporting APIs; it cannot forcibly stop arbitrary JavaScript or guarantee remote work stops.

**Practical example:** Abort an obsolete fetch and guard late results.

**Memory keywords:** Signal, cancellation, stale response

</details>

### Q38. How do Map and ordinary objects differ?

<details>
<summary>Reveal answer</summary>

**Answer:** Map supports arbitrary key values and collection APIs; objects suit structured records with string or symbol property keys.

**Practical example:** Index records by device ID in a Map.

**Memory keywords:** Key, collection, identity

</details>

### Q39. When should Set be used?

<details>
<summary>Reveal answer</summary>

**Answer:** Set represents unique values with SameValueZero equality and insertion order; objects compare by identity.

**Practical example:** Deduplicate selected device IDs.

**Memory keywords:** Uniqueness, membership, identity

</details>

### Q40. How do WeakMap and WeakSet affect object lifetime?

<details>
<summary>Reveal answer</summary>

**Answer:** They do not strongly retain eligible keys or members solely through the collection and are not enumerable.

**Practical example:** Associate metadata with temporary DOM elements.

**Memory keywords:** Weak reference, lifetime, metadata

</details>

### Q41. What are property descriptors?

<details>
<summary>Reveal answer</summary>

**Answer:** They define value/writable or getter/setter attributes plus enumerable and configurable flags.

**Practical example:** Make internal metadata non-enumerable.

**Memory keywords:** Descriptor, enumerable, configurable

</details>

### Q42. How do freeze, seal and preventExtensions differ?

<details>
<summary>Reveal answer</summary>

**Answer:** preventExtensions blocks new own properties; seal prevents removal and reconfiguration; freeze additionally makes own data properties non-writable. All are shallow.

**Practical example:** Freeze flat defaults.

**Memory keywords:** Extensibility, seal, freeze

</details>

### Q43. What are symbols used for?

<details>
<summary>Reveal answer</summary>

**Answer:** Symbols are unique primitive identifiers useful as keys; well-known symbols customize protocols.

**Practical example:** Use Symbol.iterator to expose collection iteration.

**Memory keywords:** Unique key, protocol, symbol

</details>

### Q44. What are Proxy and Reflect used for?

<details>
<summary>Reveal answer</summary>

**Answer:** Proxy intercepts object operations; Reflect supplies standard operations suitable for forwarding behavior.

**Practical example:** Instrument property access in a diagnostic wrapper.

**Memory keywords:** Trap, forwarding, invariant

</details>

### Q45. How do ES modules and CommonJS differ?

<details>
<summary>Reveal answer</summary>

**Answer:** ES modules have static import/export declarations and live bindings; CommonJS commonly uses runtime require and module.exports. Interop depends on host.

**Practical example:** Use ES modules for frontend code and adapt legacy dependencies.

**Memory keywords:** ESM, CommonJS, live binding

</details>

### Q46. How can circular module dependencies cause failures?

<details>
<summary>Reveal answer</summary>

**Answer:** Cycles may expose uninitialized ES module bindings or partially initialized CommonJS exports depending on evaluation order.

**Practical example:** Move shared contracts to a lower-level module.

**Memory keywords:** Cycle, initialization, dependency

</details>

### Q47. What is dynamic import?

<details>
<summary>Reveal answer</summary>

**Answer:** It loads a module asynchronously and returns a promise for its namespace; bundlers can use it as a split point.

**Practical example:** Load an advanced chart editor on demand.

**Memory keywords:** Import, lazy load, chunk

</details>

### Q48. How do ArrayBuffer and typed arrays relate?

<details>
<summary>Reveal answer</summary>

**Answer:** ArrayBuffer holds raw bytes; typed arrays interpret those bytes as numeric elements.

**Practical example:** Store large numeric samples in Float64Array.

**Memory keywords:** Buffer, view, numeric storage

</details>

### Q49. Why is Number unsuitable for some exact integers?

<details>
<summary>Reveal answer</summary>

**Answer:** IEEE 754 binary64 cannot represent all integers beyond the safe range; BigInt supports arbitrary-size integers with distinct operations.

**Practical example:** Transport large packet counters as decimal strings.

**Memory keywords:** Safe integer, IEEE 754, BigInt

</details>

### Q50. What are JSON serialization limitations?

<details>
<summary>Reveal answer</summary>

**Answer:** JSON cannot preserve arbitrary JavaScript types, circular references or identity; unsupported values may be omitted, transformed or rejected.

**Practical example:** Define timestamp and large integer serialization explicitly.

**Memory keywords:** JSON, serialization, contract

</details>

## Senior performance and troubleshooting (Q51–75)

### Q51. How does garbage collection determine liveness?

<details>
<summary>Reveal answer</summary>

**Answer:** Modern engines trace reachability from roots; unreachable objects become eligible for collection.

**Practical example:** A disposed chart is collectible once unwanted references disappear.

**Memory keywords:** Reachability, roots, lifetime

</details>

### Q52. What is generational garbage collection?

<details>
<summary>Reveal answer</summary>

**Answer:** Engines can manage young and old allocations differently because many objects die young; algorithms vary.

**Practical example:** Temporary transformation objects may be collected differently from long-lived caches.

**Memory keywords:** Generation, promotion, allocation

</details>

### Q53. How do stack and heap relate to memory?

<details>
<summary>Reveal answer</summary>

**Answer:** Execution stacks track calls, while managed memory holds runtime allocations. Exact physical placement is engine-specific.

**Practical example:** Deep recursion may exhaust the call stack despite free heap memory.

**Memory keywords:** Stack, heap, implementation

</details>

### Q54. What is JIT compilation?

<details>
<summary>Reveal answer</summary>

**Answer:** Just-in-time compilation translates code during execution using runtime observations; engines may use several tiers.

**Practical example:** A hot aggregation loop may be optimized after repeated execution.

**Memory keywords:** JIT, profiling, optimization

</details>

### Q55. What are hidden classes and inline caches?

<details>
<summary>Reveal answer</summary>

**Answer:** Some engines track shapes and cache property access information; these are implementation techniques, not language guarantees.

**Practical example:** Consistent record shapes may help hot loops; measure first.

**Memory keywords:** Shape, inline cache, engine

</details>

### Q56. What causes deoptimization?

<details>
<summary>Reveal answer</summary>

**Answer:** An engine can abandon optimized code when speculative assumptions fail or other conditions require fallback.

**Practical example:** Unexpected input shapes can invalidate a hot function's optimization.

**Memory keywords:** Speculation, assumption, fallback

</details>

### Q57. How do you diagnose browser memory leaks?

<details>
<summary>Reveal answer</summary>

**Answer:** Reproduce interactions, compare heap snapshots and inspect retaining paths after comparable collection opportunities.

**Practical example:** Open and close chart panels repeatedly and examine retained instances.

**Memory keywords:** Heap snapshot, retaining path, baseline

</details>

### Q58. How do you prevent listener-related leaks?

<details>
<summary>Reveal answer</summary>

**Answer:** Remove listeners using appropriate identity and options or supported abort signals; clean up subscriptions when ownership ends.

**Practical example:** Dispose resize listeners on panel removal.

**Memory keywords:** Listener, cleanup, lifecycle

</details>

### Q59. Why can closures retain excessive memory?

<details>
<summary>Reveal answer</summary>

**Answer:** A reachable closure can retain captured bindings and reachable objects; exact retention is engine-dependent.

**Practical example:** Capture a record ID rather than an entire dataset when possible.

**Memory keywords:** Capture, reachability, lifetime

</details>

### Q60. How should a memory cache be bounded?

<details>
<summary>Reveal answer</summary>

**Answer:** Set an entry or byte budget, define eviction and expiration, and monitor memory and hit rate.

**Practical example:** Evict old query results when reaching the cache limit.

**Memory keywords:** LRU, TTL, budget

</details>

### Q61. How do debounce and throttle differ?

<details>
<summary>Reveal answer</summary>

**Answer:** Debounce waits for a quiet interval; throttle limits invocation frequency according to a policy.

**Practical example:** Debounce search input and throttle resize processing.

**Memory keywords:** Inactivity, frequency, scheduling

</details>

### Q62. What is event delegation?

<details>
<summary>Reveal answer</summary>

**Answer:** Handle descendant events at an ancestor through propagation and target matching.

**Practical example:** Use one table-level click listener for dynamic rows.

**Memory keywords:** Bubbling, target, delegation

</details>

### Q63. How do capture and bubbling differ?

<details>
<summary>Reveal answer</summary>

**Answer:** Capture traverses ancestors toward the target; bubbling returns through ancestors for events that bubble.

**Practical example:** Use delegated click handling at a container.

**Memory keywords:** Capture, target, bubble

</details>

### Q64. How do passive listeners improve responsiveness?

<details>
<summary>Reveal answer</summary>

**Answer:** They promise not to cancel default actions, allowing supported input handling to proceed without waiting for cancellation.

**Practical example:** Use passive touch listeners when preventDefault is unnecessary.

**Memory keywords:** Passive, scrolling, default action

</details>

### Q65. What causes layout thrashing?

<details>
<summary>Reveal answer</summary>

**Answer:** Repeatedly interleaving DOM writes and layout-dependent reads can force synchronous layout work.

**Practical example:** Batch size reads before updating chart dimensions.

**Memory keywords:** Layout, DOM reads, DOM writes

</details>

### Q66. What is requestAnimationFrame used for?

<details>
<summary>Reveal answer</summary>

**Answer:** It schedules callbacks before rendering opportunities, making it useful for visual updates rather than precise timers.

**Practical example:** Coalesce chart animation updates into frame callbacks.

**Memory keywords:** Frame, rendering, animation

</details>

### Q67. How do long tasks affect responsiveness?

<details>
<summary>Reveal answer</summary>

**Answer:** Long main-thread tasks delay input and rendering; split work or offload suitable computation.

**Practical example:** Chunk a large transformation so filters remain responsive.

**Memory keywords:** Long task, responsiveness, yield

</details>

### Q68. When should Web Workers be used?

<details>
<summary>Reveal answer</summary>

**Answer:** Use workers for suitable CPU-heavy tasks without direct DOM access, accounting for messaging and startup costs.

**Practical example:** Compute a histogram in a worker and return compact results.

**Memory keywords:** Worker, parallelism, messaging

</details>

### Q69. How do transferables reduce worker overhead?

<details>
<summary>Reveal answer</summary>

**Answer:** Supported transferables move ownership rather than clone contents; transferring an ArrayBuffer detaches it at the sender.

**Practical example:** Transfer a numeric buffer when the sender no longer needs it.

**Memory keywords:** Transfer, ownership, detachment

</details>

### Q70. How should large datasets be processed efficiently?

<details>
<summary>Reveal answer</summary>

**Answer:** Reduce data near the source, choose suitable algorithms, minimize allocations and process incrementally.

**Practical example:** Request time-bucket aggregates instead of every raw record.

**Memory keywords:** Aggregation, algorithm, incremental

</details>

### Q71. Why does algorithmic complexity matter?

<details>
<summary>Reveal answer</summary>

**Answer:** Inefficient algorithms can dominate latency as input grows regardless of micro-optimizations.

**Practical example:** Index devices rather than repeatedly scanning all records.

**Memory keywords:** Complexity, indexing, scale

</details>

### Q72. What are memoization trade-offs?

<details>
<summary>Reveal answer</summary>

**Answer:** Memoization avoids repeated computation but adds lookup cost, memory and invalidation complexity.

**Practical example:** Cache expensive grouping only when inputs repeat reliably.

**Memory keywords:** Cache key, invalidation, cost

</details>

### Q73. What is code splitting?

<details>
<summary>Reveal answer</summary>

**Answer:** Divide a bundle into chunks loaded on demand, trading lower initial cost for later fetch and execution overhead.

**Practical example:** Split an infrequently used screen from startup code.

**Memory keywords:** Chunk, startup, lazy

</details>

### Q74. What is tree shaking?

<details>
<summary>Reveal answer</summary>

**Answer:** Build tools use analyzable module structure and side-effect information to eliminate unused code where safe.

**Practical example:** Verify unused chart utilities are absent from the production bundle.

**Memory keywords:** Dead code, ESM, side effects

</details>

### Q75. How should performance improvements be validated?

<details>
<summary>Reveal answer</summary>

**Answer:** Baseline representative workloads, profile, change relevant factors and compare results and regressions.

**Practical example:** Compare interaction latency before and after grouping optimization.

**Memory keywords:** Baseline, profile, regression

</details>

## Architect-level design and reliability (Q76–100)

### Q76. What is bounded concurrency?

<details>
<summary>Reveal answer</summary>

**Answer:** Limit operations in flight according to resource capacity rather than starting everything simultaneously.

**Practical example:** Process thousands of requests through an adjustable worker pool.

**Memory keywords:** Concurrency limit, capacity, queue

</details>

### Q77. What is backpressure?

<details>
<summary>Reveal answer</summary>

**Answer:** Communicate consumer capacity upstream so producers slow down or follow a bounded buffering or overflow policy.

**Practical example:** Pause stream consumption when a processing queue fills.

**Memory keywords:** Producer, consumer, flow control

</details>

### Q78. How should retries be designed?

<details>
<summary>Reveal answer</summary>

**Answer:** Retry suitable transient failures with bounded attempts, backoff, jitter and deadlines, considering operation semantics.

**Practical example:** Retry a safe read after a temporary failure rather than blindly repeating writes.

**Memory keywords:** Retry budget, jitter, idempotency

</details>

### Q79. What is a circuit breaker?

<details>
<summary>Reveal answer</summary>

**Answer:** Temporarily stop calls to a repeatedly failing dependency, then allow controlled recovery probes.

**Practical example:** Return a degraded response instead of repeatedly calling an unavailable service.

**Memory keywords:** Open, half-open, isolation

</details>

### Q80. How should deadlines propagate through workflows?

<details>
<summary>Reveal answer</summary>

**Answer:** Use an overall time budget and pass remaining time or cancellation signals downstream.

**Practical example:** Cancel widget requests when the page deadline expires.

**Memory keywords:** Deadline, cancellation, budget

</details>

### Q81. How do you design polling without overlap?

<details>
<summary>Reveal answer</summary>

**Answer:** Schedule the next request after the current one settles or enforce single-flight behavior with cancellation and backoff.

**Practical example:** Refresh metrics without accumulating slow polls.

**Memory keywords:** Polling, single-flight, backoff

</details>

### Q82. When should polling, SSE and WebSocket be selected?

<details>
<summary>Reveal answer</summary>

**Answer:** Polling suits periodic reads; SSE suits server-to-client streams; WebSocket suits bidirectional messaging. Consider infrastructure and reconnection.

**Practical example:** Use SSE for ongoing notifications without bidirectional messaging.

**Memory keywords:** Polling, SSE, WebSocket

</details>

### Q83. How do you handle out-of-order stream events?

<details>
<summary>Reveal answer</summary>

**Answer:** Use sequence numbers or defined timestamps, deduplication and gap recovery.

**Practical example:** Ignore duplicates and refetch a snapshot after a missing sequence.

**Memory keywords:** Sequence, deduplication, recovery

</details>

### Q84. How should errors cross module boundaries?

<details>
<summary>Reveal answer</summary>

**Answer:** Use consistent categories, preserve causes and expose safe context without leaking secrets.

**Practical example:** Distinguish timeout, authorization and validation failures.

**Memory keywords:** Taxonomy, cause, safe context

</details>

### Q85. How can partial dashboard failures be isolated?

<details>
<summary>Reveal answer</summary>

**Answer:** Separate independent features, provide local recovery and avoid unnecessary request coupling.

**Practical example:** Display available charts while one widget offers retry.

**Memory keywords:** Isolation, partial success, recovery

</details>

### Q86. How should application state be structured?

<details>
<summary>Reveal answer</summary>

**Answer:** Separate domain data, UI state and transient operations by ownership; minimize duplicated derived state.

**Practical example:** Keep filters separate from fetched records and derive display totals.

**Memory keywords:** Ownership, derived state, normalization

</details>

### Q87. What is structural sharing?

<details>
<summary>Reveal answer</summary>

**Answer:** Create new containers along modified paths while retaining unchanged references.

**Practical example:** Update one record without recreating all other records.

**Memory keywords:** Immutable update, identity, changed path

</details>

### Q88. How do composition and inheritance compare?

<details>
<summary>Reveal answer</summary>

**Answer:** Composition combines behaviors using collaborators; inheritance shares behavior through a hierarchy. Choose based on relationships and coupling.

**Practical example:** Compose formatting helpers instead of deep chart hierarchies.

**Memory keywords:** Composition, inheritance, coupling

</details>

### Q89. How does dependency injection improve design?

<details>
<summary>Reveal answer</summary>

**Answer:** Pass collaborators explicitly rather than constructing every dependency internally, improving substitution and testing.

**Practical example:** Inject a fetch client so tests can provide a fake.

**Memory keywords:** Dependency, substitution, testing

</details>

### Q90. What is the adapter pattern?

<details>
<summary>Reveal answer</summary>

**Answer:** Translate one interface into another expected by a consumer, isolating integration differences.

**Practical example:** Normalize chart library configuration behind an application contract.

**Memory keywords:** Adapter, boundary, translation

</details>

### Q91. What is the observer pattern?

<details>
<summary>Reveal answer</summary>

**Answer:** Subscribers receive notifications from a publisher; manage subscription lifetimes and failure semantics.

**Practical example:** Notify widgets of filter changes and unsubscribe on disposal.

**Memory keywords:** Publisher, subscriber, lifecycle

</details>

### Q92. How should feature modules expose public APIs?

<details>
<summary>Reveal answer</summary>

**Answer:** Expose small stable entry points, hide internals and enforce dependency direction.

**Practical example:** Export a query interface rather than exposing internal helpers.

**Memory keywords:** Encapsulation, public API, dependency

</details>

### Q93. How should shared utilities be governed?

<details>
<summary>Reveal answer</summary>

**Answer:** Extract proven common behavior, document contracts, assign ownership and avoid domain coupling.

**Practical example:** Share cancellation helpers but keep device rules within their feature.

**Memory keywords:** Ownership, reuse, cohesion

</details>

### Q94. How do you prevent prototype pollution?

<details>
<summary>Reveal answer</summary>

**Answer:** Validate untrusted keys and structures, avoid unsafe recursive merges, use appropriate dictionaries or Maps and patch dependencies.

**Practical example:** Reject unexpected configuration keys before merging settings.

**Memory keywords:** Untrusted input, merge, prototype

</details>

### Q95. How do you mitigate DOM-based XSS?

<details>
<summary>Reveal answer</summary>

**Answer:** Avoid unsafe HTML insertion; use safe sinks, context-appropriate escaping or vetted sanitization, plus defense in depth such as CSP.

**Practical example:** Render untrusted labels as text.

**Memory keywords:** XSS, sanitization, safe sink

</details>

### Q96. Why is client validation insufficient for security?

<details>
<summary>Reveal answer</summary>

**Answer:** Clients can be bypassed or modified; servers must enforce authorization, constraints and business rules.

**Practical example:** Validate tenant access and filter ranges in the API.

**Memory keywords:** Trust boundary, authorization, validation

</details>

### Q97. How do you test asynchronous behavior?

<details>
<summary>Reveal answer</summary>

**Answer:** Test observable outcomes with controlled dependencies, await completion and use fake clocks selectively.

**Practical example:** Verify an obsolete response cannot overwrite a newer result.

**Memory keywords:** Async test, controlled dependency, race

</details>

### Q98. How should frontend telemetry be designed?

<details>
<summary>Reveal answer</summary>

**Answer:** Capture useful errors, timings and correlation context with privacy controls, sampling and bounded overhead.

**Practical example:** Attach a correlation ID to failed chart loads without logging sensitive payloads.

**Memory keywords:** Telemetry, correlation, privacy

</details>

### Q99. How do you manage runtime compatibility?

<details>
<summary>Reveal answer</summary>

**Answer:** Define supported environments, distinguish syntax transpilation from API polyfills and test real targets.

**Practical example:** Check a required browser API or provide a fallback.

**Memory keywords:** Target, transpilation, polyfill

</details>

### Q100. How should a large JavaScript application evolve safely?

<details>
<summary>Reveal answer</summary>

**Answer:** Use explicit boundaries, incremental migration, automated checks, observability and reversible rollout strategies.

**Practical example:** Introduce a query client behind an adapter and migrate gradually.

**Memory keywords:** Migration, contract, rollback

</details>


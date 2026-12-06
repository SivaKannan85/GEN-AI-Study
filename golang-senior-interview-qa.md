# 100 Senior Go Developer Interview Questions and Answers

A practical preparation guide for senior Go backend, microservices, and platform-engineering interviews.

## How to study

1. Answer each question aloud in 60–90 seconds.
2. Explain the trade-off, not only the definition.
3. Add one example from your production experience.
4. Answer the follow-up without reading.
5. Revisit weak sections using the checklist at the end.

## Contents

1. Go fundamentals
2. Types, interfaces, and generics
3. Memory and garbage collection
4. Concurrency
5. Context and error handling
6. Performance and profiling
7. HTTP and API design
8. Microservices and distributed systems
9. Testing and tooling
10. Architecture and production scenarios

## Go Fundamentals

### 1. Why is Go effective for backend services?

**Answer:** It offers static typing, fast builds, simple deployment, garbage collection, strong tooling, and low-cost concurrency. Its small language makes codebases easier to operate across teams.

**Production note:** Do not describe Go as universally fastest; emphasize delivery and operational predictability.

**Likely follow-up:** When would you choose Java, Rust, or Node.js instead?

### 2. What is the zero-value philosophy?

**Answer:** Every type has a default value. Good Go types make that value safe and useful, such as a zero-value mutex or empty buffer.

**Production note:** A nil map can be read but not written; a nil slice can usually be appended to.

**Likely follow-up:** How would you design a safe zero-value domain type?

### 3. How do `var`, `:=`, and `new` differ?

**Answer:** `var` declares at any scope, `:=` declares locals with inference, and `new(T)` returns a pointer to a zeroed `T`. Struct literals and `&T{}` are more common than `new`.

**Production note:** Watch for accidental `err` shadowing with `:=`.

**Likely follow-up:** Describe a bug caused by variable shadowing.

### 4. Why does Go favor composition?

**Answer:** Embedding, interfaces, and delegation combine behavior without rigid inheritance trees. Dependencies and contracts remain explicit.

**Production note:** Embedding promotes methods but is not inheritance; delegation is often clearer.

**Likely follow-up:** When would you embed a type?

### 5. How should packages be designed?

**Answer:** A package should represent one cohesive capability, expose a small API, avoid import cycles, and hide implementation details. Exported names begin with uppercase.

**Production note:** Prefer capability packages over generic `utils` packages.

**Likely follow-up:** How do you break an import cycle?

### 6. How do arrays and slices differ?

**Answer:** Array length is part of its type and assignment copies all elements. A slice is a descriptor over a backing array containing a pointer, length, and capacity.

**Production note:** Appending may allocate a new backing array; subslices can retain large arrays.

**Likely follow-up:** Why can changing a subslice change the original?

### 7. How do maps behave?

**Answer:** Maps are reference-like hash tables. Reads from a nil map are safe, writes panic, iteration order is unspecified, and concurrent read/write needs synchronization.

**Production note:** Pre-size large maps when cardinality is known and never depend on iteration order.

**Likely follow-up:** When is `sync.Map` appropriate?

### 8. What makes code idiomatic Go?

**Answer:** Idiomatic code is explicit, formatted by `gofmt`, uses small interfaces, returns errors, favors early returns, and avoids speculative abstractions.

**Production note:** Clarity matters more than mechanically applying slogans.

**Likely follow-up:** What signals over-engineering in a review?

### 9. What is `defer`?

**Answer:** A deferred call runs in LIFO order when its surrounding function returns, including during panic. Arguments are evaluated when the defer is registered.

**Production note:** Use it for unlock, close, rollback, and cleanup; avoid accumulating defers in long loops.

**Likely follow-up:** Can a defer alter named return values?

### 10. When should `init` be avoided?

**Answer:** `init` runs automatically before `main`, which makes dependencies and ordering less visible. Prefer explicit startup wiring except for unavoidable registration.

**Production note:** Hidden side effects make tests and configuration harder.

**Likely follow-up:** How would you replace an init-based registry?

## Types, Interfaces, and Generics

### 11. How does implicit interface satisfaction work?

**Answer:** A type implements an interface by having its methods; no declaration is required. Consumers can define the smallest interface they need.

**Production note:** Use compile-time checks like `var _ io.Reader = (*File)(nil)` when useful.

**Likely follow-up:** Why should consumers usually own interfaces?

### 12. How do pointer and value receiver method sets differ?

**Answer:** Value-receiver methods belong to `T` and `*T`; pointer-receiver methods belong only to `*T`. Pointer receivers support mutation and avoid large copies.

**Production note:** Do not copy structs containing mutexes; use receiver styles consistently.

**Likely follow-up:** Why might `*T` satisfy an interface while `T` does not?

### 13. When should a pointer receiver be used?

**Answer:** Use one when a method mutates state, identity matters, the struct is large, or it contains synchronization primitives. Small immutable values suit value receivers.

**Production note:** A pointer receiver alone does not prevent callers from copying the value.

**Likely follow-up:** Would you use one for a duration-like type?

### 14. What is the nil-interface trap?

**Answer:** An interface is nil only when both its dynamic type and value are nil. An interface holding a typed nil pointer is not nil.

**Production note:** Return literal nil when no interface value exists.

**Likely follow-up:** How would you reproduce and test this bug?

### 15. What are type assertions and switches?

**Answer:** `v, ok := x.(T)` safely extracts a dynamic value; a type switch handles several types. A one-result failed assertion panics.

**Production note:** Use them mainly at dynamic boundaries, not instead of good polymorphism.

**Likely follow-up:** When is a type switch appropriate?

### 16. When is `any` appropriate?

**Answer:** `any` is suitable for genuinely dynamic boundaries such as arbitrary JSON or generic infrastructure. Domain APIs should prefer concrete types or constrained generics.

**Production note:** Excessive `any` moves failures from compile time to runtime.

**Likely follow-up:** How would you safely model partially dynamic JSON?

### 17. How does embedding work?

**Answer:** An embedded field promotes its methods and fields through the outer type while remaining a distinct field. Name conflicts require explicit qualification.

**Production note:** Embedding exposes behavior as part of the outer API, increasing coupling.

**Likely follow-up:** Is embedding the same as inheritance?

### 18. What problem do generics solve?

**Answer:** Generics provide reusable, type-safe algorithms and containers without reflection or duplicate implementations. Constraints define permitted operations.

**Production note:** Use them when behavior is truly identical across types.

**Likely follow-up:** When is an interface better than a type parameter?

### 19. What does `~int` mean in a constraint?

**Answer:** It includes types whose underlying type is `int`, including named integer types. Unions form broader type sets.

**Production note:** Constraints are compile-time contracts, not ordinary runtime interfaces.

**Likely follow-up:** How would you define an ordered numeric constraint?

### 20. What types are comparable?

**Answer:** Comparable values support `==` and can be map keys. Slices, maps, and functions are not comparable except to nil; arrays and structs depend on their members.

**Production note:** Comparing interface values can panic when their dynamic values are non-comparable.

**Likely follow-up:** Why is `comparable` useful in generics?

## Memory and Garbage Collection

### 21. Is Go pass-by-reference?

**Answer:** No. Everything is passed by value. Pointers and descriptors such as slices, maps, channels, and interfaces are copied but may reference shared storage.

**Production note:** Be precise about which underlying state is shared.

**Likely follow-up:** How does this affect mutation guarantees?

### 22. How do Go pointers differ from C pointers?

**Answer:** They support indirection but not normal pointer arithmetic, and the runtime tracks memory for safety and garbage collection.

**Production note:** Keep `unsafe` behind narrow, benchmarked, well-tested boundaries.

**Likely follow-up:** When is `unsafe.Pointer` justified?

### 23. What is escape analysis?

**Answer:** The compiler decides whether a value stays on the stack or moves to the heap. Inspect decisions with `go build -gcflags='-m'`.

**Production note:** Heap allocation is not automatically bad; profile before changing code.

**Likely follow-up:** Can an interface conversion allocate?

### 24. What commonly causes allocations?

**Answer:** Escapes, slice/map growth, string-byte conversions, formatting, reflection, closures, and interface boxing can allocate.

**Production note:** Use `-benchmem` and optimize only measured hot paths.

**Likely follow-up:** How do allocation count and retained memory differ?

### 25. How can slices retain too much memory?

**Answer:** A small subslice still references the full backing array. Copy needed data into a smaller slice when the large buffer should be released.

**Production note:** Use full-slice expressions to restrict capacity when append isolation matters.

**Likely follow-up:** How would you prevent accidental overwrite via append?

### 26. How does the garbage collector work?

**Answer:** Go uses concurrent tri-color mark-and-sweep collection to keep pauses low. `GOGC` and `GOMEMLIMIT` trade CPU, memory, and collection frequency.

**Production note:** Tune with production-like evidence; reducing hot-path allocation is often better.

**Likely follow-up:** What does `GOMEMLIMIT` protect against?

### 27. How do goroutine stacks work?

**Answer:** They start small and grow or shrink dynamically, enabling many goroutines. The runtime can move stacks and update pointers.

**Production note:** Deep recursion can still exhaust memory; Go has no guaranteed tail-call optimization.

**Likely follow-up:** Why are goroutines cheaper than threads?

### 28. When should `sync.Pool` be used?

**Answer:** It reuses temporary objects to reduce allocation pressure, but entries can disappear at any GC. It is not a durable cache.

**Production note:** Reset pooled objects to avoid retaining memory or leaking data.

**Likely follow-up:** Why can pooling reduce performance?

### 29. How do you investigate a memory leak?

**Answer:** Compare heap profiles over time, inspect in-use and allocation views, check goroutine profiles, caches, queues, timers, and retained buffers.

**Production note:** Managed programs leak through unintended reachability and unbounded growth.

**Likely follow-up:** Which pprof views would you compare first?

### 30. How should memory optimization be approached?

**Answer:** Establish a baseline, profile realistic load, find dominant allocators or retained objects, make one change, benchmark, and verify service-level effects.

**Production note:** Do not trade readability for negligible micro-optimizations.

**Likely follow-up:** How would you prove an optimization helped?

## Concurrency

### 31. What is a goroutine?

**Answer:** It is a function scheduled concurrently by the Go runtime. Start it with `go f()`, but always define ownership, cancellation, and a join or shutdown path.

**Production note:** Unbounded goroutine creation causes memory and scheduling pressure.

**Likely follow-up:** How do you detect a goroutine leak?

### 32. How does the scheduler work?

**Answer:** The G-M-P model schedules goroutines over OS threads using logical processors, work stealing, network polling, and preemption.

**Production note:** `GOMAXPROCS` controls processors, not goroutine count.

**Likely follow-up:** What changes for CPU-bound work?

### 33. What is a data race?

**Answer:** It is concurrent access to the same memory where at least one operation writes and synchronization is absent. Use `go test -race`.

**Production note:** The detector finds only race paths that execute.

**Likely follow-up:** Why can racy code appear correct?

### 34. What guarantees do channels provide?

**Answer:** A matching send and receive transfer a value and establish synchronization. Channels coordinate ownership and flow, not unrelated shared state.

**Production note:** Use a mutex when protecting simple shared state is clearer.

**Likely follow-up:** When is a mutex preferable?

### 35. Buffered versus unbuffered channels?

**Answer:** Unbuffered channels rendezvous sender and receiver. Buffered channels decouple them up to a fixed capacity and then apply backpressure.

**Production note:** A larger buffer does not fix a slow consumer or deadlock.

**Likely follow-up:** How should capacity be chosen?

### 36. Who should close a channel?

**Answer:** The sending owner closes it when no more values will be produced. Receivers drain until `ok` is false.

**Production note:** Never close from multiple owners without coordination; sending to a closed channel panics.

**Likely follow-up:** Does every channel need to be closed?

### 37. How does `select` work?

**Answer:** It waits for one of several channel operations; if several are ready, one is chosen pseudo-randomly. Nil channels disable cases.

**Production note:** A `default` inside a tight loop can burn CPU.

**Likely follow-up:** How do you implement a cancellable send?

### 38. What is a worker pool?

**Answer:** A bounded number of workers consume jobs, controlling concurrency and protecting dependencies. Cancellation, errors, and result-channel closure must be owned.

**Production note:** Size pools from CPU or downstream capacity, not arbitrary constants.

**Likely follow-up:** How do CPU and I/O pools differ?

### 39. Mutex or RWMutex?

**Answer:** Use `Mutex` by default. `RWMutex` helps only when measured read-heavy contention outweighs its overhead.

**Production note:** Keep critical sections small and never copy a mutex after use.

**Likely follow-up:** Why can RWMutex be slower?

### 40. What is structured concurrency?

**Answer:** Child goroutines remain inside a parent scope with cancellation, error propagation, and a join point. `errgroup.WithContext` is a common approach.

**Production note:** Avoid fire-and-forget goroutines in request handlers.

**Likely follow-up:** Why is errgroup safer than a bare WaitGroup?

## Context and Error Handling

### 41. What is context for?

**Answer:** It carries cancellation, deadlines, and request-scoped metadata across API boundaries. It is normally the first parameter.

**Production note:** Do not store contexts for unrelated future work or use them as general parameter bags.

**Likely follow-up:** Why use private context-key types?

### 42. How should cancellation propagate?

**Answer:** Derive child contexts from the caller, pass them downstream, call cancel functions, and observe `ctx.Done()` in blocking work.

**Production note:** Cancellation is cooperative; loops and libraries must check it.

**Likely follow-up:** How would you test cancellation?

### 43. Why set remote-call timeouts?

**Answer:** Deadlines prevent slow dependencies from holding goroutines, sockets, and queue capacity indefinitely. Each call must fit the end-to-end budget.

**Production note:** Retries also consume the remaining budget.

**Likely follow-up:** Why is one global timeout inadequate?

### 44. How are errors represented?

**Answer:** An error is an ordinary value implementing `Error() string`. Callers decide whether to retry, translate, log, or return it.

**Production note:** Avoid logging and returning the same error at every layer.

**Likely follow-up:** What belongs in an error message?

### 45. How should errors be wrapped?

**Answer:** Use `fmt.Errorf("operation: %w", err)` and inspect with `errors.Is` or `errors.As`. Never match error strings.

**Production note:** Add useful context without secrets or payloads.

**Likely follow-up:** How do `%v` and `%w` differ?

### 46. When are custom errors useful?

**Answer:** Use them when callers need structured data or behavior, such as a retry delay, field name, or category.

**Production note:** Do not expose vendor-specific error types as permanent API contracts.

**Likely follow-up:** How would you model retryability?

### 47. When should panic and recover be used?

**Answer:** Panic is for programmer errors or broken invariants, not routine failure. Recover at process or request boundaries for containment and logging.

**Production note:** Recovery does not prove state remains valid.

**Likely follow-up:** Where would HTTP recovery middleware sit?

### 48. How should constructors be designed?

**Answer:** Validate required dependencies, establish invariants, apply defaults, and return ready-to-use values or an error.

**Production note:** If a constructor starts goroutines, expose lifecycle ownership and `Close`.

**Likely follow-up:** When is a struct literal better?

### 49. What are functional options?

**Answer:** Options such as `func(*Config) error` support optional configuration without unstable constructor signatures.

**Production note:** Keep required dependencies as explicit parameters and validate conflicting options.

**Likely follow-up:** When is the pattern overkill?

### 50. How do you design stable error contracts?

**Answer:** Expose a small set of domain categories or behavioral interfaces, then map internal failures at boundaries.

**Production note:** Never let database or cloud-provider strings become client contracts.

**Likely follow-up:** How would you map errors to HTTP status codes?

## Performance and Profiling

### 51. How do you benchmark correctly?

**Answer:** Use `testing.B`, isolate setup, run the operation in the loop, prevent dead-code elimination, report allocations, repeat runs, and compare with `benchstat`.

**Production note:** Microbenchmarks need representative inputs and do not replace load tests.

**Likely follow-up:** What does `-benchmem` show?

### 52. Which profiles does Go provide?

**Answer:** pprof supports CPU, heap, goroutine, mutex, block, thread, and allocation profiles; HTTP endpoints can expose them.

**Production note:** Secure profiling endpoints and collect under representative load.

**Likely follow-up:** Which profile finds lock contention?

### 53. When is execution tracing useful?

**Answer:** `go tool trace` shows scheduling, goroutine blocking, syscalls, network waits, GC, and processor utilization.

**Production note:** Capture short windows because traces are detailed and expensive.

**Likely follow-up:** When is trace better than CPU pprof?

### 54. How do you optimize slice allocation?

**Answer:** When approximate size is known, use `make([]T, 0, n)` and append. This reduces backing-array growth.

**Production note:** Do not reserve an untrusted worst-case size and create a memory spike.

**Likely follow-up:** How do length and capacity preallocation differ?

### 55. How should strings be built?

**Answer:** Use `strings.Builder` for incremental strings and `bytes.Buffer` for byte-oriented work. Fixed small concatenations are usually fine.

**Production note:** Do not copy a non-zero Builder.

**Likely follow-up:** When should you pre-grow the builder?

### 56. When is reflection appropriate?

**Answer:** It suits serializers, validators, and framework code that truly handles unknown types. It trades speed and compile-time safety for flexibility.

**Production note:** Cache metadata and hide reflection behind typed APIs.

**Likely follow-up:** Can generics always replace reflection?

### 57. How do JSON choices affect performance?

**Answer:** `encoding/json` is dependable but reflection-heavy; streaming reduces peak memory and specialized encoders may improve hot paths.

**Production note:** Limit body size and benchmark alternatives using real payloads.

**Likely follow-up:** Decoder or Unmarshal: when and why?

### 58. How should HTTP clients be reused?

**Answer:** Use a long-lived client and transport to reuse connections. Tune idle pools, per-host limits, TLS, and timeouts.

**Production note:** Creating clients per request defeats pooling; close or drain response bodies.

**Likely follow-up:** Why is DefaultClient risky?

### 59. What is backpressure?

**Answer:** It makes producers slow down or fail predictably when consumers saturate. Bounded queues, semaphores, deadlines, and shedding implement it.

**Production note:** Unbounded queues convert overload into latency and memory failure.

**Likely follow-up:** How should an overloaded API respond?

### 60. What is false sharing?

**Answer:** Frequently written independent fields on the same cache line cause cross-core invalidations. It matters only on measured concurrent hot paths.

**Production note:** Benchmark before padding structures or sharding counters.

**Likely follow-up:** When do sharded counters help?

## HTTP and API Design

### 61. How does net/http handle concurrency?

**Answer:** It generally runs each accepted request in its own goroutine, so shared dependencies must be concurrency-safe and expensive work bounded.

**Production note:** Set read-header, read, write, and idle timeouts.

**Likely follow-up:** What risks come from unlimited bodies?

### 62. How should middleware be structured?

**Answer:** Wrap `http.Handler` for recovery, IDs, authentication, logging, tracing, metrics, and limits. Ordering defines behavior.

**Production note:** Avoid consuming or replacing request bodies carelessly.

**Likely follow-up:** How do you unit-test middleware?

### 63. How is graceful shutdown implemented?

**Answer:** Stop readiness, call `Server.Shutdown` with a deadline, cancel background work, drain consumers, close dependencies, and exit.

**Production note:** Align the budget with the platform termination grace period.

**Likely follow-up:** What happens to keep-alive connections?

### 64. How should requests be validated?

**Answer:** Check syntax, type, and size at the transport boundary; enforce business rules in the service/domain layer.

**Production note:** Cap collections and strings and never confuse validation with authorization.

**Likely follow-up:** How do validation and authorization differ?

### 65. How should HTTP errors look?

**Answer:** Return consistent status codes and a safe envelope containing a machine code, message, and correlation ID.

**Production note:** Do not expose stack traces, SQL, or dependency internals.

**Likely follow-up:** When should you return 409?

### 66. How do idempotency keys work?

**Answer:** Store a key, request fingerprint, and result atomically so a retried side effect returns the original result.

**Production note:** Scope and expire keys; reject reuse with a different payload.

**Likely follow-up:** Which HTTP methods are naturally idempotent?

### 67. Offset or cursor pagination?

**Answer:** Offset pagination is simple but unstable and expensive at depth. Cursor pagination scales with a stable ordered key.

**Production note:** Use deterministic tie-breakers and enforce page-size limits.

**Likely follow-up:** How do you paginate duplicate timestamps?

### 68. How should API observability work?

**Answer:** Emit structured logs, rate/error/duration metrics, and traces with consistent request and trace IDs.

**Production note:** Avoid user IDs and other high-cardinality metric labels.

**Likely follow-up:** What attributes belong on an HTTP span?

### 69. How should rate limiting be designed?

**Answer:** Use token or leaky buckets at gateway, tenant, and expensive-operation boundaries, with clear retry information.

**Production note:** Consider distributed coordination, fairness, bursts, and fail-open versus fail-closed behavior.

**Likely follow-up:** Where would you enforce per-tenant limits?

### 70. How do you secure a Go HTTP API?

**Answer:** Use TLS, strong authentication, authorization at resource boundaries, input limits, safe headers, secret management, dependency scanning, and audit events.

**Production note:** Redact credentials and protect debug endpoints such as pprof.

**Likely follow-up:** What is the difference between authentication and authorization?

## Microservices and Distributed Systems

### 71. What defines a good service boundary?

**Answer:** It owns a cohesive business capability and data with a stable contract and independent lifecycle. Boundaries follow change and ownership.

**Production note:** Premature services add network, deployment, and consistency costs.

**Likely follow-up:** When should a module become a service?

### 72. HTTP, gRPC, or messaging?

**Answer:** HTTP favors interoperability, gRPC typed efficient RPC and streaming, and messaging temporal decoupling. Choose from latency, delivery, schema, and operations needs.

**Production note:** Do not choose solely from popularity.

**Likely follow-up:** When is messaging a poor fit?

### 73. What is a circuit breaker?

**Answer:** It stops calls after repeated failures, then probes recovery in a half-open state, limiting cascading resource exhaustion.

**Production note:** Combine it with deadlines, concurrency limits, and metrics.

**Likely follow-up:** How is it different from retry?

### 74. How should retries work?

**Answer:** Retry only transient, idempotent operations with bounded attempts, exponential backoff, jitter, and a context budget.

**Production note:** Retries amplify incidents when unconstrained.

**Likely follow-up:** Why is jitter important?

### 75. What is a bulkhead?

**Answer:** It isolates pools, queues, or concurrency by dependency, tenant, or workload so one failure cannot exhaust the service.

**Production note:** Isolation trades some utilization for resilience.

**Likely follow-up:** How would you isolate reporting traffic?

### 76. What delivery guarantees are realistic?

**Answer:** Systems usually provide at-most-once or at-least-once. Exactly-once claims apply only within defined boundaries.

**Production note:** Build idempotent consumers, retries, dead letters, and observability.

**Likely follow-up:** How do you deduplicate events?

### 77. What is the transactional outbox?

**Answer:** Write domain state and an outbox row in one database transaction, then publish asynchronously. It removes the database-broker dual-write gap.

**Production note:** Consumers still need idempotency and the relay needs monitoring.

**Likely follow-up:** How can CDC publish the outbox?

### 78. What is a saga?

**Answer:** It coordinates local transactions across services with compensating actions, through orchestration or choreography.

**Production note:** Compensation is not rollback and may involve irreversible actions.

**Likely follow-up:** When is orchestration clearer?

### 79. How should secrets and configuration be handled?

**Answer:** Load typed configuration, validate at startup, and retrieve secrets from a managed store with rotation where needed.

**Production note:** Never bake secrets into images or log them.

**Likely follow-up:** Should every setting reload live?

### 80. How should database pools be configured?

**Answer:** Share `sql.DB`, set open/idle counts and lifetimes against database capacity, pass contexts, and monitor wait time and saturation.

**Production note:** Replica count multiplied by pool size must fit the database.

**Likely follow-up:** How do you calculate a safe maximum?

## Testing and Tooling

### 81. What makes a good unit test?

**Answer:** It is deterministic, focused on observable behavior, fast, and independent. Cover boundaries and failures, not only happy paths.

**Production note:** Avoid coupling tests to private implementation details.

**Likely follow-up:** When should tests run in parallel?

### 82. What are table-driven tests?

**Answer:** They store named input/output cases and reuse test logic with `t.Run`, making edge coverage visible.

**Production note:** Avoid shared mutable fixtures and loop-capture bugs in parallel subtests.

**Likely follow-up:** Why give cases names?

### 83. Mocks, fakes, or real dependencies?

**Answer:** Use fakes for behavior, mocks when interactions are the contract, and real dependencies when integration semantics matter.

**Production note:** Over-mocking couples tests to call sequence and misses real behavior.

**Likely follow-up:** Why can an in-memory DB fake mislead?

### 84. What belongs in integration tests?

**Answer:** Verify database, broker, filesystem, and HTTP boundaries using isolated reproducible dependencies and diagnosable setup.

**Production note:** Control time and data, and clean up reliably.

**Likely follow-up:** How should CI run them?

### 85. What is fuzz testing?

**Answer:** Go fuzzing generates inputs to find panics, hangs, and invariant violations, then retains failures as regression cases.

**Production note:** Seed meaningful examples and bound parser resource use.

**Likely follow-up:** Which code benefits most?

### 86. What does the race detector miss?

**Answer:** It reports observed races, not all possible races, because unexecuted paths remain unseen and instrumentation changes timing.

**Production note:** Run it with meaningful tests and stress workloads.

**Likely follow-up:** Why are race binaries slower?

### 87. How should coverage be used?

**Answer:** Coverage identifies executed statements but not correctness or assertion quality. Use it to find untested risk.

**Production note:** Prioritize critical branches, concurrency, and failure paths over 100%.

**Likely follow-up:** What can high coverage miss?

### 88. What should CI analyze?

**Answer:** Run gofmt checks, `go vet`, tests, selected race tests, vulnerability scans, and a pinned curated linter set.

**Production note:** Noisy rules should be tuned rather than blindly enabled.

**Likely follow-up:** What bugs can go vet find?

### 89. How are modules managed?

**Answer:** `go.mod` records requirements and `go.sum` verifies downloads. Upgrade deliberately, run vulnerability checks, and keep dependencies minimal.

**Production note:** Review transitive dependencies and pin build tools.

**Likely follow-up:** What do GOPROXY and the checksum database do?

### 90. What is a golden-file test?

**Answer:** It compares generated output with a checked-in expected file and updates only through an explicit developer action.

**Production note:** Normalize nondeterministic fields and review diffs carefully.

**Likely follow-up:** When are structural assertions better?

## Architecture and Production Scenarios

### 91. How would you structure a large Go service?

**Answer:** Separate transport, use cases, domain, and infrastructure while grouping packages by capability. Wire dependencies in `main`.

**Production note:** Do not copy folder templates without enforcing useful dependency boundaries.

**Likely follow-up:** Where should interfaces live?

### 92. How would you design high-throughput ingestion?

**Answer:** Validate early, bound concurrency, batch writes, partition work, minimize allocations, apply backpressure, and make ingestion idempotent.

**Production note:** Protect downstream storage and define overload behavior before tuning throughput.

**Likely follow-up:** How do you preserve per-key ordering?

### 93. How do you debug rising latency with normal CPU?

**Answer:** Use histograms and traces to separate dependency, pool, lock, GC, queue, DNS, disk, and network time.

**Production note:** Compare p50/p95/p99 with saturation and recent deployments.

**Likely follow-up:** What if mutex wait rises?

### 94. How do you investigate growing goroutine count?

**Answer:** Compare goroutine profiles by stack and inspect blocked channels, stuck I/O, missing cancellation, tickers, and background loops.

**Production note:** Fix lifecycle ownership rather than raising limits.

**Likely follow-up:** How can response-body leaks contribute?

### 95. How do you handle duplicate events safely?

**Answer:** Use stable IDs and record processing or apply an idempotent update in the same transaction as the side effect.

**Production note:** A separate check then write is race-prone.

**Likely follow-up:** What if two consumers process the ID?

### 96. How do you protect an API during spikes?

**Answer:** Combine edge and instance limits, bounded work, deadlines, admission control, caching, autoscaling, and graceful shedding.

**Production note:** Autoscaling is too slow to be the only protection.

**Likely follow-up:** Where would a token bucket sit?

### 97. How do you deploy schema changes safely?

**Answer:** Use expand-and-contract: add compatible schema, deploy dual-compatible code, backfill, switch usage, and remove old schema later.

**Production note:** Keep destructive migration separate from the initial release.

**Likely follow-up:** How do you rename a column without downtime?

### 98. What observability should exist from day one?

**Answer:** Provide structured logs, RED/USE metrics, traces, readiness, build metadata, secure profiling, dashboards, and service objectives.

**Production note:** Telemetry must be bounded and privacy-safe.

**Likely follow-up:** What first five alerts would you create?

### 99. How do you review concurrent Go code?

**Answer:** Map shared state, owners, goroutine lifecycles, cancellation, channel closure, lock ordering, overload, shutdown, and partial failure.

**Production note:** Run race and stress tests, but also reason about invariants.

**Likely follow-up:** Which invariant should be documented?

### 100. What distinguishes a senior Go developer?

**Answer:** They explain trade-offs, build operable systems, reason about concurrency and failure, profile before optimizing, mentor others, and connect choices to business risk.

**Production note:** Strong answers include alternatives, evidence, rollout, and rollback.

**Likely follow-up:** How would you explain an architecture choice to non-specialists?

## Useful code patterns

### Cancellable concurrent work

```go
group, ctx := errgroup.WithContext(ctx)
for _, job := range jobs {
    job := job
    group.Go(func() error {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
            return process(ctx, job)
        }
    })
}
if err := group.Wait(); err != nil {
    return fmt.Errorf("process jobs: %w", err)
}
```

### Bounded concurrency

```go
sem := make(chan struct{}, 8)
for _, job := range jobs {
    sem <- struct{}{}
    go func(j Job) {
        defer func() { <-sem }()
        handle(j)
    }(job)
}
```

### Error wrapping

```go
result, err := repository.Find(ctx, id)
if err != nil {
    return Result{}, fmt.Errorf("find order %q: %w", id, err)
}
```

### Graceful HTTP shutdown

```go
ctx, cancel := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer cancel()

go func() {
    if err := server.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        log.Printf("server failed: %v", err)
        cancel()
    }
}()

<-ctx.Done()
shutdownCtx, stop := context.WithTimeout(context.Background(), 10*time.Second)
defer stop()
_ = server.Shutdown(shutdownCtx)
```

## Quick revision checklist

- Explain slices, maps, interfaces, method sets, nil behavior, and generics precisely.
- Design goroutine lifecycles with cancellation, bounded concurrency, and clean shutdown.
- Choose deliberately among channels, mutexes, atomics, worker pools, and semaphores.
- Diagnose CPU, memory, blocking, mutex, goroutine, and latency issues with Go tooling.
- Build resilient services using deadlines, backpressure, retries, and idempotency.
- Design stable APIs and error contracts without leaking implementation details.
- Test across unit, integration, race, fuzz, load, and failure scenarios.
- Discuss pools, event delivery, outbox, sagas, and zero-downtime migrations.
- Connect decisions to reliability, security, cost, operability, and maintainability.

## Senior interview answer framework

1. **Clarify:** workload, scale, latency, consistency, failure, and security requirements.
2. **Design:** components, data flow, ownership, and interfaces.
3. **Protect:** deadlines, limits, backpressure, idempotency, and graceful degradation.
4. **Observe:** logs, metrics, traces, profiles, and service objectives.
5. **Validate:** tests, benchmarks, load experiments, rollout, and rollback.
6. **Trade off:** alternatives, costs, and why the decision fits the constraints.

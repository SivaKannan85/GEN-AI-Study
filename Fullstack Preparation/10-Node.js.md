# Node.js — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative snippets. Examples assume relevant imports, application helpers and a supported Node.js runtime. Some commands or configuration fragments are not standalone JavaScript. No output-prediction exercises.

## Fundamentals and runtime (Q1–25)

### Q1. What is Node.js?

**Answer:** Node.js is a JavaScript runtime built on V8 with host APIs for networking, files and other system operations. It is not a web framework or a separate programming language.

**Practical example:** Build a service that retrieves and aggregates metrics.

**Simple code example:**

```javascript
console.log(process.version);
```

**Memory keywords:** Runtime, V8, host APIs

### Q2. How does Node.js differ from browser JavaScript?

**Answer:** Both execute JavaScript, but their host APIs and security boundaries differ. Node provides process and filesystem access, while browsers expose the DOM and browser-specific APIs.

**Practical example:** Read a server-side configuration file.

**Simple code example:**

```javascript
import { readFile } from 'node:fs/promises';
```

**Memory keywords:** Host, filesystem, DOM

### Q3. What is V8?

**Answer:** V8 is the JavaScript engine responsible for executing JavaScript and managing its memory. Node adds system integration around the engine rather than relying on V8 alone for I/O.

**Practical example:** Execute business logic and serialize response objects.

**Memory keywords:** Engine, execution, garbage collection

### Q4. What is libuv?

**Answer:** libuv provides cross-platform asynchronous I/O infrastructure, an event loop and a worker pool. Node uses it to coordinate many host operations.

**Practical example:** Handle concurrent filesystem and network activity.

**Memory keywords:** libuv, event loop, worker pool

### Q5. Is Node.js single-threaded?

**Answer:** JavaScript normally runs on one thread per isolate, but Node also uses runtime threads, operating-system asynchronous I/O and optional worker threads. Single-threaded JavaScript does not imply a single-threaded process.

**Practical example:** Serve many connections without one JavaScript thread per request.

**Memory keywords:** Isolate, threads, concurrency

### Q6. How does non-blocking I/O work?

**Answer:** Node starts supported I/O operations and allows JavaScript to continue while completion is coordinated by the host. Callbacks or promises deliver results later.

**Practical example:** Read a file while continuing to accept requests.

**Simple code example:**

```javascript
const text = await readFile('config.json', 'utf8');
```

**Memory keywords:** I/O, asynchronous, completion

### Q7. What is the event loop?

**Answer:** It coordinates execution of scheduled callbacks across event-loop phases. JavaScript callbacks execute on the associated thread, so long synchronous work delays other callbacks.

**Practical example:** Process incoming HTTP requests and completed reads.

**Memory keywords:** Scheduling, callbacks, responsiveness

### Q8. What are Node.js event-loop phases?

**Answer:** The main libuv phases include timers, pending callbacks, idle/prepare, poll, check and close callbacks. Some are internal; exact scheduling details depend on the runtime version and context.

**Practical example:** Understand why a timer is delayed by other work.

**Memory keywords:** Timers, poll, check

### Q9. What is the poll phase?

**Answer:** Poll retrieves or waits for I/O events and executes relevant callbacks, subject to event-loop scheduling rules. It is not a separate JavaScript worker thread.

**Practical example:** Process a completed socket read.

**Memory keywords:** I/O, callbacks, poll

### Q10. How do setImmediate and setTimeout differ?

**Answer:** setImmediate schedules a callback for the check phase; setTimeout schedules a callback after a minimum delay. Their relative order is not generally guaranteed when scheduled from top-level code.

**Practical example:** Defer work until a later event-loop iteration.

**Simple code example:**

```javascript
setImmediate(() => console.log('deferred'));
```

**Memory keywords:** Check, timer, scheduling

### Q11. What is process.nextTick?

**Answer:** It queues a callback for processing after the current operation before normal event-loop progress. Excessive recursive nextTick scheduling can starve I/O.

**Practical example:** Defer a small compatibility callback without using a timer.

**Simple code example:**

```javascript
process.nextTick(() => notifyReady());
```

**Memory keywords:** Next tick, queue, starvation

### Q12. How do promise microtasks relate to nextTick?

**Answer:** Promise reactions use the microtask queue, while nextTick has a Node-specific queue. Ordering can differ with execution context, including ES module evaluation; avoid relying on incidental order.

**Practical example:** Use await for sequencing instead of assuming timer ordering.

**Simple code example:**

```javascript
await Promise.resolve();
```

**Memory keywords:** Microtask, nextTick, context

### Q13. What are callbacks?

**Answer:** Callbacks are functions supplied for later execution. Many classic Node APIs use an error-first callback convention, although callbacks can also be synchronous.

**Practical example:** Handle a file read with a classic API.

**Simple code example:**

```javascript
fs.readFile('a.txt', (err, data) => { if (err) return handle(err); consume(data); });
```

**Memory keywords:** Callback, error-first, completion

### Q14. What are promises in Node.js?

**Answer:** Promises represent eventual success or failure and compose asynchronous operations. They do not automatically move CPU-intensive JavaScript to another thread.

**Practical example:** Combine two independent service reads.

**Simple code example:**

```javascript
const results = await Promise.all([loadA(), loadB()]);
```

**Memory keywords:** Promise, composition, asynchronous

### Q15. How does async/await work in Node.js?

**Answer:** An async function returns a promise, and await suspends its continuation until the awaited value settles. The JavaScript thread can process other scheduled work meanwhile.

**Practical example:** Load configuration before starting a server.

**Simple code example:**

```javascript
async function loadConfig() { return JSON.parse(await readFile('config.json', 'utf8')); }
```

**Memory keywords:** Async, await, continuation

### Q16. What is CommonJS?

**Answer:** CommonJS is Node's traditional module system using require and module.exports. Modules are generally loaded synchronously and cached according to resolved identity.

**Practical example:** Expose a reusable formatter in a CommonJS package.

**Simple code example:**

```javascript
module.exports = { format: n => String(n) };
```

**Memory keywords:** Require, exports, module

### Q17. What are ES modules?

**Answer:** ES modules use import and export with standardized module semantics and live bindings. Node determines module interpretation using file extensions, package configuration and supported runtime rules.

**Practical example:** Share a utility using explicit exports.

**Simple code example:**

```javascript
export const toMbps = n => n / 1e6;
```

**Memory keywords:** ESM, import, export

### Q18. How do CommonJS and ES modules differ?

**Answer:** CommonJS traditionally exposes module.exports through require, while ESM supports static imports, live bindings and top-level await. Interoperability has restrictions and varies across supported Node versions.

**Practical example:** Choose one consistent module format for a new service.

**Memory keywords:** CJS, ESM, interop

### Q19. What is module caching?

**Answer:** Loaded modules generally reuse their cached module instance within the relevant loader and resolved identity. This can preserve module-level state, so avoid assuming repeated imports create independent instances.

**Practical example:** Reuse a configured service client.

**Simple code example:**

```javascript
const client = require('./client.cjs');
```

**Memory keywords:** Cache, identity, singleton

### Q20. What is package.json?

**Answer:** It describes package metadata, dependencies, scripts and module entry configuration. Fields such as type and exports affect module interpretation and public access.

**Practical example:** Declare the module format for a service.

**Simple code example:**

```json
{ "type": "module", "scripts": { "start": "node server.js" } }
```

**Memory keywords:** Manifest, scripts, exports

### Q21. What is the purpose of a lockfile?

**Answer:** A lockfile records resolved dependency information to support repeatable installations. It should be reviewed with dependency changes and used in reproducible builds.

**Practical example:** Install locked dependencies in CI.

**Simple code example:**

```bash
npm ci
```

**Memory keywords:** Dependencies, reproducibility, CI

### Q22. How do dependencies and devDependencies differ?

**Answer:** Dependencies describe packages needed by consumers or runtime deployments; devDependencies typically support development and builds. Actual deployment packaging determines what must be installed.

**Practical example:** Keep a test runner in devDependencies.

**Simple code example:**

```bash
npm install -D jest
```

**Memory keywords:** Runtime, development, packaging

### Q23. What is process.env?

**Answer:** It exposes environment variables through the process object, generally as strings when present. Parse and validate required values instead of trusting their presence or type.

**Practical example:** Read a configured HTTP port.

**Simple code example:**

```javascript
const port = Number(process.env.PORT ?? 3000);
```

**Memory keywords:** Environment, configuration, validation

### Q24. What is EventEmitter?

**Answer:** EventEmitter provides synchronous event dispatch to registered listeners in registration order. It is useful for in-process notifications, not a distributed message broker.

**Practical example:** Notify listeners when a local ingestion task finishes.

**Simple code example:**

```javascript
const emitter = new EventEmitter(); emitter.on('done', consume); emitter.emit('done', data);
```

**Memory keywords:** Event, listener, synchronous

### Q25. How do synchronous and asynchronous APIs differ?

**Answer:** Synchronous APIs occupy the calling JavaScript thread until completion; asynchronous APIs allow other scheduled work while waiting. Synchronous startup work may be acceptable but avoid blocking hot request paths.

**Practical example:** Use asynchronous file reads during requests.

**Simple code example:**

```javascript
const data = await readFile(path);
```

**Memory keywords:** Blocking, non-blocking, latency

## Intermediate I/O, streams and process internals (Q26–50)

### Q26. What is the libuv worker pool?

**Answer:** It executes certain asynchronous operations that require background threads, including many filesystem, crypto, compression and DNS lookup tasks. It is shared within a process, so expensive tasks can contend.

**Practical example:** Investigate slow file reads during heavy password hashing.

**Memory keywords:** Thread pool, contention, I/O

### Q27. What is UV_THREADPOOL_SIZE?

**Answer:** It configures the libuv worker pool size and should be set before runtime initialization of the pool. Increasing it can help some workloads but increases resource usage and does not speed all networking operations.

**Practical example:** Benchmark a service with concurrent filesystem and crypto tasks.

**Simple code example:**

```bash
UV_THREADPOOL_SIZE=8 node server.js
```

**Memory keywords:** Pool size, capacity, measurement

### Q28. How does Node handle network sockets without a worker per connection?

**Answer:** Node commonly relies on operating-system readiness or completion mechanisms to coordinate non-blocking network I/O. JavaScript callbacks handle events when scheduled.

**Practical example:** Maintain many concurrent TCP connections.

**Memory keywords:** Socket, OS I/O, event loop

### Q29. How do dns.lookup and dns.resolve differ?

**Answer:** dns.lookup uses operating-system name resolution facilities and may consume worker-pool capacity; dns.resolve uses DNS protocol queries through Node's resolver mechanisms. Their behavior and configuration can differ.

**Practical example:** Diagnose DNS latency in outbound service calls.

**Simple code example:**

```javascript
import { lookup, resolve4 } from 'node:dns/promises';
```

**Memory keywords:** DNS, OS resolver, pool

### Q30. What is a Buffer?

**Answer:** Buffer represents bytes and extends Uint8Array. It is useful for binary data, encodings and network protocols rather than ordinary Unicode string manipulation.

**Practical example:** Decode an incoming binary payload.

**Simple code example:**

```javascript
const bytes = Buffer.from('hello', 'utf8');
```

**Memory keywords:** Bytes, encoding, binary

### Q31. How do Buffer.alloc and Buffer.allocUnsafe differ?

**Answer:** alloc initializes the buffer, while allocUnsafe may contain previously allocated memory and must be fully overwritten before exposure. Prefer alloc unless a measured need justifies the other API.

**Practical example:** Create a safe fixed-size binary buffer.

**Simple code example:**

```javascript
const buffer = Buffer.alloc(1024);
```

**Memory keywords:** Initialization, memory, safety

### Q32. How do bytes and characters differ?

**Answer:** A string's length counts UTF-16 code units, while encoded byte length depends on encoding. Use byte length when enforcing network or storage size limits.

**Practical example:** Calculate the UTF-8 size of a response body.

**Simple code example:**

```javascript
const size = Buffer.byteLength('é', 'utf8');
```

**Memory keywords:** UTF-8, bytes, encoding

### Q33. What is a readable stream?

**Answer:** It exposes a sequence of chunks that can be consumed incrementally rather than requiring the entire resource in memory. Consumption mode and error handling matter.

**Practical example:** Read a large export file.

**Simple code example:**

```javascript
const input = createReadStream('export.csv');
```

**Memory keywords:** Readable, chunks, incremental

### Q34. What is a writable stream?

**Answer:** It accepts chunks and writes them to an underlying destination. Respect the return value of write and wait for drain when necessary.

**Practical example:** Write a large export without an unbounded application buffer.

**Simple code example:**

```javascript
if (!output.write(chunk)) await once(output, 'drain');
```

**Memory keywords:** Writable, drain, flow control

### Q35. What is a duplex stream?

**Answer:** A duplex stream has readable and writable sides, which may operate independently. TCP sockets are a common example.

**Practical example:** Send and receive data over one socket.

**Simple code example:**

```javascript
socket.write('ping'); socket.on('data', consume);
```

**Memory keywords:** Duplex, socket, two-way

### Q36. What is a transform stream?

**Answer:** A transform is a duplex stream whose output is derived from its input. It supports incremental processing such as compression or parsing.

**Practical example:** Compress an export as it is transferred.

**Simple code example:**

```javascript
const gzip = createGzip();
```

**Memory keywords:** Transform, processing, compression

### Q37. What is stream backpressure?

**Answer:** Backpressure communicates that a consumer cannot keep up with a producer. Proper flow control limits buffered data and reduces memory growth.

**Practical example:** Pause production when a file writer is saturated.

**Simple code example:**

```javascript
await pipeline(input, output);
```

**Memory keywords:** Producer, consumer, drain

### Q38. What is highWaterMark?

**Answer:** It is a buffering threshold used by streams to influence when additional data should be produced or accepted. It is not a universal hard memory limit.

**Practical example:** Tune a binary stream after measuring throughput and memory.

**Simple code example:**

```javascript
createReadStream(path, { highWaterMark: 64 * 1024 });
```

**Memory keywords:** Threshold, buffering, tuning

### Q39. How do pipe and pipeline differ?

**Answer:** pipe connects streams but does not provide the same coordinated completion and error handling as pipeline. Prefer pipeline for multi-stage processing that needs reliable cleanup.

**Practical example:** Read, compress and write an export.

**Simple code example:**

```javascript
await pipeline(createReadStream(src), createGzip(), createWriteStream(dst));
```

**Memory keywords:** Pipeline, cleanup, errors

### Q40. How can async iterators consume streams?

**Answer:** Readable streams support asynchronous iteration, enabling incremental processing with await. Be deliberate about early termination and stream lifetime.

**Practical example:** Process file chunks sequentially.

**Simple code example:**

```javascript
for await (const chunk of input) { await consume(chunk); }
```

**Memory keywords:** Async iteration, chunks, lifecycle

### Q41. What are worker threads?

**Answer:** worker_threads allows JavaScript execution in separate isolates within a process. Workers suit CPU-intensive computation and can communicate through messages or supported shared memory.

**Practical example:** Aggregate a large numeric dataset without occupying the main event loop.

**Simple code example:**

```javascript
const worker = new Worker(new URL('./worker.js', import.meta.url));
```

**Memory keywords:** Worker, isolate, CPU

### Q42. How do worker threads differ from child processes?

**Answer:** Workers share a process and can use transferable or shared memory; child processes have separate process resources and stronger isolation boundaries. Both have startup and communication overhead.

**Practical example:** Choose a worker for numeric computation and a child process for a separate executable.

**Memory keywords:** Threads, process, isolation

### Q43. How do spawn and exec differ?

**Answer:** spawn starts a process and exposes its streams; exec typically runs a command through a shell and buffers output. Prefer argument arrays without a shell when handling external input.

**Practical example:** Run a trusted local executable with explicit arguments.

**Simple code example:**

```javascript
const child = spawn('node', ['task.js'], { shell: false });
```

**Memory keywords:** Spawn, exec, shell

### Q44. What does child_process.fork do?

**Answer:** It launches a separate Node process with an IPC channel for communication. It is not a Unix-style memory-cloning fork of the current JavaScript process.

**Practical example:** Run an isolated Node background job.

**Simple code example:**

```javascript
const child = fork('./job.cjs'); child.send({ type: 'start' });
```

**Memory keywords:** IPC, child process, isolation

### Q45. What is the cluster module?

**Answer:** Cluster enables multiple Node worker processes to share server listening arrangements through a primary process. In containerized systems, independent replicas and external load balancing are often simpler.

**Practical example:** Use multiple CPU cores for HTTP serving where cluster suits deployment.

**Memory keywords:** Cluster, processes, load balancing

### Q46. How should EventEmitter errors be handled?

**Answer:** An emitted error event without an appropriate listener has special failure behavior and can terminate the process if unhandled. Register error handling where an emitter's contract requires it.

**Practical example:** Handle a local stream or connection error.

**Simple code example:**

```javascript
emitter.on('error', error => report(error));
```

**Memory keywords:** Error event, listener, failure

### Q47. What is the difference between on and once?

**Answer:** on registers a listener for repeated events, while once removes its listener after the first matching event. Explicit cleanup may still be needed if the event never occurs.

**Practical example:** Wait for a one-time readiness notification.

**Simple code example:**

```javascript
emitter.once('ready', initialize);
```

**Memory keywords:** Listener, once, lifecycle

### Q48. How does AbortController support Node operations?

**Answer:** It provides a cancellation signal that supported APIs can observe. Cancellation is cooperative and does not automatically reverse completed external effects.

**Practical example:** Cancel an obsolete outbound request.

**Simple code example:**

```javascript
const c = new AbortController(); fetch(url, { signal: c.signal }).catch(handle); c.abort();
```

**Memory keywords:** Signal, cancellation, fetch

### Q49. What is AsyncLocalStorage?

**Answer:** It carries contextual values across supported asynchronous execution chains. It is useful for correlation IDs, but does not replace explicit authorization or safe handling of shared mutable data.

**Practical example:** Attach a request ID to nested logs.

**Simple code example:**

```javascript
storage.run({ requestId }, () => handleRequest());
```

**Memory keywords:** Context propagation, async, tracing

### Q50. What is graceful shutdown?

**Answer:** Stop accepting new work, drain or cancel existing work within a deadline, close dependencies and allow the process to exit. Design shutdown according to the deployment platform's termination policy.

**Practical example:** Finish active requests during a rolling deployment.

**Simple code example:**

```javascript
process.once('SIGTERM', () => server.close()); // also drain dependencies with a deadline
```

**Memory keywords:** Signal, drain, lifecycle

## Senior performance, security and troubleshooting (Q51–75)

### Q51. How does Node manage JavaScript memory?

**Answer:** V8 manages JavaScript allocations and garbage collection, while Node can also use external memory such as buffers and native resources. Monitor more than heap usage when diagnosing memory growth.

**Practical example:** Distinguish retained JavaScript objects from binary buffer usage.

**Simple code example:**

```javascript
console.log(process.memoryUsage());
```

**Memory keywords:** Heap, external memory, GC

### Q52. What is the difference between RSS and heapUsed?

**Answer:** RSS measures resident process memory, including more than the JavaScript heap. heapUsed measures used V8 heap memory; external and arrayBuffers provide additional indicators.

**Practical example:** Investigate a container whose memory grows while heapUsed remains stable.

**Simple code example:**

```javascript
const { rss, heapUsed, external } = process.memoryUsage();
```

**Memory keywords:** RSS, heap, external

### Q53. What causes memory leaks in Node.js?

**Answer:** Unwanted reachable objects, retained listeners, unbounded caches, timers or native resources can accumulate. A leak is best established by comparing memory behavior under representative repeated workloads.

**Practical example:** Find a growing request-context registry that is never cleaned up.

**Memory keywords:** Reachability, retention, cleanup

### Q54. How do you diagnose a Node memory leak?

**Answer:** Track memory over time, compare heap snapshots where safe and inspect retaining paths. Snapshot generation can pause execution and consume significant memory, so avoid casually collecting it on a stressed production instance.

**Practical example:** Capture a controlled reproduction on an isolated replica.

**Memory keywords:** Heap snapshot, retaining path, baseline

### Q55. What is a heap limit?

**Answer:** V8 applies limits to managed heap regions, influenced by runtime settings and available resources. Raising a heap limit does not resolve native-memory pressure or underlying retention bugs.

**Practical example:** Tune a batch job only after measuring its memory needs.

**Simple code example:**

```bash
node --max-old-space-size=2048 app.js
```

**Memory keywords:** V8, old space, memory budget

### Q56. How do garbage collection pauses affect latency?

**Answer:** Collection can interrupt or compete with application work, even when parts of the collector run concurrently. High allocation rates and retained memory can increase latency variability.

**Practical example:** Investigate response-time spikes alongside allocation patterns.

**Memory keywords:** GC, allocation, tail latency

### Q57. How do you measure event-loop delay?

**Answer:** Use Node performance hooks to observe delay distributions over a representative interval. Combine them with CPU and request timing to understand whether callbacks are being delayed.

**Practical example:** Detect main-thread stalls during data transformations.

**Simple code example:**

```javascript
const h = monitorEventLoopDelay({ resolution: 20 }); h.enable(); // h.percentile(99) reports nanoseconds
```

**Memory keywords:** Delay, percentile, perf_hooks

### Q58. What is eventLoopUtilization?

**Answer:** It estimates time the event loop is active relative to idle time over a measurement interval. It is not identical to overall process CPU utilization.

**Practical example:** Separate a busy event loop from other process-level CPU activity.

**Simple code example:**

```javascript
const snapshot = performance.eventLoopUtilization();
```

**Memory keywords:** Utilization, activity, measurement

### Q59. How do you profile CPU-intensive Node code?

**Answer:** Collect a representative CPU profile, inspect hot call stacks and validate improvements with equivalent workloads. Profiling overhead and production impact must be considered.

**Practical example:** Find a costly JSON transformation in a metrics API.

**Simple code example:**

```bash
node --cpu-prof app.js
```

**Memory keywords:** CPU profile, hot path, measurement

### Q60. Why can JSON parsing and serialization block Node?

**Answer:** JSON.parse and JSON.stringify execute synchronously and their cost grows with input size and shape. Limit payloads and consider incremental processing or worker offloading when justified.

**Practical example:** Avoid serializing millions of raw records in one response.

**Simple code example:**

```javascript
const payload = JSON.stringify(summary);
```

**Memory keywords:** Serialization, synchronous, payload size

### Q61. How should CPU-heavy computations be handled?

**Answer:** Prefer efficient algorithms and smaller inputs first, then use a bounded worker pool or an external compute service when needed. Creating a worker per request may add excessive overhead.

**Practical example:** Offload a large histogram calculation while serving other requests.

**Memory keywords:** CPU, worker pool, offload

### Q62. How should unhandled promise rejections be managed?

**Answer:** Handle expected failures at operation boundaries and establish a process-level failure policy for unexpected unhandled rejections. Runtime flags and versions can affect default behavior; do not silently continue after serious failures.

**Practical example:** Ensure every background task has a rejection handler.

**Simple code example:**

```javascript
void runJob().catch(reportFailure);
```

**Memory keywords:** Rejection, failure policy, boundary

### Q63. How should uncaught exceptions be treated?

**Answer:** An uncaught exception can leave application state inconsistent. Perform only appropriate synchronous emergency reporting or cleanup and allow a supervisor to restart the process rather than resuming ordinary service.

**Practical example:** Record a fatal error before an orchestrator replaces the instance.

**Memory keywords:** Fatal error, restart, supervisor

### Q64. What is an HTTP request timeout?

**Answer:** It bounds waiting for a request or a defined phase of communication. Node exposes several distinct timeout settings, so clarify whether the limit covers headers, request receipt, socket inactivity or an overall operation.

**Practical example:** Protect a server from indefinitely slow clients.

**Simple code example:**

```javascript
server.requestTimeout = 30000; server.headersTimeout = 10000;
```

**Memory keywords:** Timeout, headers, lifecycle

### Q65. How should outbound request deadlines be enforced?

**Answer:** Apply explicit deadlines or cancellation signals and propagate them through downstream work. Separate overall request budgets from per-attempt timeouts.

**Practical example:** Limit a dependency call to a few seconds.

**Simple code example:**

```javascript
const response = await fetch(url, { signal: AbortSignal.timeout(3000) });
```

**Memory keywords:** Deadline, cancellation, outbound

### Q66. What is connection pooling?

**Answer:** A pool reuses a bounded set of connections to reduce setup overhead and control concurrency against dependencies. Pool sizes should reflect service capacity and replica counts.

**Practical example:** Reuse database connections across requests.

**Memory keywords:** Pool, reuse, capacity

### Q67. How do HTTP keep-alive and connection reuse help?

**Answer:** Reusing connections can reduce TCP and TLS setup costs. Actual behavior depends on the HTTP client, agent and protocol; configure suitable limits and idle lifetimes.

**Practical example:** Reduce repeated handshake latency for an internal service.

**Simple code example:**

```javascript
const agent = new https.Agent({ keepAlive: true, maxSockets: 50 });
```

**Memory keywords:** Keep-alive, connection, TLS

### Q68. How should database pool saturation be diagnosed?

**Answer:** Measure connection acquisition time, active and queued requests, query duration and database capacity. Increasing pool size can worsen overload rather than fix slow queries.

**Practical example:** Investigate requests waiting for connections while the database is already CPU-bound.

**Memory keywords:** Pool wait, query latency, saturation

### Q69. How should Node APIs limit request body size?

**Answer:** Enforce size limits at appropriate HTTP parsing or proxy boundaries and validate content before expensive processing. Do not rely on Content-Length alone because requests may be streamed.

**Practical example:** Reject oversized uploads before allocating unbounded buffers.

**Memory keywords:** Body limit, streaming, resource protection

### Q70. What is command injection in Node.js?

**Answer:** Command injection occurs when untrusted data alters an executed shell command. Avoid shell interpolation; use fixed executables, argument arrays and validation where external processes are necessary.

**Practical example:** Pass a validated filename as a separate argument rather than constructing a shell string.

**Simple code example:**

```javascript
spawn('tool', [validatedFilename], { shell: false });
```

**Memory keywords:** Injection, argument array, validation

### Q71. How can path traversal be prevented?

**Answer:** Resolve or constrain untrusted file references to an approved directory, account for symlinks and validate permissions. Simple string-prefix checks alone are not a robust boundary.

**Practical example:** Serve only files referenced by authorized application IDs.

**Memory keywords:** Path validation, symlink, authorization

### Q72. How should secrets be managed in Node services?

**Answer:** Use approved secret injection or secret-management mechanisms and avoid exposing credentials in logs, source control or client bundles. Validate required configuration and rotate credentials appropriately.

**Practical example:** Read a database secret supplied by the deployment environment.

**Simple code example:**

```javascript
const secret = process.env.DB_PASSWORD; if (!secret) throw Error('Missing database configuration');
```

**Memory keywords:** Secrets, rotation, redaction

### Q73. How should dependency security be handled?

**Answer:** Review dependency provenance, use lockfiles, run vulnerability checks and apply supported updates. Audit output needs triage based on exploitability and deployment context.

**Practical example:** Investigate a vulnerable transitive package before selecting an upgrade.

**Simple code example:**

```bash
npm audit
```

**Memory keywords:** Supply chain, lockfile, triage

### Q74. How should Node services be load-tested?

**Answer:** Use representative request distributions, payload sizes and concurrency, then measure throughput, tail latency, errors and resource saturation. Include slow dependencies and warm-up behavior.

**Practical example:** Compare API behavior before and after introducing bounded concurrency.

**Memory keywords:** Load test, p99, saturation

### Q75. How should Node applications be tested?

**Answer:** Combine pure-function unit tests, integration tests with realistic dependency behavior and targeted end-to-end tests. Control asynchronous timing and clean up servers, sockets and test resources.

**Practical example:** Verify a service rejects an invalid input and handles dependency failures.

**Simple code example:**

```javascript
import { test } from 'node:test'; import assert from 'node:assert/strict'; test('sum', () => assert.equal(1 + 2, 3));
```

**Memory keywords:** Unit, integration, cleanup

## Architect-level distributed systems and deployment (Q76–100)

### Q76. How should an enterprise Node application be structured?

**Answer:** Separate transport handlers, domain logic, data access and infrastructure concerns with explicit dependencies. Organize by cohesive features rather than creating a single shared layer for every business rule.

**Practical example:** Keep metrics queries independent of HTTP response formatting.

**Memory keywords:** Domain, transport, boundaries

### Q77. What is dependency injection in Node.js?

**Answer:** Pass required collaborators explicitly to services rather than constructing every dependency internally. This improves testability and allows configuration to vary by deployment.

**Practical example:** Inject a database repository into a report service.

**Simple code example:**

```javascript
const makeReportService = repo => ({ load: id => repo.find(id) });
```

**Memory keywords:** Injection, dependency, testability

### Q78. When should a modular monolith be preferred over microservices?

**Answer:** A modular monolith can preserve clear ownership while avoiding distributed operational complexity. Split services when independent scaling, deployment or isolation provides a measurable benefit.

**Practical example:** Keep related configuration features in one deployment initially.

**Memory keywords:** Monolith, boundaries, trade-offs

### Q79. How should microservice boundaries be selected?

**Answer:** Define boundaries around business capabilities, ownership and data consistency requirements. Avoid splitting solely by technical layers, which often creates excessive network coupling.

**Practical example:** Separate independent ingestion and reporting capabilities when their workloads justify it.

**Memory keywords:** Domain, ownership, coupling

### Q80. How should inter-service communication be selected?

**Answer:** Synchronous calls suit immediate responses, while messaging suits decoupled work and eventual processing. Consider latency, reliability, ordering and failure semantics.

**Practical example:** Use a queue for export jobs and an HTTP call for a small configuration lookup.

**Memory keywords:** Sync, async, messaging

### Q81. What is bounded concurrency in a Node service?

**Answer:** It limits the number of operations in flight according to dependency capacity. Unrestricted Promise.all can overwhelm connection pools or increase memory pressure.

**Practical example:** Process a large set of device requests in small batches.

**Simple code example:**

```javascript
for (let i = 0; i < ids.length; i += 10) await Promise.all(ids.slice(i, i + 10).map(load));
```

**Memory keywords:** Concurrency, limit, capacity

### Q82. How should overload be handled?

**Answer:** Use bounded queues, admission control, timeouts and meaningful rejection responses rather than accepting unlimited work. Preserve resources for healthy requests and monitor saturation.

**Practical example:** Reject excessive export requests when the processing queue is full.

**Memory keywords:** Load shedding, queue, saturation

### Q83. What is a circuit breaker?

**Answer:** It temporarily stops calling a dependency after a defined failure pattern and later permits controlled recovery attempts. It complements timeouts and retries rather than replacing them.

**Practical example:** Avoid repeatedly calling an unavailable analytics service.

**Memory keywords:** Open, half-open, resilience

### Q84. How should retries be designed for distributed Node services?

**Answer:** Retry eligible transient failures using bounded attempts, exponential backoff, jitter and an overall deadline. Consider operation idempotency and avoid multiplying retries across every service layer.

**Practical example:** Retry a safe data read without amplifying a dependency outage.

**Simple code example:**

```javascript
const delay = Math.min(1000 * 2 ** attempt, 10000) * (0.5 + Math.random());
```

**Memory keywords:** Retry budget, jitter, idempotency

### Q85. What is idempotency?

**Answer:** An idempotent operation can be repeated without producing unintended additional effects beyond its intended result. For writes, a durable idempotency mechanism may be necessary across retries and replicas.

**Practical example:** Prevent duplicate report jobs after a client retries submission.

**Memory keywords:** Idempotency key, duplicate, durability

### Q86. How should distributed transactions be handled?

**Answer:** When multiple services own separate data, consider sagas, compensation and explicit consistency guarantees rather than assuming a local database transaction covers every service.

**Practical example:** Compensate a failed multi-stage provisioning workflow.

**Memory keywords:** Saga, compensation, consistency

### Q87. What is the transactional outbox pattern?

**Answer:** Write a business change and an outbox record in the same database transaction, then publish the outbox event asynchronously. Consumers still need appropriate deduplication because delivery can repeat.

**Practical example:** Publish a device-created event reliably after committing the device record.

**Memory keywords:** Outbox, atomic write, delivery

### Q88. How should queue consumers handle duplicate messages?

**Answer:** Use stable message IDs or business operation keys, durable deduplication where required and idempotent handlers. Acknowledge only according to the broker's delivery contract and processing guarantees.

**Practical example:** Prevent duplicate aggregation updates when a message is redelivered.

**Memory keywords:** Deduplication, acknowledgment, delivery

### Q89. How should dead-letter handling work?

**Answer:** Define bounded retry policies and route messages that cannot be processed to an appropriate quarantine or dead-letter mechanism. Include safe diagnostic context and controlled replay procedures.

**Practical example:** Investigate malformed telemetry without blocking all ingestion.

**Memory keywords:** Dead letter, retry, replay

### Q90. How should streaming ingestion be designed?

**Answer:** Control producer and consumer rates, bound buffering, preserve required ordering and define recovery for failures. Separate raw ingestion from expensive analytics where appropriate.

**Practical example:** Consume batches of network records and write them to an analytical store.

**Memory keywords:** Backpressure, batching, recovery

### Q91. How should caching be designed across Node replicas?

**Answer:** Choose local caches for replica-specific reuse or a shared cache when cross-replica coordination is required. Define TTL, invalidation, tenant scope and behavior during cache outages.

**Practical example:** Cache expensive reference-data lookups while retaining an authoritative source.

**Memory keywords:** Cache, TTL, consistency

### Q92. What is a cache stampede?

**Answer:** Many consumers simultaneously request an expired or missing popular key, causing a burst of origin work. Mitigate with coalescing, staggered expiration and carefully designed stale-serving policies.

**Practical example:** Prevent hundreds of identical report requests from hitting the database at once.

**Memory keywords:** Stampede, coalescing, expiration

### Q93. How should stateless Node services scale horizontally?

**Answer:** Keep durable or shared session state outside individual replicas where appropriate, use load balancing and ensure each replica can handle its assigned requests. Consider per-replica connection and memory budgets.

**Practical example:** Scale an analytics API without tying users to a specific process.

**Memory keywords:** Stateless, replicas, load balance

### Q94. How should Kubernetes probes be designed for Node services?

**Answer:** Readiness indicates whether traffic should be sent, liveness checks whether restart is appropriate, and startup probes can protect slow initialization. Avoid coupling liveness to every transient downstream dependency.

**Practical example:** Remove a draining instance from service without repeatedly restarting healthy replicas.

**Memory keywords:** Readiness, liveness, startup

### Q95. How should CPU and memory limits influence Node deployment?

**Answer:** Choose limits using measured workload behavior and allow headroom for managed heap, buffers and native memory. CPU throttling and memory pressure can affect latency and termination behavior.

**Practical example:** Size a container for realistic concurrent API responses.

**Memory keywords:** Container limits, throttling, memory headroom

### Q96. How should structured logging be designed?

**Answer:** Emit consistent machine-readable fields, severity, timestamps and correlation identifiers. Redact sensitive values and avoid expensive logging on hot paths without a clear diagnostic purpose.

**Practical example:** Correlate a slow query with its request ID.

**Simple code example:**

```javascript
logger.info({ requestId, operation: 'loadMetrics', durationMs });
```

**Memory keywords:** Structured logs, correlation, redaction

### Q97. How should distributed tracing be integrated?

**Answer:** Propagate trace context across service boundaries and instrument significant operations with spans. Sampling and privacy controls keep instrumentation useful and bounded.

**Practical example:** Trace a dashboard request through API, cache and database.

**Memory keywords:** Trace context, spans, sampling

### Q98. What metrics should a production Node service expose?

**Answer:** Monitor request rates, latency distributions, errors, saturation, event-loop delay, memory and important dependency behavior. Choose actionable service-level indicators rather than collecting every metric indiscriminately.

**Practical example:** Alert on sustained tail latency and elevated request failures.

**Memory keywords:** RED, saturation, SLI

### Q99. How should rolling deployments remain compatible?

**Answer:** Use backward-compatible contracts and staged schema changes where old and new versions coexist. Combine readiness, graceful shutdown, monitoring and rollback plans.

**Practical example:** Deploy a new response field without breaking older consumers.

**Memory keywords:** Compatibility, rollout, rollback

### Q100. How would you architect a high-volume Node analytics API?

**Answer:** I would use bounded request and data sizes, asynchronous I/O, pooled connections, efficient analytical queries, and clear cache ownership. I would isolate expensive computation, enforce tenant authorization and deadlines, and measure latency, throughput and resource saturation.

**Practical example:** Return aggregated time-series results with cancellation and independent failure handling for dashboard widgets.

**Memory keywords:** Architecture, scalability, reliability


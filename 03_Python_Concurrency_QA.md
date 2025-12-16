# Python Concurrency (Threading, Multiprocessing, Async) - 100 Essential Interview Questions & Answers

## Table of Contents
1. [Fundamentals (Q1-Q20)](#fundamentals)
2. [Threading (Q21-Q40)](#threading)
3. [Multiprocessing (Q41-Q60)](#multiprocessing)
4. [Async/Await (Q61-Q80)](#async-await)
5. [Production & Best Practices (Q81-Q100)](#production-best-practices)

---

## Fundamentals

### Q1: What is concurrency vs parallelism?
**A:** 
- **Concurrency**: Multiple tasks making progress by switching between them (appearing simultaneous). Can run on single core.
- **Parallelism**: Multiple tasks executing truly simultaneously on multiple cores.

Example: Concurrency = juggling (one person, multiple balls), Parallelism = multiple jugglers

### Q2: What is the Global Interpreter Lock (GIL)?
**A:** The GIL is a mutex in CPython that allows only one thread to execute Python bytecode at a time. Impact:
- **Threading**: Can't achieve true parallelism for CPU-bound tasks
- **Multiprocessing**: Bypasses GIL (separate processes)
- **Async**: Single-threaded, so GIL not an issue
- **I/O operations**: Release GIL, so threading still useful

### Q3: When should you use threading vs multiprocessing vs async?
**A:** 
**Threading**: I/O-bound tasks (network requests, file operations) with shared memory needs
**Multiprocessing**: CPU-bound tasks (data processing, calculations) needing true parallelism
**Async**: I/O-bound tasks with many concurrent operations, single-threaded efficiency

### Q4: What is I/O-bound vs CPU-bound?
**A:** 
**I/O-bound**: Program waits for input/output (network, disk, database)
- Bottleneck: Waiting for external resources
- Solution: Async or threading

**CPU-bound**: Program performs intensive calculations
- Bottleneck: CPU processing power
- Solution: Multiprocessing

### Q5: What is a thread?
**A:** A thread is the smallest unit of execution within a process. Properties:
- Shares memory with other threads in same process
- Lighter weight than processes
- Subject to GIL in Python
- Can switch context quickly
- Good for I/O-bound tasks

### Q6: What is a process?
**A:** An independent execution unit with its own memory space. Properties:
- Separate memory from other processes
- Heavier than threads (more overhead)
- Bypasses GIL
- True parallelism on multiple cores
- Good for CPU-bound tasks

### Q7: What is the difference between synchronous and asynchronous execution?
**A:** 
**Synchronous**: Executes one operation at a time, waits for completion before next
```python
result1 = slow_operation1()  # Waits
result2 = slow_operation2()  # Waits
```

**Asynchronous**: Starts operations without waiting, handles results when ready
```python
await asyncio.gather(
    slow_operation1(),  # Doesn't wait
    slow_operation2()   # Runs concurrently
)
```

### Q8: What is blocking vs non-blocking?
**A:** 
**Blocking**: Function call waits until operation completes (freezes execution)
**Non-blocking**: Function returns immediately, operation continues in background

Example: `requests.get()` (blocking) vs `aiohttp` (non-blocking)

### Q9: What is a race condition?
**A:** When multiple threads/processes access shared data and outcome depends on timing. Example:
```python
# Both threads read count=0, increment to 1, write 1
# Expected: 2, Actual: 1 (race condition!)
count = 0
def increment():
    global count
    count += 1
```
Solution: Locks, thread-safe data structures

### Q10: What is a deadlock?
**A:** When two or more threads wait for each other indefinitely. Example:
```python
# Thread 1: lock_a.acquire() → waits for lock_b
# Thread 2: lock_b.acquire() → waits for lock_a
# Both stuck forever!
```
Prevention: Lock ordering, timeouts, deadlock detection

### Q11: What is thread safety?
**A:** Code that can be safely executed by multiple threads simultaneously without race conditions. Achieved via:
- Locks (mutex)
- Thread-safe data structures (Queue)
- Immutable data
- Thread-local storage
- Atomic operations

### Q12: What is context switching?
**A:** OS switching from one thread/process to another. Involves:
- Saving current state
- Loading new state
- Overhead cost

Too many context switches = performance degradation. Async reduces this.

### Q13: What is a coroutine?
**A:** A function that can pause execution and resume later, yielding control to event loop. Defined with `async def`:
```python
async def my_coroutine():
    await some_async_operation()
    return result
```
Foundation of async/await in Python.

### Q14: What is an event loop?
**A:** Core of async programming that:
- Schedules and runs async tasks
- Handles I/O operations
- Manages callbacks
- Coordinates coroutines

Python: `asyncio.get_event_loop()` or `asyncio.run()`

### Q15: What is cooperative vs preemptive multitasking?
**A:** 
**Preemptive** (threading/multiprocessing): OS decides when to switch tasks
**Cooperative** (async): Tasks explicitly yield control with `await`

Async is cooperative - tasks must cooperate by awaiting.

### Q16: What are daemon threads/processes?
**A:** Background threads/processes that don't prevent program exit:
```python
thread = threading.Thread(target=worker, daemon=True)
```
- Exit when main program exits
- Don't block shutdown
- Useful for monitoring, cleanup tasks

### Q17: What is thread pool vs process pool?
**A:** Collection of pre-created workers ready to execute tasks:
- **Thread pool**: `concurrent.futures.ThreadPoolExecutor`
- **Process pool**: `concurrent.futures.ProcessPoolExecutor`

Benefits: Reuse workers (avoid creation overhead), limit concurrency, easy task management

### Q18: What is asyncio in Python?
**A:** Python's built-in library for asynchronous programming:
- Event loop implementation
- Coroutine support
- Async I/O primitives (streams, subprocesses)
- Synchronization primitives (locks, semaphores)
- Task management

Foundation for async ecosystem (aiohttp, asyncpg, etc.)

### Q19: What is concurrent.futures?
**A:** High-level interface for threading and multiprocessing:
```python
with ThreadPoolExecutor() as executor:
    future = executor.submit(function, arg)
    result = future.result()
```
Provides: Executors, Futures, easy parallelization with `map()`

### Q20: What is the overhead of threading vs multiprocessing?
**A:** 
**Threading**: Low overhead (shared memory, quick context switch)
**Multiprocessing**: High overhead (separate memory, IPC, process creation ~100ms)

Use threading unless you need true parallelism for CPU-bound work.

---

## Threading

### Q21: How do you create a thread in Python?
**A:** 
```python
import threading

# Method 1: Function
def worker():
    print("Working")

thread = threading.Thread(target=worker)
thread.start()
thread.join()  # Wait for completion

# Method 2: Subclass
class WorkerThread(threading.Thread):
    def run(self):
        print("Working")

thread = WorkerThread()
thread.start()
```

### Q22: What does thread.join() do?
**A:** Blocks calling thread until the target thread completes:
```python
thread.start()
# Do other work
thread.join()  # Wait here until thread finishes
print("Thread completed")
```
Optional timeout: `thread.join(timeout=5.0)`

### Q23: How do you pass arguments to a thread?
**A:** 
```python
def worker(name, count):
    print(f"{name}: {count}")

thread = threading.Thread(
    target=worker,
    args=("Worker1",),      # Positional args (tuple)
    kwargs={"count": 10}    # Keyword args (dict)
)
thread.start()
```

### Q24: What is threading.Lock and how to use it?
**A:** Mutex for protecting shared resources:
```python
lock = threading.Lock()
shared_data = []

def safe_append(item):
    with lock:  # or lock.acquire() ... lock.release()
        shared_data.append(item)
    # Lock automatically released
```
Only one thread can hold lock at a time.

### Q25: What is RLock (Reentrant Lock)?
**A:** Lock that can be acquired multiple times by same thread:
```python
rlock = threading.RLock()

def recursive_function():
    with rlock:
        # Can acquire again without deadlock
        with rlock:
            print("Nested locking OK")
```
Use when: Recursive functions, methods calling other methods with same lock.

### Q26: What is threading.Semaphore?
**A:** Limits number of concurrent accesses:
```python
semaphore = threading.Semaphore(3)  # Max 3 threads

def limited_resource():
    with semaphore:
        # Only 3 threads can be here simultaneously
        access_resource()
```
Use for: Connection pools, rate limiting

### Q27: What is threading.Event?
**A:** Simple signaling mechanism between threads:
```python
event = threading.Event()

# Thread 1: Wait for signal
event.wait()  # Blocks until set
print("Signal received!")

# Thread 2: Send signal
event.set()  # Unblocks all waiting threads
event.clear()  # Reset for reuse
```

### Q28: What is threading.Condition?
**A:** Combines lock with ability to wait for condition:
```python
condition = threading.Condition()

# Producer
with condition:
    produce_item()
    condition.notify()  # Wake up one waiting thread

# Consumer
with condition:
    condition.wait()  # Release lock and wait
    consume_item()
```
Classic producer-consumer pattern.

### Q29: What is queue.Queue and why is it thread-safe?
**A:** Thread-safe FIFO queue with internal locking:
```python
from queue import Queue

q = Queue()

# Producer thread
q.put(item)

# Consumer thread
item = q.get()
q.task_done()  # Signal processing complete

q.join()  # Wait until all tasks done
```
Eliminates need for manual locking.

### Q30: What is threading.local()?
**A:** Thread-local storage - data specific to each thread:
```python
thread_local = threading.local()

def worker():
    thread_local.value = threading.current_thread().name
    print(thread_local.value)  # Each thread sees own value

# Thread 1 sees "Thread-1", Thread 2 sees "Thread-2"
```

### Q31: How do you handle exceptions in threads?
**A:** 
```python
import sys

def worker():
    try:
        risky_operation()
    except Exception as e:
        print(f"Thread error: {e}", file=sys.stderr)
        # Can't propagate to main thread directly

# Alternative: Use concurrent.futures
with ThreadPoolExecutor() as executor:
    future = executor.submit(worker)
    try:
        result = future.result()  # Raises exception if worker failed
    except Exception as e:
        print(f"Caught: {e}")
```

### Q32: What is thread starvation?
**A:** When thread can't get resources (CPU, lock) because other threads monopolize them. Solutions:
- Fair locks
- Priority scheduling
- Timeouts on lock acquisition
- Limit work per thread

### Q33: How do you properly shutdown threads?
**A:** 
```python
import threading

class Worker:
    def __init__(self):
        self.shutdown_flag = threading.Event()
    
    def run(self):
        while not self.shutdown_flag.is_set():
            do_work()
            time.sleep(1)
    
    def stop(self):
        self.shutdown_flag.set()

worker = Worker()
thread = threading.Thread(target=worker.run)
thread.start()

# Graceful shutdown
worker.stop()
thread.join(timeout=5)
```

### Q34: What is a thread pool and when to use it?
**A:** Pre-created collection of threads:
```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=5) as executor:
    # Submit individual tasks
    future = executor.submit(function, arg)
    
    # Map over multiple inputs
    results = executor.map(function, inputs)
```
Use when: Many short tasks, want to limit concurrency

### Q35: What is the difference between map() and submit() in ThreadPoolExecutor?
**A:** 
**map()**: Process iterable, returns results in order, blocks until all complete
```python
results = executor.map(func, [1, 2, 3])
```

**submit()**: Submit individual task, returns Future immediately, non-blocking
```python
future = executor.submit(func, 1)
result = future.result()  # Wait for this one
```

### Q36: How do you return values from threads?
**A:** 
```python
# Method 1: Queue
result_queue = Queue()

def worker():
    result = compute()
    result_queue.put(result)

# Method 2: concurrent.futures
with ThreadPoolExecutor() as executor:
    future = executor.submit(compute)
    result = future.result()

# Method 3: Shared object with lock
class ResultHolder:
    def __init__(self):
        self.result = None
        self.lock = threading.Lock()
```

### Q37: What is ThreadPoolExecutor max_workers optimization?
**A:** Choose based on workload:
- **I/O-bound**: `max_workers = 5-10x CPU cores` (threads mostly wait)
- **CPU-bound**: Don't use threads (GIL), use multiprocessing instead
- **Testing**: Start with `os.cpu_count()` and benchmark

Too many workers = context switching overhead

### Q38: What are thread priorities in Python?
**A:** Python threads don't directly support priorities (OS-dependent). Workarounds:
- Use process priorities (affects all threads)
- Design task prioritization at application level
- Use multiple queues (high-priority, low-priority)
- Manual scheduling with event loop

### Q39: What is a barrier in threading?
**A:** Synchronization point where threads wait for each other:
```python
barrier = threading.Barrier(3)  # Wait for 3 threads

def worker():
    do_phase1()
    barrier.wait()  # All threads must reach here
    do_phase2()     # Then all proceed together
```
Use for: Phased algorithms, synchronization points

### Q40: How do you debug threading issues?
**A:** Techniques:
- **Logging**: Thread-safe logging with thread names
- **threading.current_thread()**: Identify which thread
- **Deadlock detection**: timeout on lock acquisition
- **Race condition**: Add assertions, use thread sanitizers
- **Profiling**: `threading.enumerate()` shows all threads
- **Tools**: `py-spy`, `threading.stack_size()`

---

## Multiprocessing

### Q41: How do you create a process in Python?
**A:** 
```python
from multiprocessing import Process

def worker(name):
    print(f"Process {name}")

process = Process(target=worker, args=("Worker1",))
process.start()
process.join()  # Wait for completion

# Check if still running
if process.is_alive():
    print("Still running")
```

### Q42: What is multiprocessing.Pool?
**A:** Pool of worker processes for parallel execution:
```python
from multiprocessing import Pool

def square(x):
    return x * x

with Pool(processes=4) as pool:
    results = pool.map(square, [1, 2, 3, 4, 5])
    # [1, 4, 9, 16, 25]
```
Automatically distributes work across processes.

### Q43: What is the difference between Process and Pool?
**A:** 
**Process**: Manual control, one task per process
```python
p = Process(target=func, args=(arg,))
```

**Pool**: Automatic work distribution, reuses processes
```python
with Pool() as pool:
    pool.map(func, many_args)
```
Pool is higher-level, easier for many tasks.

### Q44: How do you share data between processes?
**A:** Processes don't share memory by default. Options:
```python
# 1. Queue (thread/process-safe)
from multiprocessing import Queue
q = Queue()
q.put(item)

# 2. Pipe (bidirectional communication)
from multiprocessing import Pipe
parent_conn, child_conn = Pipe()
parent_conn.send(data)

# 3. Shared memory
from multiprocessing import Value, Array
counter = Value('i', 0)  # Shared integer
arr = Array('d', [1.0, 2.0, 3.0])  # Shared array

# 4. Manager (shared objects)
from multiprocessing import Manager
manager = Manager()
shared_dict = manager.dict()
shared_list = manager.list()
```

### Q45: What is multiprocessing.Manager?
**A:** Server process managing shared objects:
```python
from multiprocessing import Manager

with Manager() as manager:
    shared_dict = manager.dict()
    shared_list = manager.list()
    shared_lock = manager.Lock()
    
    # Pass to processes
    process = Process(target=worker, args=(shared_dict,))
```
Slower than direct shared memory but supports complex types.

### Q46: What is multiprocessing.Value and Array?
**A:** Shared memory for simple types:
```python
from multiprocessing import Value, Array, Process

def worker(counter, arr):
    with counter.get_lock():
        counter.value += 1
    arr[0] += 1

counter = Value('i', 0)  # 'i' = integer
arr = Array('d', [0.0, 0.0])  # 'd' = double

p = Process(target=worker, args=(counter, arr))
p.start()
p.join()

print(counter.value, arr[:])
```

### Q47: How do you handle process pools efficiently?
**A:** 
```python
from multiprocessing import Pool

# Context manager (automatic cleanup)
with Pool(processes=4) as pool:
    # Map: blocks until all complete
    results = pool.map(func, data)
    
    # imap: yields results as they complete
    for result in pool.imap_unordered(func, data):
        process(result)
    
    # apply_async: non-blocking
    async_result = pool.apply_async(func, (arg,))
    result = async_result.get(timeout=5)

# Pool automatically closed and joined
```

### Q48: What is the difference between map(), imap(), and imap_unordered()?
**A:** 
**map()**: Blocks until all complete, returns list
**imap()**: Returns iterator, yields results as ready (ordered)
**imap_unordered()**: Returns iterator, yields fastest first (unordered)

Use imap/imap_unordered for large datasets to save memory.

### Q49: How do you limit CPU usage in multiprocessing?
**A:** 
```python
import os
from multiprocessing import Pool

# Limit to 50% of cores
max_processes = max(1, os.cpu_count() // 2)

with Pool(processes=max_processes) as pool:
    pool.map(func, data)

# Or use ProcessPoolExecutor with max_workers
from concurrent.futures import ProcessPoolExecutor

with ProcessPoolExecutor(max_workers=max_processes) as executor:
    executor.map(func, data)
```

### Q50: What are pickle limitations in multiprocessing?
**A:** Data passed between processes must be picklable:
**Can't pickle**:
- Lambda functions
- Local functions
- Open file handles
- Database connections
- Some objects with `__dict__`

**Solutions**:
- Define functions at module level
- Use `dill` library (extends pickle)
- Pass simple data types
- Recreate connections in each process

### Q51: How do you handle exceptions in multiprocessing?
**A:** 
```python
from multiprocessing import Pool

def worker(x):
    if x < 0:
        raise ValueError("Negative value")
    return x * 2

with Pool() as pool:
    try:
        # Exceptions raised in result()
        results = pool.map(worker, [1, -2, 3])
    except Exception as e:
        print(f"Error: {e}")

# With apply_async
result = pool.apply_async(worker, (-1,))
try:
    value = result.get()
except ValueError as e:
    print(f"Worker failed: {e}")
```

### Q52: What is multiprocessing.Lock?
**A:** Process-safe lock for synchronization:
```python
from multiprocessing import Process, Lock, Value

def increment(counter, lock):
    for _ in range(1000):
        with lock:
            counter.value += 1

lock = Lock()
counter = Value('i', 0)

processes = [Process(target=increment, args=(counter, lock)) for _ in range(4)]

for p in processes:
    p.start()
for p in processes:
    p.join()

print(counter.value)  # 4000
```

### Q53: What is the difference between Process.terminate() and Process.kill()?
**A:** 
**terminate()**: Sends SIGTERM (graceful, allows cleanup)
```python
process.terminate()
process.join(timeout=5)  # Wait for cleanup
```

**kill()**: Sends SIGKILL (immediate, no cleanup)
```python
process.kill()  # Force stop
```

Prefer terminate(), use kill() as last resort.

### Q54: How do you implement a producer-consumer pattern with multiprocessing?
**A:** 
```python
from multiprocessing import Process, Queue

def producer(queue):
    for i in range(10):
        queue.put(i)
    queue.put(None)  # Sentinel

def consumer(queue):
    while True:
        item = queue.get()
        if item is None:
            break
        process(item)

queue = Queue()
p1 = Process(target=producer, args=(queue,))
p2 = Process(target=consumer, args=(queue,))

p1.start()
p2.start()

p1.join()
p2.join()
```

### Q55: What is ProcessPoolExecutor vs Pool?
**A:** 
**Pool** (multiprocessing.Pool): More features, map/imap variants
**ProcessPoolExecutor** (concurrent.futures): Simpler, consistent with ThreadPoolExecutor

Use ProcessPoolExecutor for consistency with ThreadPoolExecutor interface.

### Q56: How do you get progress updates from multiprocessing?
**A:** 
```python
from multiprocessing import Pool, Manager

def worker(task, progress_dict, lock):
    result = process(task)
    with lock:
        progress_dict['completed'] += 1
    return result

with Manager() as manager:
    progress = manager.dict({'completed': 0})
    lock = manager.Lock()
    
    with Pool() as pool:
        pool.starmap(worker, [(task, progress, lock) for task in tasks])
        
        # Monitor progress in main thread
        while progress['completed'] < len(tasks):
            print(f"Progress: {progress['completed']}/{len(tasks)}")
            time.sleep(1)
```

### Q57: What is the overhead of process creation?
**A:** Creating a process:
- Takes ~100ms (much slower than thread)
- Copies memory (uses copy-on-write on Unix)
- Sets up IPC mechanisms

Mitigation: Use process pools to reuse processes, batch tasks.

### Q58: How do you handle keyboard interrupts in multiprocessing?
**A:** 
```python
import signal
from multiprocessing import Pool

def init_worker():
    signal.signal(signal.SIGINT, signal.SIG_IGN)

with Pool(initializer=init_worker) as pool:
    try:
        results = pool.map(func, data)
    except KeyboardInterrupt:
        pool.terminate()
        pool.join()
        print("Interrupted!")
```

### Q59: What is copy-on-write in multiprocessing?
**A:** Optimization where child processes share parent's memory until modification:
- Child process starts with same memory view
- Writes trigger copy of that page only
- Reduces memory usage and startup time

Effective on Unix/Linux, not Windows.

### Q60: How do you profile multiprocessing code?
**A:** 
```python
import cProfile
from multiprocessing import Pool

def worker(x):
    # Profile per-process
    profiler = cProfile.Profile()
    profiler.enable()
    
    result = compute(x)
    
    profiler.disable()
    profiler.dump_stats(f'worker_{os.getpid()}.prof')
    
    return result

# Analyze with: python -m pstats worker_*.prof
```

---

## Async/Await

### Q61: What is async/await in Python?
**A:** Syntax for writing asynchronous code:
```python
async def fetch_data():
    await asyncio.sleep(1)  # Non-blocking wait
    return "data"

# Run
result = asyncio.run(fetch_data())
```
`async def` defines coroutine, `await` pauses execution without blocking thread.

### Q62: How do you run an async function?
**A:** 
```python
import asyncio

async def main():
    result = await some_async_function()
    return result

# Method 1: asyncio.run() (Python 3.7+)
result = asyncio.run(main())

# Method 2: Manual event loop
loop = asyncio.get_event_loop()
result = loop.run_until_complete(main())
loop.close()
```

### Q63: What is asyncio.gather()?
**A:** Run multiple coroutines concurrently:
```python
async def fetch_data():
    results = await asyncio.gather(
        fetch_user(1),
        fetch_user(2),
        fetch_user(3)
    )
    # Returns list: [result1, result2, result3]
    return results

# With return_exceptions=True, exceptions returned instead of raised
results = await asyncio.gather(*tasks, return_exceptions=True)
```

### Q64: What is asyncio.create_task()?
**A:** Schedule coroutine to run concurrently:
```python
async def main():
    # Create tasks (start running immediately)
    task1 = asyncio.create_task(fetch_data(1))
    task2 = asyncio.create_task(fetch_data(2))
    
    # Do other work
    await some_other_work()
    
    # Wait for tasks
    result1 = await task1
    result2 = await task2
```
Tasks run in background while you do other things.

### Q65: What is the difference between await and asyncio.create_task()?
**A:** 
**await**: Pauses current coroutine until operation completes (sequential)
```python
result1 = await fetch(1)  # Wait
result2 = await fetch(2)  # Wait
```

**create_task()**: Schedules operation, continues immediately (concurrent)
```python
task1 = asyncio.create_task(fetch(1))  # Start
task2 = asyncio.create_task(fetch(2))  # Start
result1 = await task1  # Wait for both
result2 = await task2
```

### Q66: What is asyncio.sleep() vs time.sleep()?
**A:** 
**asyncio.sleep()**: Non-blocking, yields control to event loop
```python
await asyncio.sleep(1)  # Other tasks can run
```

**time.sleep()**: Blocking, freezes entire thread
```python
time.sleep(1)  # Everything stops (BAD in async!)
```

Never use time.sleep() in async code!

### Q67: How do you handle errors in async functions?
**A:** 
```python
async def fetch_data():
    try:
        result = await risky_operation()
        return result
    except ConnectionError:
        return None

# With gather()
results = await asyncio.gather(
    task1(), task2(), task3(),
    return_exceptions=True  # Returns exceptions instead of raising
)

for result in results:
    if isinstance(result, Exception):
        handle_error(result)
```

### Q68: What is asyncio.wait()?
**A:** Wait for multiple tasks with control over completion:
```python
tasks = [asyncio.create_task(fetch(i)) for i in range(5)]

# Wait for all
done, pending = await asyncio.wait(tasks)

# Wait for first to complete
done, pending = await asyncio.wait(
    tasks,
    return_when=asyncio.FIRST_COMPLETED
)

# Wait for first exception
done, pending = await asyncio.wait(
    tasks,
    return_when=asyncio.FIRST_EXCEPTION
)
```

### Q69: What is asyncio.wait_for() with timeout?
**A:** Wait with timeout:
```python
try:
    result = await asyncio.wait_for(
        slow_operation(),
        timeout=5.0
    )
except asyncio.TimeoutError:
    print("Operation timed out")
```
Automatically cancels operation on timeout.

### Q70: What is asyncio.Queue?
**A:** Async-safe queue for producer-consumer:
```python
queue = asyncio.Queue()

async def producer():
    for i in range(10):
        await queue.put(i)
        await asyncio.sleep(0.1)

async def consumer():
    while True:
        item = await queue.get()
        process(item)
        queue.task_done()

# Run both
await asyncio.gather(producer(), consumer())
```

### Q71: What are async context managers?
**A:** Context managers with async support:
```python
class AsyncResource:
    async def __aenter__(self):
        await self.connect()
        return self
    
    async def __aexit__(self, *args):
        await self.disconnect()

async with AsyncResource() as resource:
    await resource.do_work()
```
Used by aiohttp, databases, etc.

### Q72: What are async iterators?
**A:** Iterators with async operations:
```python
class AsyncRange:
    def __init__(self, n):
        self.n = n
        self.i = 0
    
    def __aiter__(self):
        return self
    
    async def __anext__(self):
        if self.i < self.n:
            await asyncio.sleep(0.1)
            self.i += 1
            return self.i
        raise StopAsyncIteration

async for i in AsyncRange(5):
    print(i)
```

### Q73: What is asyncio.Lock?
**A:** Async mutex for protecting shared resources:
```python
lock = asyncio.Lock()

async def safe_operation():
    async with lock:
        # Critical section
        await modify_shared_resource()
    # Lock released
```

### Q74: What is asyncio.Semaphore?
**A:** Limit concurrent operations:
```python
semaphore = asyncio.Semaphore(5)  # Max 5 concurrent

async def limited_fetch(url):
    async with semaphore:
        return await fetch(url)

# Only 5 fetches run simultaneously
tasks = [limited_fetch(url) for url in urls]
results = await asyncio.gather(*tasks)
```

### Q75: How do you run blocking code in async?
**A:** Use `run_in_executor()`:
```python
import asyncio
from concurrent.futures import ThreadPoolExecutor

def blocking_operation():
    time.sleep(5)  # Blocking
    return "result"

async def async_wrapper():
    loop = asyncio.get_event_loop()
    result = await loop.run_in_executor(
        ThreadPoolExecutor(),
        blocking_operation
    )
    return result
```

### Q76: What is asyncio.shield()?
**A:** Protect task from cancellation:
```python
task = asyncio.create_task(critical_operation())
shielded = asyncio.shield(task)

try:
    await shielded
except asyncio.CancelledError:
    # shielded was cancelled, but task continues
    await task  # Wait for completion
```

### Q77: How do you implement rate limiting in async?
**A:** 
```python
import asyncio
from asyncio import Semaphore
import time

class RateLimiter:
    def __init__(self, rate, period):
        self.rate = rate
        self.period = period
        self.allowance = rate
        self.last_check = time.time()
    
    async def acquire(self):
        current = time.time()
        elapsed = current - self.last_check
        self.last_check = current
        self.allowance += elapsed * (self.rate / self.period)
        
        if self.allowance > self.rate:
            self.allowance = self.rate
        
        if self.allowance < 1:
            sleep_time = (1 - self.allowance) * (self.period / self.rate)
            await asyncio.sleep(sleep_time)
            self.allowance = 0
        else:
            self.allowance -= 1

limiter = RateLimiter(rate=10, period=1)  # 10/second

async def fetch_with_limit(url):
    await limiter.acquire()
    return await fetch(url)
```

### Q78: What is asyncio.as_completed()?
**A:** Process results as they complete:
```python
tasks = [fetch_data(i) for i in range(10)]

for coro in asyncio.as_completed(tasks):
    result = await coro
    print(f"Got result: {result}")
    # Results in order of completion, not submission
```

### Q79: How do you cancel async tasks?
**A:** 
```python
task = asyncio.create_task(long_operation())

# Cancel it
task.cancel()

try:
    await task
except asyncio.CancelledError:
    print("Task was cancelled")

# Check if cancelled
if task.cancelled():
    print("Task cancelled")
```

### Q80: What is the async with statement?
**A:** Async version of context manager:
```python
import aiohttp

async with aiohttp.ClientSession() as session:
    async with session.get('http://api.com/data') as response:
        data = await response.json()
# Automatically closes session and response
```

---

## Production & Best Practices

### Q81: When should you use threading, multiprocessing, or async in production?
**A:** Decision tree:
1. **I/O-bound** (network, database)?
   - Many connections (1000+): **Async**
   - Moderate (10-100): **Threading** or **Async**
   - Need shared state: **Threading**

2. **CPU-bound** (calculations, processing)?
   - Always **Multiprocessing**

3. **Mixed**:
   - Async for I/O + run_in_executor for CPU parts

### Q82: How do you handle concurrency in web applications?
**A:** Modern approach:
```python
# FastAPI (async)
from fastapi import FastAPI
import asyncio

app = FastAPI()

@app.get("/data/{id}")
async def get_data(id: int):
    # Concurrent database + API call
    db_task = asyncio.create_task(fetch_from_db(id))
    api_task = asyncio.create_task(fetch_from_api(id))
    
    db_result, api_result = await asyncio.gather(db_task, api_task)
    
    return {"db": db_result, "api": api_result}
```

### Q83: How do you implement a worker pool for background tasks?
**A:** 
```python
from concurrent.futures import ProcessPoolExecutor
import asyncio

class TaskProcessor:
    def __init__(self, max_workers=4):
        self.executor = ProcessPoolExecutor(max_workers=max_workers)
    
    async def process_task(self, task_data):
        loop = asyncio.get_event_loop()
        result = await loop.run_in_executor(
            self.executor,
            cpu_intensive_work,
            task_data
        )
        return result
    
    def shutdown(self):
        self.executor.shutdown(wait=True)

# Usage
processor = TaskProcessor()
result = await processor.process_task(data)
```

### Q84: How do you handle graceful shutdown with concurrency?
**A:** 
```python
import signal
import asyncio

class Application:
    def __init__(self):
        self.shutdown_event = asyncio.Event()
        self.tasks = []
    
    async def worker(self):
        while not self.shutdown_event.is_set():
            try:
                await asyncio.wait_for(
                    self.do_work(),
                    timeout=1.0
                )
            except asyncio.TimeoutError:
                continue
    
    def shutdown_handler(self, signum, frame):
        print("Shutting down...")
        self.shutdown_event.set()
    
    async def run(self):
        # Register signal handlers
        signal.signal(signal.SIGINT, self.shutdown_handler)
        signal.signal(signal.SIGTERM, self.shutdown_handler)
        
        # Start workers
        self.tasks = [
            asyncio.create_task(self.worker())
            for _ in range(5)
        ]
        
        # Wait for shutdown
        await self.shutdown_event.wait()
        
        # Wait for tasks to complete
        await asyncio.gather(*self.tasks)

app = Application()
asyncio.run(app.run())
```

### Q85: How do you implement circuit breaker pattern with async?
**A:** 
```python
import asyncio
from enum import Enum
import time

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failure_count = 0
        self.last_failure_time = None
        self.state = CircuitState.CLOSED
    
    async def call(self, func, *args, **kwargs):
        if self.state == CircuitState.OPEN:
            if time.time() - self.last_failure_time > self.timeout:
                self.state = CircuitState.HALF_OPEN
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = await func(*args, **kwargs)
            self.on_success()
            return result
        except Exception as e:
            self.on_failure()
            raise e
    
    def on_success(self):
        self.failure_count = 0
        self.state = CircuitState.CLOSED
    
    def on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN

# Usage
breaker = CircuitBreaker()
result = await breaker.call(unreliable_api_call)
```

### Q86: How do you implement retry logic with exponential backoff?
**A:** 
```python
import asyncio
import random

async def retry_with_backoff(
    coro,
    max_retries=3,
    base_delay=1,
    max_delay=60,
    exponential_base=2
):
    for attempt in range(max_retries):
        try:
            return await coro
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            
            delay = min(
                base_delay * (exponential_base ** attempt),
                max_delay
            )
            # Add jitter
            delay = delay * (0.5 + random.random())
            
            print(f"Retry {attempt + 1}/{max_retries} after {delay:.2f}s")
            await asyncio.sleep(delay)

# Usage
result = await retry_with_backoff(
    fetch_data(),
    max_retries=5
)
```

### Q87: How do you monitor async application performance?
**A:** 
```python
import asyncio
import time
from functools import wraps

def monitor_async(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        start = time.time()
        try:
            result = await func(*args, **kwargs)
            duration = time.time() - start
            
            # Log metrics
            log_metric(f"{func.__name__}.duration", duration)
            log_metric(f"{func.__name__}.success", 1)
            
            return result
        except Exception as e:
            duration = time.time() - start
            log_metric(f"{func.__name__}.duration", duration)
            log_metric(f"{func.__name__}.error", 1)
            raise
    
    return wrapper

@monitor_async
async def fetch_data():
    await asyncio.sleep(1)
    return "data"
```

### Q88: How do you implement connection pooling?
**A:** 
```python
import asyncio
import aiohttp

class ConnectionPool:
    def __init__(self, size=10):
        self.semaphore = asyncio.Semaphore(size)
        self.session = None
    
    async def __aenter__(self):
        self.session = aiohttp.ClientSession(
            connector=aiohttp.TCPConnector(limit=10)
        )
        return self
    
    async def __aexit__(self, *args):
        await self.session.close()
    
    async def fetch(self, url):
        async with self.semaphore:
            async with self.session.get(url) as response:
                return await response.text()

# Usage
async with ConnectionPool(size=10) as pool:
    tasks = [pool.fetch(url) for url in urls]
    results = await asyncio.gather(*tasks)
```

### Q89: How do you handle memory leaks in concurrent code?
**A:** Prevention strategies:
```python
# 1. Always clean up resources
async def safe_operation():
    resource = None
    try:
        resource = await acquire_resource()
        await use_resource(resource)
    finally:
        if resource:
            await release_resource(resource)

# 2. Use context managers
async with ResourceManager() as resource:
    await use_resource(resource)

# 3. Cancel tasks on shutdown
tasks = []
try:
    tasks = [asyncio.create_task(worker()) for _ in range(10)]
    await asyncio.gather(*tasks)
finally:
    for task in tasks:
        task.cancel()

# 4. Monitor with tracemalloc
import tracemalloc
tracemalloc.start()
# ... run code ...
snapshot = tracemalloc.take_snapshot()
top_stats = snapshot.statistics('lineno')
```

### Q90: How do you implement a task queue with priority?
**A:** 
```python
import asyncio
from queue import PriorityQueue
import heapq

class PriorityTaskQueue:
    def __init__(self):
        self.queue = asyncio.PriorityQueue()
        self.workers = []
    
    async def add_task(self, priority, task_data):
        await self.queue.put((priority, task_data))
    
    async def worker(self, worker_id):
        while True:
            priority, task_data = await self.queue.get()
            try:
                print(f"Worker {worker_id} processing priority {priority}")
                await process_task(task_data)
            finally:
                self.queue.task_done()
    
    async def start(self, num_workers=3):
        self.workers = [
            asyncio.create_task(self.worker(i))
            for i in range(num_workers)
        ]
    
    async def wait_completion(self):
        await self.queue.join()
    
    def stop(self):
        for worker in self.workers:
            worker.cancel()

# Usage
queue = PriorityTaskQueue()
await queue.start(num_workers=5)
await queue.add_task(priority=1, task_data=high_priority_task)
await queue.add_task(priority=10, task_data=low_priority_task)
await queue.wait_completion()
```

### Q91: How do you test concurrent code?
**A:** 
```python
import pytest
import asyncio

# Test async functions
@pytest.mark.asyncio
async def test_async_function():
    result = await fetch_data()
    assert result == "expected"

# Test with mock
from unittest.mock import AsyncMock, patch

@pytest.mark.asyncio
async def test_with_mock():
    with patch('module.fetch_data', new=AsyncMock(return_value="mocked")):
        result = await my_function()
        assert result == "mocked"

# Test threading
def test_thread_safety():
    counter = Counter()
    threads = [
        threading.Thread(target=counter.increment)
        for _ in range(100)
    ]
    
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    
    assert counter.value == 100

# Test for race conditions
def test_no_race_condition():
    results = []
    for _ in range(100):
        # Run multiple times to catch race conditions
        result = run_concurrent_operation()
        results.append(result)
    
    # All results should be consistent
    assert len(set(results)) == 1
```

### Q92: How do you implement health checks for concurrent services?
**A:** 
```python
import asyncio
from datetime import datetime

class HealthChecker:
    def __init__(self):
        self.last_check = {}
        self.status = {}
    
    async def check_service(self, name, check_func):
        try:
            await asyncio.wait_for(check_func(), timeout=5)
            self.status[name] = "healthy"
            self.last_check[name] = datetime.now()
        except asyncio.TimeoutError:
            self.status[name] = "timeout"
        except Exception as e:
            self.status[name] = f"unhealthy: {e}"
    
    async def run_checks(self, services):
        tasks = [
            self.check_service(name, func)
            for name, func in services.items()
        ]
        await asyncio.gather(*tasks, return_exceptions=True)
        return self.status

# Usage
checker = HealthChecker()
services = {
    "database": check_database_connection,
    "api": check_api_availability,
    "cache": check_cache_connection
}
status = await checker.run_checks(services)
```

### Q93: How do you implement distributed locking?
**A:** 
```python
import asyncio
import redis.asyncio as redis
import uuid

class DistributedLock:
    def __init__(self, redis_client, key, timeout=10):
        self.redis = redis_client
        self.key = f"lock:{key}"
        self.timeout = timeout
        self.identifier = str(uuid.uuid4())
    
    async def acquire(self):
        end = asyncio.get_event_loop().time() + self.timeout
        
        while asyncio.get_event_loop().time() < end:
            if await self.redis.set(
                self.key,
                self.identifier,
                nx=True,
                ex=self.timeout
            ):
                return True
            await asyncio.sleep(0.1)
        
        return False
    
    async def release(self):
        # Only release if we own the lock
        lua_script = """
        if redis.call("get", KEYS[1]) == ARGV[1] then
            return redis.call("del", KEYS[1])
        else
            return 0
        end
        """
        await self.redis.eval(lua_script, 1, self.key, self.identifier)
    
    async def __aenter__(self):
        if not await self.acquire():
            raise TimeoutError("Could not acquire lock")
        return self
    
    async def __aexit__(self, *args):
        await self.release()

# Usage
redis_client = redis.Redis()
async with DistributedLock(redis_client, "my_resource"):
    # Critical section
    await modify_shared_resource()
```

### Q94: How do you handle backpressure in async systems?
**A:** 
```python
import asyncio

class BackpressureQueue:
    def __init__(self, maxsize=100):
        self.queue = asyncio.Queue(maxsize=maxsize)
        self.processing = 0
        self.max_processing = 10
    
    async def add_task(self, task):
        # Blocks if queue full (backpressure)
        await self.queue.put(task)
    
    async def worker(self):
        while True:
            task = await self.queue.get()
            
            # Wait if too many concurrent
            while self.processing >= self.max_processing:
                await asyncio.sleep(0.1)
            
            self.processing += 1
            try:
                await process_task(task)
            finally:
                self.processing -= 1
                self.queue.task_done()

# Usage
queue = BackpressureQueue(maxsize=100)

# Producers automatically slow down when queue full
async def producer():
    for task in tasks:
        await queue.add_task(task)  # Blocks if queue full
```

### Q95: How do you implement async retries with different strategies?
**A:** 
```python
import asyncio
import random
from enum import Enum

class RetryStrategy(Enum):
    EXPONENTIAL = "exponential"
    LINEAR = "linear"
    FIBONACCI = "fibonacci"

async def retry(
    coro,
    max_attempts=3,
    strategy=RetryStrategy.EXPONENTIAL,
    base_delay=1,
    max_delay=60,
    exceptions=(Exception,)
):
    for attempt in range(max_attempts):
        try:
            return await coro
        except exceptions as e:
            if attempt == max_attempts - 1:
                raise
            
            if strategy == RetryStrategy.EXPONENTIAL:
                delay = min(base_delay * (2 ** attempt), max_delay)
            elif strategy == RetryStrategy.LINEAR:
                delay = min(base_delay * (attempt + 1), max_delay)
            elif strategy == RetryStrategy.FIBONACCI:
                fib = [1, 1]
                for i in range(attempt):
                    fib.append(fib[-1] + fib[-2])
                delay = min(base_delay * fib[-1], max_delay)
            
            # Add jitter
            delay = delay * (0.5 + random.random())
            
            await asyncio.sleep(delay)
```

### Q96: How do you implement async caching?
**A:** 
```python
import asyncio
from functools import wraps
import time

class AsyncCache:
    def __init__(self, ttl=60):
        self.cache = {}
        self.ttl = ttl
    
    def cached(self, func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            key = f"{func.__name__}:{args}:{kwargs}"
            
            if key in self.cache:
                value, timestamp = self.cache[key]
                if time.time() - timestamp < self.ttl:
                    return value
            
            result = await func(*args, **kwargs)
            self.cache[key] = (result, time.time())
            return result
        
        return wrapper

cache = AsyncCache(ttl=300)

@cache.cached
async def fetch_expensive_data(id):
    await asyncio.sleep(2)  # Expensive operation
    return f"Data for {id}"

# First call: slow
result1 = await fetch_expensive_data(123)

# Second call: fast (cached)
result2 = await fetch_expensive_data(123)
```

### Q97: How do you handle async context propagation?
**A:** 
```python
import asyncio
from contextvars import ContextVar

# Context variable for request ID
request_id_var = ContextVar('request_id', default=None)

async def process_request(request_id):
    # Set context
    request_id_var.set(request_id)
    
    # Context automatically propagates to tasks
    await asyncio.gather(
        worker1(),
        worker2(),
        worker3()
    )

async def worker1():
    # Can access context
    request_id = request_id_var.get()
    print(f"Worker1 processing request {request_id}")
    await do_work()

async def worker2():
    request_id = request_id_var.get()
    print(f"Worker2 processing request {request_id}")

# Each request has isolated context
await process_request("req-123")
await process_request("req-456")
```

### Q98: How do you implement async throttling?
**A:** 
```python
import asyncio
import time
from collections import deque

class AsyncThrottler:
    def __init__(self, rate_limit, period=1.0):
        self.rate_limit = rate_limit
        self.period = period
        self.timestamps = deque()
        self.lock = asyncio.Lock()
    
    async def acquire(self):
        async with self.lock:
            now = time.time()
            
            # Remove old timestamps
            while self.timestamps and now - self.timestamps[0] > self.period:
                self.timestamps.popleft()
            
            # Wait if at limit
            if len(self.timestamps) >= self.rate_limit:
                sleep_time = self.period - (now - self.timestamps[0])
                if sleep_time > 0:
                    await asyncio.sleep(sleep_time)
                self.timestamps.popleft()
            
            self.timestamps.append(time.time())

# Usage: 10 requests per second
throttler = AsyncThrottler(rate_limit=10, period=1.0)

async def throttled_request(url):
    await throttler.acquire()
    return await fetch(url)
```

### Q99: What are common concurrency pitfalls and how to avoid them?
**A:** 
**1. Race Conditions**
- Problem: Unsynchronized access to shared state
- Solution: Use locks, atomic operations

**2. Deadlocks**
- Problem: Circular lock dependencies
- Solution: Lock ordering, timeouts

**3. GIL Contention**
- Problem: Threads fighting for GIL
- Solution: Use multiprocessing for CPU-bound

**4. Blocking in Async**
- Problem: Using time.sleep() or blocking I/O
- Solution: Use asyncio.sleep(), async libraries

**5. Memory Leaks**
- Problem: Unreleased resources, uncancelled tasks
- Solution: Context managers, cleanup in finally

**6. Starvation**
- Problem: Some tasks never get resources
- Solution: Fair scheduling, priorities

**7. Too Much Concurrency**
- Problem: Overhead from too many threads/tasks
- Solution: Pools, semaphores, throttling

### Q100: What's the future of Python concurrency?
**A:** Emerging trends:
- **Remove/soften GIL**: PEP 703 (Python 3.13+) makes GIL optional
- **Better async**: Improved asyncio performance, more async libraries
- **Structured concurrency**: TaskGroups for better async task management
- **Performance**: Faster CPython (3.11+), JIT compilation
- **Native async**: More stdlib async support
- **Actor model**: Libraries like Ray for distributed computing
- **Async everywhere**: Async becoming default for I/O operations

Python concurrency is rapidly evolving - stay updated!

---

## Quick Reference

### Decision Matrix

| Use Case | Threading | Multiprocessing | Async |
|----------|-----------|----------------|-------|
| I/O-bound (10-100 tasks) | ✅ | ❌ | ✅ |
| I/O-bound (1000+ tasks) | ❌ | ❌ | ✅ |
| CPU-bound | ❌ | ✅ | ❌ |
| Shared memory needed | ✅ | ❌ | ✅ |
| Low latency required | ✅ | ❌ | ✅ |
| True parallelism needed | ❌ | ✅ | ❌ |

### Common Patterns

```python
# Threading: I/O-bound with shared state
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=10) as executor:
    results = executor.map(fetch_url, urls)

# Multiprocessing: CPU-bound
from multiprocessing import Pool

with Pool() as pool:
    results = pool.map(process_data, data_chunks)

# Async: Many concurrent I/O operations
import asyncio

async def main():
    tasks = [fetch_data(i) for i in range(1000)]
    results = await asyncio.gather(*tasks)

asyncio.run(main())
```

---

*Mastering Python concurrency is essential for building high-performance AI applications. Choose the right tool for your specific use case!*












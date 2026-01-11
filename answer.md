Q1. Node.js Architecture
Node.js  is built on a single-threaded, event-driven architecture.
It uses non-blocking I/O to handle multiple requests at the same time.
Core components include:
V8 JavaScript Engine (executes JS code)
libuv (event loop + thread pool)
Node.js  Core APIs (modules like fs, http)
Native bindings (bridge between C++ and JS)

Q2. JavaScript Engine (V8)
V8 is Google’s open-source JS engine used in Chrome and Node.js..
It compiles JavaScript into machine code for fast execution.
Handles memory management, garbage collection, and optimizations.

Q3. Node.js Core APIs
Built-in modules like fs, http, crypto, path.
Provide essential functionality without external libraries.
Written in C++ and exposed to JavaScript via bindings.

Q4. Native Bindings
Connect C++ code with JavaScript.
Allow Node.js  to access low-level system features (file system, networking).
Example: fs.readFile uses bindings to call OS-level file operations.

Q5. Event Loop
The event loop is the heart of Node.js  concurrency.
Continuously checks for tasks, executes callbacks, and manages queues.
Enables asynchronous programming without multi-threading.

Q6. libuv
What is libuv?
A C library that provides cross-platform asynchronous I/O.
Why Node.js needs libuv
JavaScript is single-threaded, but libuv enables non-blocking I/O.
Abstracts OS-level operations like networking, file access, timers.
Responsibilities of libuv
Manage the event loop.
Handle async I/O (files, sockets).
Manage the thread pool.
Provide cross-platform support.

Q7. Thread Pool
What is a thread pool?
A group of worker threads used to perform tasks concurrently.
Avoids overhead of creating new threads for each task.
Why Node.js uses a thread pool
To handle blocking operations without freezing the main thread.
Keeps Node.js  responsive while performing heavy tasks.
Operations handled by the thread pool
File system operations (fs.readFile, fs.writeFile).
DNS lookups.
Compression (zlib).
Crypto operations (pbkdf2, hashing).

Q8. Worker Threads
What are worker threads?
Separate threads that run JavaScript code in parallel.
Used for CPU-intensive tasks.
Why are worker threads needed?
To offload heavy computation from the main thread.
Improve performance for tasks like image processing or large data parsing.
Difference between thread pool and worker threads
Thread pool: Handles native async tasks (I/O, crypto) via libuv.
Worker threads: Run JS code in parallel for CPU-bound tasks.
Thread pool is hidden from developers; worker threads are explicitly created.

Q9. Event Loop Queues
Macro Task Queue
Contains tasks like setTimeout, setInterval, setImmediate, I/O callbacks.
Scheduled by the event loop.
Micro Task Queue
Contains tasks like Promise.then, process.nextTick.
Executed immediately after the current operation finishes.
Execution priority
Micro tasks run before macro tasks.
After each event loop phase, all micro tasks are executed first.
Examples
Macro tasks: setTimeout(() => {}, 0), fs.readFile() callback.
Micro tasks: Promise.resolve().then(...), process.nextTick(...).
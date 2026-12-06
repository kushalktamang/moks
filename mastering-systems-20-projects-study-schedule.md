# Mastering Systems Programming: The 20-Project Progressive Study Schedule

Learning true systems engineering requires tearing down high-level framework abstractions and building foundational software engines directly on top of operating system interfaces, bare memory, and raw wire protocols. Standard developer portfolios populated with generic framework wrappers fail during technical interviews when engineers inquire into TCP socket handling, memory allocation mechanics, or process isolation.

This study schedule translates twenty core systems projects into a structured 26-week curriculum. Organized into five progressive phases, this roadmap provides a step-by-step path to building deep systems intuition.

---

## 1. Operating Principles & Core Rules

To maximize systems intuition and avoid common development traps, every project in this curriculum must be built under three non-negotiable rules derived from systems programming practice:

1. **Zero Third-Party Dependency Policy**: External libraries, ORMs, HTTP frameworks, regex packages, or wrapper abstractions are strictly prohibited. Every byte parsing routine, data structure, memory map, socket handler, and math formula must be written directly against standard C/C++ runtime APIs, POSIX system calls, Linux man pages, and network RFC specifications.
2. **The Single-Language Finish Rule**: Do not rewrite an incomplete project in a new programming language. Select one language (C, C++, Rust, or Go as specified per project tier) and complete the full implementation—including edge case handling—before attempting to port or re-implement it elsewhere.
3. **Edge-Case Hardening Requirement**: A project is not complete when the happy path succeeds. Software engines are verified only after handling corrupted binary inputs, socket drops, memory leaks, page splits under heavy write volume, and unexpected process signals.

---

## 2. Phase 1: C-Tier — Bits, Processes & System Calls (Weeks 1–4)

**Pacing Target**: 1 Week per Project (10–12 Hours/Week)  
**Primary Focus**: Single-process binaries, raw bit manipulation, byte frequencies, file I/O, non-blocking sockets, and POSIX process lifecycle management.

### Project 1: Lossless Huffman File Compressor (Week 1)
* **Core Objective**: Compress text files by constructing variable-length prefix codes based on byte frequency.
* **Key Implementation Steps**:
  1. Read input files in binary mode (`rb`) and tally frequency counts for all 256 unsigned byte values.
  2. Build a min-heap priority queue to combine the two lowest-frequency nodes into a binary Huffman tree.
  3. Traverse the tree to generate bitwise prefix codes (storing zero for left branch, one for right branch).
  4. Encode the file by writing the serialized tree header followed by packed bitstreams using bitwise shift (`<<`, `>>`) and bitwise OR (`|`) operations.
  5. Build the matching decompressor to reconstruct the tree from the header and decode the bitstream back to the original payload.
* **Essential Documentation**: `man 3 fread`, `man 3 fwrite`, `man 3 fopen`.
* **Verification Check**: Confirm that a compressed file decompresses back to an exact byte-for-byte matching payload using `cmp` or `md5sum`.

### Project 2: State Machine Regex Engine (Week 2)
* **Core Objective**: Evaluate regular expressions in linear time without exponential backtracking.
* **Key Implementation Steps**:
  1. Parse regex strings (supporting `.`, `*`, `+`, `?`, and character sets) into a Thompson Nondeterministic Finite Automaton (NFA).
  2. Construct state structures containing transition pointers and character match conditions.
  3. Maintain an active state list during input evaluation; for each character, step all active states forward simultaneously.
  4. Eliminate backtracking by tracking state sets to guarantee $O(n \times m)$ execution time (where $n$ is string length and $m$ is pattern size).
* **Essential Documentation**: Thompson NFA construction algorithms and state machine theory.
* **Verification Check**: Test pattern matching against pathological inputs such as `a?a?a?a?a?a?a?a?a?a?a?a?a?a?a?` matching `aaaaaaaaaaaaaaa` to verify linear execution.

### Project 3: Non-Blocking Concurrent TCP Port Scanner (Week 3)
* **Core Objective**: Sweep 1,000 TCP ports in milliseconds using non-blocking socket I/O.
* **Key Implementation Steps**:
  1. Create IPv4 stream sockets (`AF_INET`, `SOCK_STREAM`).
  2. Set non-blocking mode on socket file descriptors using `fcntl(fd, F_SETFL, O_NONBLOCK)`.
  3. Initiate 1,000 connection attempts concurrently via `connect()`, handling immediate `EINPROGRESS` returns.
  4. Multiplex socket readiness using `poll()` or `select()` to detect open ports without blocking execution.
  5. Upon connection success, issue immediate read calls to capture raw HTTP or SSH banner strings straight off the wire.
* **Essential Documentation**: `man 2 socket`, `man 2 connect`, `man 2 fcntl`, `man 2 poll`.
* **Verification Check**: Execute the scanner against local host services and verify scanning of 1,000 ports under 20 milliseconds.

### Project 4: Unix Shell in 30 Lines of C (Week 4 — C-Tier Boss)
* **Core Objective**: Master POSIX process creation, isolation, file descriptor redirection, and process control.
* **Key Implementation Steps**:
  1. Prompt for user input with `fgets()` and parse command strings into token arrays with `strtok()`.
  2. Execute commands by calling `fork()` to spawn child processes, using `execvp()` in the child and `waitpid()` in the parent.
  3. Implement process pipeline support by creating anonymous pipes with `pipe()` and connecting stdout/stdin using `dup2()`.
  4. Implement shell built-in functions (e.g., `cd`, `exit`) directly in the main shell process, understanding why `cd` cannot execute inside a child process.
* **Essential Documentation**: `man 2 fork`, `man 2 execvp`, `man 2 waitpid`, `man 2 pipe`, `man 2 dup2`.
* **Verification Check**: Pipe output between commands (e.g., `ls -la | grep main | wc -l`) and verify correct output and process cleanup.

---

## 3. Phase 2: B-Tier — Raw Sockets, Wire Protocols & Network I/O (Weeks 5–10)

**Pacing Target**: 1 to 2 Weeks per Project (12–15 Hours/Week)  
**Primary Focus**: Network protocol construction, binary serialization, raw packet inspection, multiplexed server architectures, and peer-to-peer file transfer.

### Project 5: Raw Packet Sniffer & ICMP Ping Tool (Weeks 5–6)
* **Core Objective**: Construct network headers manually over raw sockets to measure internet latency.
* **Key Implementation Steps**:
  1. Open a raw socket interface with `socket(AF_INET, SOCK_RAW, IPPROTO_ICMP)`.
  2. Assemble an 8-byte ICMP Echo Request header (type 8, code 0, identifier, sequence number).
  3. Calculate the mandatory 1's complement checksum across the header and payload bytes.
  4. Transmit packets to a target host and capture incoming ICMP Echo Reply responses (`type 0`).
  5. Extract timestamps to calculate round-trip latency (RTT) in microseconds.
* **Essential Documentation**: RFC 792 (ICMP Specification), `man 7 raw`, `man 2 socket`.
* **Verification Check**: Compare ping latency outputs against native `ping` utility results.

### Project 6: HTTP/1.1 Server from Scratch (Weeks 7–8)
* **Core Objective**: Serve concurrent web traffic without application frameworks or threading libraries.
* **Key Implementation Steps**:
  1. Bind a TCP socket to port 8080 (`bind`, `listen`).
  2. Configure socket non-blocking mode and register listening sockets with Linux `epoll_create1()` and `epoll_ctl()`.
  3. Execute an event loop with `epoll_wait()`, accepting new connections and parsing HTTP/1.1 request lines and headers.
  4. Stream static files from disk with appropriate `Content-Type` MIME headers and `200 OK` status codes.
  5. Implement HTTP `Keep-Alive` persistent connections by tracking connection timeout states.
* **Essential Documentation**: RFC 2616 / RFC 7230 (HTTP/1.1 Specification), `man 7 epoll`, `man 2 epoll_wait`.
* **Verification Check**: Benchmark using HTTP benchmarking tools (`wrk` or `ab`) to confirm high concurrency without memory leaks.

### Project 7: Reverse Proxy & Layer 7 Load Balancer (Week 9)
* **Core Objective**: Route incoming application traffic across backend instances with automatic fault tolerance.
* **Key Implementation Steps**:
  1. Listen for inbound client HTTP requests and select backend target nodes using a Round-Robin algorithm.
  2. Rewrite HTTP headers (inserting `X-Forwarded-For` and `X-Forwarded-Proto`).
  3. Forward requests to active backend servers over TCP sockets and stream backend responses back to clients.
  4. Implement background health-check threads issuing periodic HTTP ping probes; automatically bypass failed nodes.
* **Essential Documentation**: Layer 7 routing architectures, POSIX threads (`pthread`).
* **Verification Check**: Terminate one backend server during active requests and confirm zero downtime for client requests.

### Project 8: BitTorrent Client (Week 10 — B-Tier Boss)
* **Core Objective**: Download distributed files across multiple peers over raw TCP using binary wire protocols.
* **Key Implementation Steps**:
  1. Parse metadata from `.torrent` files encoded in Bencode format (dictionaries, lists, integers, byte strings).
  2. Send HTTP requests to tracker URLs to extract peer IP and port lists.
  3. Establish TCP connections with peers, exchanging 68-byte handshake messages and managing bitfields, interested, and unchoke state frames.
  4. Issue pipelined requests for 16KB piece blocks simultaneously across 50 peers.
  5. Validate downloaded piece buffers against 20-byte SHA-1 hash strings before writing to disk payload files.
* **Essential Documentation**: BitTorrent Protocol Specification (BEP 0003), SHA-1 specification.
* **Verification Check**: Successfully download a public Ubuntu ISO torrent file and verify hash integrity using `sha256sum`.

---

## 4. Phase 3: A-Tier — Memory Allocators & Crash-Safe Storage Engines (Weeks 11–16)

**Pacing Target**: 1 to 2 Weeks per Project (12–15 Hours/Week)  
**Primary Focus**: Operating system virtual memory management, custom dynamic heap allocation, protocol parsing, log-structured storage, and disk-backed search structures.

### Project 9: Custom `malloc`/`free` & Arena Allocator (Weeks 11–12)
* **Core Objective**: Manage heap memory manually by requesting raw memory pages directly from the Linux kernel.
* **Key Implementation Steps**:
  1. Request memory pages from the kernel using `mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_ANONYMOUS|MAP_PRIVATE, -1, 0)`.
  2. Prefix each allocated chunk with a header containing chunk size and allocation flags.
  3. Maintain an explicit free list of unallocated memory blocks; search for available blocks during `malloc()` using a First-Fit policy.
  4. Coalesce adjacent free blocks during `free()` calls to prevent heap fragmentation.
  5. Implement a fixed-capacity Arena Allocator for rapid batch allocations and single-operation resets.
* **Essential Documentation**: `man 2 mmap`, `man 2 munmap`, `man 3 malloc`.
* **Verification Check**: Substitute standard `malloc` in C application routines and verify zero heap fragmentation under heavy allocation loops.

### Project 10: In-Memory Redis Server (Week 13)
* **Core Objective**: Implement a high-performance in-memory key-value engine supporting wire protocols and key expirations.
* **Key Implementation Steps**:
  1. Build an event-driven TCP server parsing the Redis Serialization Protocol (`RESP`).
  2. Implement an internal dynamic Hash Table handling key-value string storage, dynamic resizing, and bucket rehashing.
  3. Add support for core commands: `SET`, `GET`, `DEL`, `EXISTS`, and `EXPIRE`.
  4. Implement an active time-to-live (TTL) background eviction routine to clean expired keys from memory.
* **Essential Documentation**: RESP Protocol Specification, Hash Table collision and dynamic expansion algorithms.
* **Verification Check**: Connect the official `redis-cli` tool directly to your custom server instance and execute sequential `SET` and `GET` commands successfully.

### Project 11: Persistent LSM-Tree Key-Value Store (Week 14)
* **Core Objective**: Build a crash-safe write engine utilizing Write-Ahead Logs and Sorted String Tables.
* **Key Implementation Steps**:
  1. Append incoming write operations sequentially to an on-disk Write-Ahead Log (WAL) before updating memory state.
  2. Maintain active writes in an in-memory skip list or balanced tree (MemTable).
  3. When MemTable reaches capacity limits, flush sorted key-value contents to immutable disk files (SSTables).
  4. Build Bloom filters for each SSTable to skip unnecessary disk reads for missing keys.
  5. Implement background compaction routines to merge overlapping SSTable segments and remove tombstoned keys.
* **Essential Documentation**: Log-Structured Merge-Tree paper (Patrick O'Neil et al.), Bloom Filter construction.
* **Verification Check**: Simulate power loss by terminating process execution mid-write; verify state recovery upon restart by reading the WAL file.

### Project 12: SQLite-Style B-Tree Page Engine (Weeks 15–16 — A-Tier Boss)
* **Core Objective**: Create a disk-backed database storage engine executing queries over structured 4KB file pages.
* **Key Implementation Steps**:
  1. Format a single disk file into fixed 4096-byte pages (Header, Interior Nodes, Leaf Nodes).
  2. Implement B-Tree leaf node insertion routines with automatic node splitting when page capacity exceeds 4KB.
  3. Build interior routing nodes storing key boundary child page offsets to maintain logarithmic search paths ($O(\log N)$).
  4. Integrate a basic SQL lexer and recursive descent parser for basic statements (`SELECT`, `INSERT`).
* **Essential Documentation**: SQLite Database File Format Specification, B-Tree Algorithm Specifications.
* **Verification Check**: Execute 50,000 randomized insertions followed by point queries, verifying $O(\log N)$ execution speeds and file integrity.

---

## 5. Phase 4: S-Tier — Compilers, Virtual Machines & Rendering Engines (Weeks 17–22)

**Pacing Target**: 1 to 2 Weeks per Project (12–15 Hours/Week)  
**Primary Focus**: Computer graphics math, hardware emulation, lexical analysis, AST parsing, bytecode compilation, and runtime memory garbage collection.

### Project 13: 3D Ray Tracer in C++ (Week 17)
* **Core Objective**: Render 3D optical scenes directly to raw image files without GPU graphics APIs.
* **Key Implementation Steps**:
  1. Generate primary camera rays projecting from a virtual viewpoint through a 2D image grid.
  2. Calculate geometric ray-sphere intersections by solving the quadratic intersection equation ($A t^2 + B t + C = 0$).
  3. Calculate surface normal vectors at impact points to evaluate Lambertian diffuse lighting models.
  4. Trace recursive reflection rays to render metallic specular surfaces and render final output arrays to raw PPM image files.
* **Essential Documentation**: Ray Tracing in One Weekend (Peter Shirley), PPM File Format Specifications.
* **Verification Check**: Render a multi-sphere scene with reflection and diffuse shading into a `.ppm` file and view using an image viewer.

### Project 14: CHIP-8 Hardware Emulator (Week 18)
* **Core Objective**: Emulate a classic 8-bit CPU architecture executing binary game ROMs at 60Hz.
* **Key Implementation Steps**:
  1. Allocate system memory components: 4,096 bytes of RAM, 16 8-bit registers (V0–VF), index register `I`, program counter `PC`, and a 16-level call stack.
  2. Allocate a 64x32 pixel monochrome framebuffer array.
  3. Execute a continuous fetch-decode-execute CPU cycle: fetch 16-bit opcodes from RAM, match opcode bitmasks, and update system state.
  4. Draw display graphics using bitwise XOR operations, setting collision flags in register `VF` when pixels are cleared.
* **Essential Documentation**: CHIP-8 Technical Reference Specifications.
* **Verification Check**: Load and successfully run classic CHIP-8 game ROM files (e.g., *Pong*, *Space Invaders*) at a smooth 60Hz cycle rate.

### Project 15: Tree-Walk Interpreter with Pratt Parser (Weeks 19–20)
* **Core Objective**: Parse programming code into syntax trees and execute expressions with dynamic scope.
* **Key Implementation Steps**:
  1. Implement a Lexer (Tokenizer) converting raw code strings into token streams with location metadata.
  2. Build a Pratt Top-Down Operator Precedence Parser to parse complex infix expressions into Abstract Syntax Trees (ASTs).
  3. Implement Environment structures handling lexical scoping, variable bindings, and function call frames.
  4. Execute statements by evaluating syntax tree nodes recursively across lexical scopes.
* **Essential Documentation**: Compilers: Principles, Techniques, and Tools (Dragon Book), Top Down Operator Precedence (Vaughan Pratt).
* **Verification Check**: Execute recursive math scripts (e.g., calculating Fibonacci sequences) and verify variable scope isolation.

### Project 16: Stack-Based Bytecode VM & Garbage Collector (Weeks 21–22 — S-Tier Boss)
* **Core Objective**: Compile AST nodes into linear VM bytecode instructions and manage memory with a mark-and-sweep collector.
* **Key Implementation Steps**:
  1. Design a Bytecode Compiler walking AST nodes to emit stack instructions (`PUSH`, `POP`, `ADD`, `CALL`, `RET`).
  2. Build a virtual machine execution loop maintaining an explicit value stack and instruction pointer (`IP`).
  3. Implement heap allocation structures tracking object references created during runtime execution.
  4. Implement a two-phase Mark-and-Sweep Garbage Collector:
     * **Mark Phase**: Traverse active stack frame root pointers and set mark bits on all reachable heap objects.
     * **Sweep Phase**: Iterate across the unallocated heap list, freeing unmarked objects and clearing mark bits on survivors.
* **Essential Documentation**: Crafting Interpreters (Robert Nystrom), Garbage Collection Algorithms.
* **Verification Check**: Execute tight allocation loops in the VM and verify through debug logs that memory usage remains stable during garbage collection cycles.

---

## 6. Phase 5: S+-Tier — Kernel Isolation, Distributed Consensus & Autonomous Systems (Weeks 23–26+)

**Pacing Target**: 1 to 3 Weeks per Project (15+ Hours/Week)  
**Primary Focus**: Operating system virtualization, Linux namespaces, zero-copy kernel pipelines, consensus protocol replication, and sandboxed AI agent harness environments.

### Project 17: Docker from Scratch — Linux Container Runtime (Week 23)
* **Core Objective**: Isolate processes using Linux kernel namespaces, root filesystem pivots, and resource control groups.
* **Key Implementation Steps**:
  1. Launch child processes using Linux `clone()` with isolation flags: `CLONE_NEWPID`, `CLONE_NEWNS`, `CLONE_NEWNET`, `CLONE_NEWUTS`.
  2. Isolate mount views using `pivot_root()` into an extracted Alpine Linux root directory.
  3. Mount target system pseudo-filesystems (`proc`, `sysfs`).
  4. Limit process resource boundaries (e.g., constraining RAM usage to 64MB) by creating control groups (`cgroups` v2) and writing limit parameters directly to `/sys/fs/cgroup/`.
* **Essential Documentation**: `man 2 clone`, `man 2 pivot_root`, `man 7 namespaces`, `man 7 cgroups`.
* **Verification Check**: Run `ps aux` inside the isolated container environment to verify PID 1 isolation and confirm memory caps enforce process termination upon breaching limits.

### Project 18: Kafka-Style Partitioned Commit Log (Week 24)
* **Core Objective**: Build a high-throughput, disk-backed partitioned messaging log utilizing zero-copy network kernel primitives.
* **Key Implementation Steps**:
  1. Structure partition logs into sequential 1GB data segment files paired with sparse index files mapping offsets to physical byte positions.
  2. Append incoming records sequentially to segment files with monotonic offsets.
  3. Memory-map index files using `mmap()` for rapid offset lookups.
  4. Implement consumer read handlers using the Linux `sendfile()` system call to transfer byte streams straight from the OS page cache to network sockets without copying memory into user space.
* **Essential Documentation**: Linux Zero-Copy `sendfile` Specifications, Apache Kafka Storage Architecture.
* **Verification Check**: Measure read throughput using `sendfile()` and verify maximum network interface utilization with minimal CPU usage.

### Project 19: Raft Distributed Consensus Engine (Week 25)
* **Core Objective**: Maintain replicated state consistency across distributed cluster nodes during network partitions and leader failures.
* **Key Implementation Steps**:
  1. Build a multi-node cluster communicating via RPC frames across five separate instances.
  2. Implement Raft cluster node roles (`Follower`, `Candidate`, `Leader`) and randomized election timeouts.
  3. Implement leader heartbeat mechanisms and Quorum log replication protocols requiring write validation from a majority of nodes before committing state changes.
  4. Simulate node crashes and network partitions to verify that remaining nodes conduct elections and resume log replication correctly.
* **Essential Documentation**: In Search of an Understandable Consensus Algorithm (Raft Paper by Diego Ongaro & John Ousterhout).
* **Verification Check**: Terminate the active cluster leader during write operations and verify that the remaining nodes elect a new leader without data loss.

### Project 20: Sandboxed Autonomous Coding Agent Harness (Week 26 — God Tier)
* **Core Objective**: Construct an autonomous coding loop that executes AI tool commands, applies code diffs inside container sandboxes, and resolves compiler errors.
* **Key Implementation Steps**:
  1. Implement a system execution loop reading streaming tool execution payloads from an LLM API interface.
  2. Parse file edit operations and apply unified code diffs to source files contained inside the isolated Project 17 Linux sandbox.
  3. Execute automated build and test runner commands inside the container sandbox, capturing stdout, stderr, and exit codes.
  4. Pass compiler or test error messages back into the LLM context loop automatically until tests pass cleanly.
* **Essential Documentation**: Container runtime APIs, automated testing harnesses, streaming JSON/RPC specifications.
* **Verification Check**: Provide the harness with a failing test suite and verify that it iteratively modifies sandbox code files until all tests execute successfully without human intervention.

---

## 7. Curriculum Schedule Summary & Portfolio Blueprint

### Overall 26-Week Schedule Overview

| Phase | Tier | Core System Focus | Projects | Target Weeks |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | **C-Tier** | Bits, Processes & System Calls | Huffman Compressor, Regex Engine, TCP Scanner, Unix Shell | Weeks 1–4 |
| **Phase 2** | **B-Tier** | Networking & Protocols | Packet Sniffer, HTTP/1.1 Server, Reverse Proxy, BitTorrent Client | Weeks 5–10 |
| **Phase 3** | **A-Tier** | Storage & Memory Engines | Malloc/Free, Redis Server, LSM-Tree Store, SQLite B-Tree | Weeks 11–16 |
| **Phase 4** | **S-Tier** | Compilers, VMs & Graphics | Ray Tracer, CHIP-8 Emulator, Pratt Interpreter, Bytecode VM & GC | Weeks 17–22 |
| **Phase 5** | **S+-Tier** | Kernel Isolation & Distributed | Container Runtime, Commit Log, Raft Engine, Coding Agent Harness | Weeks 23–26+ |

---

### Recommended Portfolio Showcase Strategy

Rather than filling a GitHub portfolio with superficial web applications, completing this curriculum yields five substantial, deep repositories that demonstrate software engineering mastery:

1. **`posix-shell-c`** *(Project 4)*: Demonstrates deep understanding of process isolation, POSIX system calls, signals, and pipeline file descriptor management.
2. **`bittorrent-client-tcp`** *(Project 8)*: Demonstrates network protocol mastery, binary wire parsing, concurrent peer management, and SHA-1 data validation.
3. **`sqlite-btree-storage`** *(Project 12)*: Proves mastery of raw memory layout, file page management, logarithmic search structures, and crash recovery.
4. **`bytecode-vm-gc`** *(Project 16)*: Demonstrates compiler design capabilities, AST construction, stack-based bytecode execution, and mark-and-sweep garbage collection algorithms.
5. **`container-runtime-go`** *(Project 17)*: Proves advanced Linux kernel knowledge, namespace virtualization, process isolation mechanics, and resource management with cgroups.

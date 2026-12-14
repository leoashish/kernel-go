# kernel-go — Learn Linux Kernel Internals by Building a Miniature OS from Scratch

> **One concept per day. One failing test at a time. All of it in Go.**

This project teaches you **operating systems from first principles** the way they should be learned: by *building* them.
You write the code, see it fail, make it pass, reflect on *why* it works — and then do it again the next day.

By the end you will have built every major subsystem of a real OS:

- the **console** (how anything gets printed before drivers exist)
- **syscall dispatch** (how user programs talk to the kernel)
- **processes** (what a "running program" actually is)
- the **scheduler + timer interrupt** (who runs and when)
- **context switching** (how the CPU jumps between tasks without data corruption)
- a **memory allocator** (how the kernel hands out RAM)
- the **virtual memory / paging layer** (how every process gets its own address space)
- a **file-descriptor table + VFS** (how `open`/`read`/`write`/`close` work end to end)
- **pipes** (how shell pipelines are implemented inside the kernel)
- **signals** (how `kill`, `Ctrl-C`, and software exceptions work)
- **mutexes + condition variables** (the primitives that make concurrency safe)
- the **page cache** (why Linux uses all your RAM and why that is good)
- an **ELF loader** (how the kernel starts a new program from a file on disk)
- a **shell** (the user-facing harness that ties it all together)

Each step is a **PRD + failing tests + stubs + hints + stretch challenges**. Everything that works in a real Linux kernel works here — just at a scale you can hold in your head.

---

## Why this shape?

A real Linux kernel is ~30 million lines. The **~400 lines of core logic** that every kernel shares are small enough to build in an afternoon each — if you approach them *one at a time*. That is what this project does.

| Shape | Why |
|---|---|
| **TDD (red-green-refactor)** | The tests are the spec. If your code makes them green, you got it right. No spec doc to misread. |
| **One package per concept** | The scheduler never reaches inside the memory allocator. The process table does not know about the console. This boundary is OS design, not Go style. |
| **Stubs, not blanks** | Every stub compiles and returns `todo.ErrNotImplemented`. You never spend time on boilerplate; you spend time on the idea. |
| **Collapsible hints** | Hints go from gentle nudge to nearly-explicit. The first one is conceptual; the last one shows the shape of the solution. Open them one at a time. |
| **`_solutions/`** | The reference solution is there for when you are genuinely stuck. Peeking prematurely robs you of the learning. |
| **Reflect section** | Writing your own explanation of *why* something works is what makes it stick. These questions are as important as the code. |

---

## Quick start

```bash
cd kernel-go
go version        # 1.22+
go test ./...     # all current tests pass
```

Work a step:

1. Read `docs/steps/step-NN-…md` — the PRD. Understand *why* before coding *how*.
2. Open the test file first. The tests are the contract.
3. Open the stub. The doc comment on each function repeats the requirements.
4. Run only your step: `go test ./internal/<package> -run StepNN -v`
5. When green: answer the **Reflect** questions in a notes file, try a **Stretch**, run `go vet ./...` and `gofmt -l .`.
6. `git commit -m "step NN: <what you learned>"`, then start the next step.

**Stuck?** Hints escalate from conceptual to explicit. Last resort:

```bash
bash scripts/apply-solution.sh 01    # macOS / Linux / Git Bash
.\scripts\apply-solution.ps1 01      # Windows PowerShell
```

> Steps build on each other. The scheduler's tests need the process table (Step 03). The VFS needs the file-descriptor table (Step 10). Don't skip.

---

## Full Roadmap

| # | Package | What you build | Core OS concept | Key Go ideas | Tests |
|---|---------|---------------|-----------------|-------------|:-----:|
| 01 | `console` | Kernel console: `Write`, `Writef`, log levels | Kernel output, `printk`, log-level filtering | `io.Writer`, `fmt`, error propagation | 5 ✅ |
| 02 | `syscall` | Syscall dispatch table: `write`, `exit`, `ENOSYS` | Syscall interface, user↔kernel boundary, errno | function tables, closures, sentinel errors | 6 ✅ |
| 03 | `process` | Process table: `fork`, `exec`, states | Process model, fork/exec semantics, PCB | structs, mutexes, value copy | 7 ✅ |
| 04 | `scheduler` | Timer interrupt + run queue | Interrupts, preemption, FIFO scheduling | channels, `time`, function callbacks | 5 ✅ |
| 05 | `cpu` | Context switch: save/restore registers | CPU context, kernel stack, task switch | stack frames, pointers | 4 ✅ |
| 06 | `memory` | Kernel heap: free-list allocator | Heap allocation, coalescing, fragmentation | slices, sorting | 4 ✅ |
| 07 | `kernel` | Mini boot: wiring it all together | Boot sequence, subsystem composition | dependency injection, integration | 1 ✅ |
| 08 | `process`/`scheduler`/`kernel` | Exit + teardown | Process lifecycle, zombie reaping | state machines | 3 ✅ |
| 09 | `vmem` | Virtual memory: page table + TLB simulation | Paging, address translation, page faults | maps, bit manipulation, page alignment | 6 |
| 10 | `fd` | File-descriptor table: `open`, `close`, `dup` | File abstraction, fd table, POSIX fd semantics | interfaces, tables, reference counting | 5 |
| 11 | `vfs` | Virtual filesystem: inode + dentry cache | VFS layer, fs-agnostic abstraction, namespace | interfaces, tree structures | 7 |
| 12 | `pipe` | Pipes: `pipe()`, read/write ends, blocking | IPC, ring buffers, blocking I/O, EOF | channels, sync, circular buffers | 5 |
| 13 | `signal` | Signals: `kill`, `sigaction`, delivery + masking | Async events, signal masking, handler safety | goroutines, atomics, bitmasks | 6 |
| 14 | `mutex` | Mutex + condition variable from scratch | Synchronisation primitives, priority inversion | `sync`, spinlocks, `Cond` semantics | 6 |
| 15 | `elf` | ELF loader: parse header + map segments | Program loading, segments, entry point, ASLR | `encoding/binary`, byte slices | 5 |

**35 tests in steps 01–08 (all implemented and passing). Steps 09–15 are the next arc (stubs provided).**

---

## What you'll learn, in order

### Arc 1 — The kernel skeleton (Steps 01–08)

**Step 01 — the console:**
Every kernel needs output *before* anything else exists. Before drivers, before memory management, before processes — the kernel needs a way to say "boot started". You will understand why the real Linux `printk` is level-gated (you don't want debug chatter from every kernel subsystem by default), why a "dropped" message must return `nil` rather than an error (dropping is intentional, not a failure), and what `io.Writer` has to do with hardware UARTs.

**Step 02 — syscalls:**
User programs run in *user space*. They cannot call kernel functions directly — that would be a security disaster. Instead, they issue a **syscall**: a special CPU instruction that switches to kernel mode and jumps to a fixed entry point. The kernel looks up the syscall number in a table and routes it to the right handler. You will build that dispatch table — the conceptual twin of the x86 `syscall` instruction path — and implement the kernel's first real "public API".

**Step 03 — processes:**
A "process" is not a program. A program is bytes on disk. A process is a **program counter + registers + state** tracked in a kernel data structure called the **Process Control Block (PCB)**. `fork` copies one entry (child inherits the parent's registers); `exec` replaces the entry point (new program, same process). Everything else — file tables, signals, memory maps — hangs off this record. You will understand why `fork` + `exec` is the UNIX way to start programs, and why Windows does it differently (`CreateProcess` = fork + exec combined).

**Step 04 — timer + scheduler:**
The CPU is never idle by accident. A hardware timer (HPET, APIC timer on x86) fires periodically — every 1–4ms on Linux. The interrupt handler wakes the scheduler, which picks the next process from the run queue. You build that interrupt→schedule loop from scratch. After this step, the word "preemption" will mean something concrete to you, and you'll understand why `sleep(1)` doesn't sleep for exactly 1 second.

**Step 05 — context switch:**
When the scheduler picks a new process it must save the current registers (the old process's execution state) and load the new ones. That is a **context switch**. The kernel switches stacks too — each process has its own kernel stack. This step demystifies the magic that lets your laptop run 300 processes while having 8 cores, and explains what `perf stat` means when it reports "context-switches".

**Step 06 — memory allocator:**
The kernel needs to carve memory dynamically for inodes, socket buffers, page tables, and struct task_struct entries. It cannot use `malloc` (that is a user-space concept). It needs its own heap — `kmalloc`. You will build a **free-list allocator**: keep a list of free memory blocks, hand out the first one that fits, coalesce adjacent free blocks on `free`. After this, you will understand *first-fit* vs. *best-fit* vs. *worst-fit*, what *external fragmentation* is, and why Linux uses a slab allocator (Step 06's stretch) instead.

**Step 07 — mini boot:**
All of the above wired into one kernel that boots, runs one process, and prints one line. The magic is that it already works — because each piece was tested in isolation. This is the **architecture payoff**: composition of well-tested subsystems just works. After this step you understand why Linux's boot sequence (BIOS → bootloader → `start_kernel()` → `init`) follows exactly this shape.

**Step 08 — exit/teardown:**
A process that finishes must leave cleanly. You will mark it `Exited`, make the scheduler skip exited processes, and have the kernel detect the exit and tear down the process entry. This completes the **process lifecycle**: `fork` → `exec` → run → `exit` → teardown. After this you will understand what a **zombie process** is (exited but not yet reaped), and why `wait()` exists.

---

### Arc 2 — Memory, Files, and IPC (Steps 09–15)

**Step 09 — virtual memory:**
Every process thinks it owns all of RAM. That is a lie the kernel tells using **page tables**. Physical addresses are real hardware addresses; virtual addresses are what every user program sees. The MMU (Memory Management Unit) translates between them using a multi-level page table. When a translation fails (the page isn't mapped), the CPU raises a **page fault** — the kernel's page-fault handler then decides what to do (map a new page, grow the stack, send SIGSEGV, …). You will implement a simple two-level page table, `mmap`, and a basic page-fault handler. After this, `virtual address`, `physical address`, `page fault`, `TLB`, and `demand paging` will all be concrete ideas.

**Step 10 — file descriptors:**
From the user's perspective, everything is a file. A socket is a file. A pipe is a file. A device is a file. The file descriptor (fd) is an integer that the kernel maps to an **open file description** (the actual state of an open file: position, mode, reference count). You will build the fd table: the per-process array that maps integers (0 = stdin, 1 = stdout, 2 = stderr, 3+ = everything else) to open file objects. `open` allocates the lowest free slot; `close` frees it; `dup` copies a slot. After this, you will understand why fd 0/1/2 survive `exec`, why `close-on-exec` exists, and what happens to fds after `fork`.

**Step 11 — VFS + inode:**
A filesystem is a name → data mapping. Linux supports ext4, btrfs, tmpfs, procfs, sysfs — all through *one* interface: the **VFS (Virtual File System)**. The VFS defines the interface; each concrete filesystem implements it. The core objects are:
- **inode**: metadata for one file or directory (permissions, size, timestamps, data pointers) — no name.
- **dentry**: one component of a path (`/usr/bin/ls` → three dentries) — name → inode.
- **superblock**: metadata about the mounted filesystem.
You will implement a minimal in-memory filesystem with these three objects. After this, `stat`, `readdir`, hardlinks, symlinks, and mount points will all make sense.

**Step 12 — pipes:**
A pipe is a kernel-managed **ring buffer** with two ends: a write end and a read end. `write()` on the write end appends bytes; `read()` on the read end consumes them. When the buffer is full, `write` blocks; when it is empty, `read` blocks. EOF is signalled when all write ends are closed. This is how shell pipelines work: `ls | grep foo` creates one pipe, forks twice, and wires stdout of `ls` to the write end and stdin of `grep` to the read end. You will implement the pipe buffer and understand why pipes are unidirectional, why they have a fixed buffer size (usually 64 KiB on Linux), and what `SIGPIPE` is.

**Step 13 — signals:**
`Ctrl-C` sends `SIGINT`. `kill -9` sends `SIGKILL`. Both are **asynchronous events** delivered to a process. The kernel maintains a pending signal bitmask per process; at every return from a syscall or interrupt, it checks whether a signal is pending and delivers it. You will implement signal delivery (setting the pending bit), `sigaction`-style handler registration, signal masking (`sigprocmask`), and the difference between synchronous signals (SIGSEGV from a bad pointer) and asynchronous ones (SIGINT from the terminal). After this, you will understand why signal handlers cannot call `malloc`, what async-signal-safe means, and why `signal()` is deprecated in favour of `sigaction`.

**Step 14 — mutex + condition variable:**
Two processes writing to shared memory at the same time corrupt each other's data. A **spinlock** prevents this but wastes CPU spinning. A **mutex** sleeps instead of spinning — the kernel parks the waiting thread and wakes it when the lock is released. A **condition variable** lets a thread sleep until a predicate becomes true (`queue is non-empty`, `flag is set`). You will implement both from first principles (using Go's `sync` package as the backing mechanism), and understand why `pthread_mutex_lock` / `pthread_cond_wait` exist, what a **spurious wakeup** is, and why the canonical `cond.Wait()` pattern always lives inside a `for` loop.

**Step 15 — ELF loader:**
When you type `./hello`, here is what actually happens:
1. The shell calls `execve("./hello", ...)`.
2. The kernel opens the file and reads the first 16 bytes — the ELF magic number.
3. It reads the program headers, which describe the **segments** (`.text`, `.data`, `.bss`).
4. It maps each segment into the process's virtual address space.
5. It sets the program counter to the **entry point** (`e_entry` in the ELF header).
6. The kernel returns to user space — at the entry point.
You will parse a real ELF64 header, extract program headers, simulate the mapping (since we don't have real mmap in this miniature), and produce the entry point. After this, `objdump -f`, `readelf -h`, `ldd`, and `LD_PRELOAD` will all be clear.

---

## Project layout

```
kernel-go/
├── README.md
├── go.mod
├── docs/
│   └── steps/              # PRDs — one per step
│       ├── step-01-the-console.md
│       ├── step-02-syscall-dispatch.md
│       ├── step-03-processes.md
│       ├── step-04-timer-scheduler.md
│       ├── step-05-context-switch.md
│       ├── step-06-memory.md
│       ├── step-07-mini-boot.md
│       ├── step-08-exit-teardown.md
│       ├── step-09-virtual-memory.md        ← NEW
│       ├── step-10-file-descriptors.md      ← NEW
│       ├── step-11-vfs-inode.md             ← NEW
│       ├── step-12-pipes.md                 ← NEW
│       ├── step-13-signals.md               ← NEW
│       ├── step-14-mutex-condvar.md         ← NEW
│       └── step-15-elf-loader.md            ← NEW
├── internal/
│   ├── todo/           # ErrNotImplemented sentinel
│   ├── console/        # step 01
│   ├── syscall/        # step 02
│   ├── process/        # step 03 + 08
│   ├── scheduler/      # step 04 + 08
│   ├── cpu/            # step 05
│   ├── memory/         # step 06
│   ├── kernel/         # step 07 + 08
│   ├── vmem/           # step 09 ← NEW
│   ├── fd/             # step 10 ← NEW
│   ├── vfs/            # step 11 ← NEW
│   ├── pipe/           # step 12 ← NEW
│   ├── signal/         # step 13 ← NEW
│   ├── mutex/          # step 14 ← NEW
│   └── elf/            # step 15 ← NEW
├── _solutions/         # reference solutions (Go tool ignores _ prefixes)
│   └── step01/ … step15/
└── scripts/
    ├── apply-solution.sh
    └── apply-solution.ps1
```

**Why `_solutions/`?** The Go tool ignores directories whose names start with `_`, so `go test ./...` and `go vet ./...` never try to compile the reference solutions as packages.

---

## Ground rules

- **Don't edit tests to make them pass.** A failing test is information, not an inconvenience.
- **Resist peeking at `_solutions/`** until your implementation is green.
- **Run `go vet ./...` and `gofmt -l .` before every commit.** Both are part of the "done" criteria for every step.
- **Write your Reflect answers in a notes file.** The discipline of writing *why* is what makes OS knowledge stick. Vague understanding becomes solid understanding when you try to explain it.
- **Build cumulatively.** Step 09 needs the process table from Step 03. If you skip, the concept gaps will show up as confusion.
- **Commit after each step.** `git log` becomes your personal textbook of everything you've learned.

---

## Going deeper — Linux source pointers

After completing a step, compare your design with the real Linux source. The concepts are identical; the production code adds error paths, locking, hardware portability, and performance.

| Step | Linux source file(s) to read |
|---|---|
| 01 | `kernel/printk/printk.c` — `printk()`, `vprintk_emit()`, log-level macros |
| 02 | `arch/x86/entry/syscalls/syscall_64.tbl`, `kernel/sys.c`, `arch/x86/entry/entry_64.S` |
| 03 | `kernel/fork.c` — `copy_process()`, `do_execve()`, `struct task_struct` |
| 04 | `kernel/sched/core.c` — `schedule()`, `pick_next_task()`, `__schedule()` |
| 05 | `arch/x86/kernel/process_64.c` — `__switch_to()`, `switch_to` macro |
| 06 | `mm/slab.c` or `mm/slub.c` — `kmalloc()`, `kfree()`, slab caches |
| 07 | `init/main.c` — `start_kernel()`, the real boot sequence |
| 08 | `kernel/exit.c` — `do_exit()`, `wait_consider_task()`, zombie processes |
| 09 | `mm/memory.c` — `handle_mm_fault()`, `__do_page_fault()`, `pgd_t`, `pte_t` |
| 10 | `fs/file.c` — `get_unused_fd_flags()`, `__fd_install()`, `struct fdtable` |
| 11 | `fs/inode.c`, `fs/dcache.c` — `iget_locked()`, `d_lookup()`, `struct inode` |
| 12 | `fs/pipe.c` — `pipe_write()`, `pipe_read()`, `struct pipe_inode_info` |
| 13 | `kernel/signal.c` — `do_send_sig_info()`, `get_signal()`, `sigaction` |
| 14 | `kernel/futex/` — the futex fast path, `FUTEX_WAIT`, `FUTEX_WAKE` |
| 15 | `fs/binfmt_elf.c` — `load_elf_binary()`, `load_elf_phdrs()` |

---

## How this project was built

- **Starting state**: all step tests fail cleanly — no panics, no hangs, no compile errors in stub packages.
- **Solved state** (steps 01–08, `_solutions/step01`…`step08` applied cumulatively): all 35 tests pass under `-race` with `go vet` and `gofmt` clean.
- **Steps 09–15**: stubs provided, solutions forthcoming as the arc is worked through.

---

## License

MIT — learn stuff, build things, understand your machine.

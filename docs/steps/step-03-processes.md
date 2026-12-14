# Step 03 — Processes: process table, `fork`, `exec`

| | |
|---|---|
| **Build** | `internal/process/process.go` — the process table + fork/exec |
| **Tests** | `internal/process/process_test.go` — 7 tests |
| **Run** | `go test ./internal/process -run Step03 -v` |
| **You'll learn** | PCB design, fork/exec semantics, process states, concurrent process tables |
| **Time** | ~60–90 min |
| **Linux analogue** | `kernel/fork.c` — `copy_process()`, `do_execve()`, `struct task_struct` |

---

## 1. The story

The kernel is useless without things to run. A **process** is not a program. A program is bytes sitting on disk — an ELF file, a script, a binary. A process is a *running instance* of a program: it has its own registers, its own program counter, its own state, and its own slice of the CPU's time.

The kernel tracks all living processes in a **process table** — a data structure that maps process IDs (PIDs) to **Process Control Blocks (PCBs)**. In Linux, the PCB is `struct task_struct` in `include/linux/sched.h` — it is ~700 fields long and contains everything the kernel knows about a process: memory mappings, open files, signal handlers, scheduler data, security context, and much more.

Ours is tiny by comparison: a PID, some registers (PC + GPRs), and a state. But the *relationships* between `fork`, `exec`, and the table are identical to Linux.

### Why `fork` and `exec` are separate

This is one of the most surprising design decisions in UNIX, and one of the most important to understand.

`fork()` creates a copy of the calling process. The child gets:
- A **new PID** (it is a new process).
- A **copy of the parent's registers** (including the program counter — it resumes from the same point).
- A copy of the parent's memory (or, in real Linux, copy-on-write pages).

`exec()` replaces the calling process's address space with a new program. The PID stays the same, but everything else changes: new registers, new PC (the program's entry point), new memory.

The separation is *powerful*:
- The shell calls `fork()` to get a child.
- The child can then `dup2(pipe[1], STDOUT_FILENO)` to wire up I/O.
- Then the child calls `exec()` to run the new program.
- The I/O wiring survives `exec()` — it was set up between `fork` and `exec`.

You cannot do this with a combined `spawn(program, args)` function. The gap between `fork` and `exec` is where pipelines, redirections, `setuid`, and `chroot` all happen.

---

## 2. Concept corner

### The Process Control Block (PCB)

In a real kernel, the PCB (`struct task_struct`) contains:
- **Scheduling info**: priority, CPU time used, run queue membership.
- **Memory info**: page table pointer (`mm_struct`), kernel stack.
- **File info**: open file descriptor table, current working directory.
- **Signal info**: pending signals, signal handlers, blocked signals.
- **Identity**: PID, PPID, UID, GID, capabilities.
- **State**: running, sleeping, stopped, zombie.

Our miniature PCB has: PID, registers (PC + 8 GPRs), and state. That is enough to implement the core mechanics.

### Process states

A process moves through states during its life:

```
         fork()
           │
           ▼
         Ready ──► Running ──► (exit)
           ▲           │          │
           │       preempt        ▼
           └──────────┘        Exited
```

- **Ready**: the process is waiting to be scheduled. It has everything it needs to run; the CPU just isn't running it right now.
- **Running**: the process owns a CPU core right now.
- **Exited**: the process has called `exit()`. Its resources are being cleaned up. (In real Linux, this is briefly "zombie" until the parent calls `wait()`.)

### Why does `fork` copy registers?

Because the child needs to start running *somewhere*. The child resumes from the same instruction that `fork` was called from — the one after the syscall return. The child sees `fork()` return 0 (child) while the parent sees the child's PID. This is possible because both have the same register state at the moment of fork — the child then diverges.

### Concurrent access

The process table must be **safe for concurrent use**. Interrupt handlers, schedulers, and system calls all look up processes concurrently. In Linux this is handled with complex RCU (Read-Copy-Update) locking. In our miniature: a simple `sync.Mutex`.

---

## 3. Requirements

Implement in `internal/process/process.go`:

| Piece | Behaviour |
|---|---|
| `Create(pid int, regs Registers) error` | Add a new process with the given PID and registers, state `Ready`. Error `ErrProcessExists` if the PID is already in the table. |
| `Fork(childPid int, parent *Process) error` | Create a child with PID `childPid`, copying `parent`'s registers, state `Ready`. Error `ErrNoSuchProcess` if parent is nil or not in the table. Error `ErrProcessExists` if `childPid` is taken. |
| `Get(pid int) (*Process, error)` | Return the process with the given PID. Error `ErrNoSuchProcess` if not found. |
| `Exec(pid int, entry uint64) error` | Set the process's `Regs.PC = entry` and state to `Ready`. Error `ErrNoSuchProcess` if not found. |

**All mutations must be guarded by a `sync.Mutex` — the table must be safe for concurrent use.**

**States to define:** `Ready`, `Running`, `Exited`.

**Errors to define:** `ErrProcessExists`, `ErrNoSuchProcess`.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step03_CreateStoresRegisters` | `Create` stores the registers; `Get` returns them; state is `Ready` |
| `Step03_CreateDuplicatePid` | `Create` twice with same PID → `ErrProcessExists` |
| `Step03_ForkCopiesRegs` | `Fork` gives child a copy of parent's registers, different PID, state `Ready` |
| `Step03_ForkNilParent` | `Fork` with nil parent → `ErrNoSuchProcess` |
| `Step03_GetUnknownPid` | `Get` of unregistered PID → `ErrNoSuchProcess` |
| `Step03_ExecSetsPC` | `Exec(pid, 0xDEAD)` → `Get(pid).Regs.PC == 0xDEAD`, state `Ready` |
| `Step03_ExecUnknownPid` | `Exec` on unregistered PID → `ErrNoSuchProcess` |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the table structure</summary>

A `ProcessTable` with an unexported `map[int]*Process` and a `sync.Mutex`.

```go
type ProcessTable struct {
    mu    sync.Mutex
    procs map[int]*Process
}
```

Always lock the mutex before reading or writing the map.

</details>

<details><summary>Hint 2 — the Process and Registers types</summary>

```go
type State int
const (
    Ready   State = iota
    Running
    Exited
)

type Registers struct {
    PC   uint64
    GPRs [8]uint64
}

type Process struct {
    PID   int
    State State
    Regs  Registers
}
```

</details>

<details><summary>Hint 3 — Fork copies by value</summary>

When you copy registers, do it as a **value copy** (not a pointer copy). This is what `fork` does in real OS: the child gets its own copy of the registers that it can modify independently.

```go
childRegs := parent.Regs   // value copy
```

</details>

<details><summary>Hint 4 — Exec just sets PC</summary>

```go
func (t *ProcessTable) Exec(pid int, entry uint64) error {
    t.mu.Lock()
    defer t.mu.Unlock()
    p, ok := t.procs[pid]
    if !ok { return ErrNoSuchProcess }
    p.Regs.PC = entry
    p.State = Ready
    return nil
}
```

</details>

---

## 6. Stretch challenges

1. **`Kill(pid int) error`** — mark a process `Exited`. The scheduler will stop scheduling it (you will wire this in Step 08). This is the kernel side of `SIGKILL`.
2. **`List() []int`** — return the list of live PIDs in sorted order. This is the kernel side of `/proc` enumeration.
3. **Copy-on-write simulation.** Instead of eagerly copying all registers on `fork`, mark the child's memory as "shared with parent" and copy lazily when modified. (In real Linux this is the fundamental memory efficiency of `fork`.)
4. **PPID tracking.** Add a `ParentPID int` field to `Process`. `Fork` sets `child.ParentPID = parent.PID`. Now you can traverse the process tree like `ps -ef` does.

---

## 7. Reflect — write your answers in a notes file

1. Why does `fork` copy the entire register state into the child? What would happen if the child started with zeroed registers?
2. Why does the child start in state `Ready` and not `Running`? Who decides when it actually runs?
3. Why is `fork` + `exec` more powerful than a single `spawn` syscall? Can you think of a real-world scenario where the gap between `fork` and `exec` is essential? (Hint: shell pipelines.)
4. Why must the process table be protected by a mutex? What would go wrong if two goroutines both called `Create` concurrently without locking?
5. In Linux, `fork` uses **copy-on-write** (COW) instead of eagerly copying memory. Why? What is the trade-off?

---

## 8. Done when

```bash
go test ./internal/process -run Step03 -race -v   # all 7 pass
go vet ./...
gofmt -l .
```

Compare with `_solutions/step03/`.

---

## 9. Next

**Step 04 — the timer interrupt and the scheduler.** Now that processes exist, something must decide which one runs next and for how long. That is the scheduler — and it needs a hardware timer to interrupt the running process and give control to the kernel.

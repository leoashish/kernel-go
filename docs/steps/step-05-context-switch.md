# Step 05 — Context switch: save and restore the CPU context

| | |
|---|---|
| **Build** | `internal/cpu/cpu.go` — `Save`, `Restore`, `Switch` |
| **Tests** | `internal/cpu/cpu_test.go` — 4 tests |
| **Run** | `go test ./internal/cpu -run Step05 -v` |
| **You'll learn** | CPU context, kernel stack, register save/restore, the mechanics of task switching |
| **Time** | ~30–45 min |
| **Linux analogue** | `arch/x86/kernel/process_64.c` — `__switch_to()`, the `switch_to` macro |

---

## 1. The story

The scheduler has decided: process B runs next. But process A is currently running — its registers are live in the CPU. How does the CPU move to process B without corrupting A?

The answer is the **context switch**: a carefully ordered sequence of saves and restores.

1. **Save A's context**: capture all CPU registers (instruction pointer, stack pointer, general-purpose registers, flags register) and store them in A's PCB.
2. **Switch the kernel stack**: each process has its own kernel stack. The CPU's stack pointer (`%rsp`) switches to B's kernel stack.
3. **Restore B's context**: load B's saved registers back into the CPU.
4. **Return**: the CPU is now executing B's code from where B left off.

This is the moment when multiple processes truly coexist on one CPU. Each process thinks it has exclusive access to the CPU — because every time it runs, its registers are exactly as it left them.

In real x86-64 Linux, this is done in `__switch_to()` in assembly. It is about 50 lines of carefully ordered assembly that saves/restores the integer registers and switches the stack. Our miniature simulates this in Go with a package-level `current` variable.

---

## 2. Concept corner

### What is a "context"?

A context is the complete state of one execution thread at one moment in time. On x86-64, the integer context includes:
- **RIP** (instruction pointer — what instruction runs next).
- **RSP** (stack pointer — where the stack currently is).
- **RFLAGS** (the flags register — results of comparisons, interrupt enable bit).
- **RAX, RBX, RCX, RDX, RSI, RDI, RBP, R8–R15** (general-purpose registers).

There is also floating-point/SIMD context (x87, SSE, AVX), but that is usually saved lazily (only when the FPU was used).

Our miniature simplifies to: `{Process *process.Process, Regs process.Registers}`.

### The kernel stack

Each process has *two* stacks:
- A **user stack** (the one your Go/C/Python program's function calls use).
- A **kernel stack** (a private stack the kernel uses when handling syscalls and interrupts on behalf of this process).

The kernel stack is crucial for security and isolation. When a user process makes a syscall, the CPU switches to the kernel stack automatically (via the TSS on x86). This means kernel code is never on the user stack — which the user program can arbitrarily corrupt.

### Why does context switching cost time?

Each context switch involves:
1. Saving ~16 registers.
2. Switching stacks.
3. Restoring ~16 registers.
4. Flushing the CPU pipeline (the instruction cache is now pointing at different code).
5. TLB flushes (if you switch address spaces, too).

On a modern CPU a context switch takes ~1–10 microseconds. Linux context-switches are reported by `perf stat` as `cs` (context-switches). Too many = your program is spending time switching instead of doing work.

### Save → Restore vs. Switch

- `Save()`: take a snapshot of the current context. Returns it.
- `Restore(c)`: load a previously-saved context. Returns it as the new current.
- `Switch(c)`: save the current context *and* restore `c` in one atomic operation. Returns the old context (so you can switch back later).

`Switch` is what the scheduler calls: `prev := Switch(nextContext)`. When it wants to switch back: `Switch(prev)`.

---

## 3. Requirements

Implement in `internal/cpu/cpu.go`:

| Piece | Behaviour |
|---|---|
| `Context` struct | `{Process *process.Process, Regs process.Registers}` — GIVEN (provided in skeleton). |
| `var current Context` | The global "currently running context" — GIVEN. |
| `Save() Context` | Snapshot `current` and return it. |
| `Restore(c Context) Context` | Set `current = c`; return `c`. |
| `Switch(c Context) Context` | Atomically: save `current` as `prev`, set `current = c`, return `prev`. |

> **Note:** `Context`, `current`, `Save`, `Restore`, and `Switch` are all provided in the skeleton — this step is about understanding what they do and making the tests pass by verifying the behaviour of each function. Read the tests carefully; they tell you exactly what the invariants are.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step05_SaveCaptures` | `Save()` returns a snapshot of the current context |
| `Step05_RestoreLoads` | `Restore(c)` makes `c` the current context |
| `Step05_SwitchSwaps` | `Switch(c)` returns the old context and makes `c` current |
| `Step05_SwitchRoundTrip` | `prev := Switch(a); Switch(prev)` → original context restored |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — Save is a snapshot</summary>

```go
func Save() Context {
    current = Context{Process: current.Process, Regs: current.Regs}
    return current
}
```

Or simply: `return current` (since `current` is already the latest state).

</details>

<details><summary>Hint 2 — Switch is save-then-restore</summary>

```go
func Switch(c Context) Context {
    prev := current   // save
    current = c       // restore
    return prev       // return the saved context so the caller can switch back
}
```

This is the critical pattern: return `prev` so the caller can eventually switch back. This is how the scheduler saves the outgoing process's context.

</details>

<details><summary>Hint 3 — the round-trip test</summary>

```go
// set current to some initial context
initial := current

a := Context{...}
prev := Switch(a)       // switch to a, prev = initial
Switch(prev)             // switch back to initial
// current should now equal initial
```

The key is that `Switch` returns the displaced context.

</details>

---

## 6. How a real context switch works (deeper dive)

Here is `__switch_to` simplified to its essence, in pseudo-assembly:

```asm
__switch_to(prev, next):
    // Save prev's registers
    mov [prev.rsp], rsp
    mov [prev.rbp], rbp
    // ... save r12–r15, rbx (callee-saved registers)

    // Switch kernel stacks
    mov rsp, [next.rsp]
    mov rbp, [next.rbp]
    // ... restore r12–r15, rbx

    // The return address at [rsp] is next's saved RIP
    ret   // jumps to wherever 'next' was when it was last switched out
```

The magic is that `ret` pops the return address from the *new* stack — which is `next`'s last saved RIP. So `__switch_to` literally "returns to" the new process.

Our Go version simulates this with a struct assignment instead of assembly register saves. The concept is identical.

---

## 7. Stretch challenges

1. **Thread-local storage simulation.** Add a `TLS map[string]any` field to `Context`. `Switch` should not copy TLS between contexts — each context owns its own TLS. This is how pthreads' `pthread_key_t` works.
2. **Context statistics.** Track how many times `Switch` has been called globally (a monotonic counter). This is what `perf stat` counts as `context-switches`.
3. **Voluntary vs. involuntary switches.** Add a `voluntary bool` parameter to `Switch`. Voluntary switches (process called `yield()` or `sleep()`) vs. involuntary (preempted by timer interrupt) are tracked separately by Linux's scheduler.

---

## 8. Reflect — write your answers in a notes file

1. What would happen if the kernel forgot to save the registers before switching to the next process? Give a concrete example of the corruption that would result.
2. Why does each process need its own *kernel* stack, in addition to its user-space stack?
3. A context switch on a modern CPU costs ~1–10 μs. If your program does 100,000 context switches per second, how much CPU time is lost to switching? Is this a problem?
4. Why does `Switch` return the displaced context rather than just discarding it? When does the caller need it?
5. In a real kernel, the context switch also potentially switches the **address space** (the page table). Why? When does the kernel *not* need to switch the page table on a context switch?

---

## 9. Done when

```bash
go test ./internal/cpu -run Step05 -race -v   # all 4 pass
go vet ./...
gofmt -l .
```

Compare with `_solutions/step05/`.

---

## 10. Next

**Step 06 — the kernel heap allocator.** The kernel needs dynamic memory for all its data structures (PCBs, file tables, inode caches, socket buffers). It cannot call `malloc` — it needs its own heap allocator. You will build a free-list allocator from scratch.

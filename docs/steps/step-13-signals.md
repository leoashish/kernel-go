# Step 13 — Signals: asynchronous events, delivery, and masking

| | |
|---|---|
| **Build** | `internal/signal/signal.go` — `SignalSet`, `Table`, `Send`, `Deliver` |
| **Tests** | `internal/signal/signal_test.go` — 6 tests |
| **Run** | `go test ./internal/signal -run Step13 -v` |
| **You'll learn** | signal numbers, pending/masked sets, sigaction, synchronous vs async signals, async-signal-safety |
| **Time** | ~60–75 min |
| **Linux analogue** | `kernel/signal.c` — `do_send_sig_info()`, `get_signal()`, `handle_signal()` |

---

## 1. The story

A process is running. Suddenly: `Ctrl-C`. The terminal driver notices the interrupt character and sends **SIGINT** to the foreground process group. The process stops what it is doing, runs its signal handler (or terminates by default), and then — if it survived — resumes where it left off.

This is **asynchronous** communication: the signal arrives at an arbitrary point during the process's execution, completely outside its control. The process did not call a function; the kernel *injected* control flow into it.

Signals are the kernel's mechanism for delivering exceptional events to processes:

| Signal | Number | Default action | Typical source |
|--------|--------|----------------|----------------|
| SIGHUP | 1 | Terminate | Terminal disconnected |
| SIGINT | 2 | Terminate | Ctrl-C |
| SIGQUIT | 3 | Core dump | Ctrl-\ |
| SIGKILL | 9 | Terminate (uncatchable) | `kill -9` |
| SIGSEGV | 11 | Core dump | Bad memory access |
| SIGPIPE | 13 | Terminate | Write to closed pipe |
| SIGALRM | 14 | Terminate | `alarm()` timer expired |
| SIGTERM | 15 | Terminate | `kill` (default) |
| SIGCHLD | 17 | Ignore | Child terminated |
| SIGSTOP | 19 | Stop (uncatchable) | `Ctrl-Z`, `kill -STOP` |
| SIGUSR1/2 | 10/12 | Terminate | User-defined |

---

## 2. Concept corner

### Signal delivery model

Each process has three signal-related bitmasks (one bit per signal, signals are numbered 1–64):

- **Pending set**: signals that have been sent but not yet delivered (processed). `send(SIGINT)` sets bit 2.
- **Blocked set** (signal mask): signals that the process has explicitly blocked. A pending blocked signal is not delivered until unblocked. `sigprocmask(SIG_BLOCK, {SIGINT}, ...)` sets bit 2 in the blocked set.
- **Action table**: what to do when each signal is delivered — `SIG_DFL` (default), `SIG_IGN` (ignore), or a user function pointer (`sigaction`).

Delivery happens at **safe points**: the return from a syscall or interrupt. The kernel checks:
```
pending & ~blocked → deliver these signals
```

For each deliverable signal:
1. If the action is `SIG_DFL`: take the default action (usually terminate or stop).
2. If the action is `SIG_IGN`: discard the signal.
3. If the action is a function: set up the user-space stack frame to call the handler, then return to user space. After the handler returns, the process resumes where it was interrupted.

### Synchronous vs. asynchronous signals

- **Synchronous signals** are caused by the current instruction: `SIGSEGV` (bad memory access), `SIGFPE` (divide by zero), `SIGILL` (illegal instruction). They are always delivered immediately to the faulting process. They cannot be deferred.
- **Asynchronous signals** arrive from outside: `SIGINT` from the keyboard, `SIGTERM` from another process, `SIGALRM` from a timer. They are queued in the pending set and delivered at the next safe point.

### Async-signal-safe

A signal handler can interrupt the process at *any* instruction — including in the middle of `malloc`. If the handler also calls `malloc`, and `malloc` uses global state (a lock, a pointer), **deadlock** or **data corruption** results.

The POSIX `async-signal-safe` list specifies which functions are safe to call from a signal handler: `write`, `read`, `signal`, `raise`, `_exit`, and a few others. Notably absent: `printf`, `malloc`, `free`, `pthread_mutex_lock`.

The correct pattern for complex signal handlers: set a global `volatile sig_atomic_t` flag in the handler; check the flag in the main loop.

### `SIGKILL` and `SIGSTOP` — the uncatchable signals

`SIGKILL` (9) and `SIGSTOP` (19) cannot be caught, blocked, or ignored. The kernel delivers them unconditionally. This is the last resort for killing a misbehaving process. If `kill -9` doesn't work, the process is in an uninterruptible sleep (`D` state in `ps`) — usually waiting on I/O from a hung NFS server.

---

## 3. Requirements

Implement in `internal/signal/signal.go`:

| Piece | Behaviour |
|---|---|
| `type Signal int` | Signal number (1–31 for standard signals). |
| `type SignalSet uint32` | Bitmask of signals. `Add(sig)`, `Remove(sig)`, `Has(sig) bool`, `Empty() bool`. |
| `type Action int` | `ActDefault`, `ActIgnore`, `ActHandle` (custom handler). |
| `type Handler func(sig Signal)` | A signal handler function. |
| `NewTable() *Table` | A per-process signal table: pending set, blocked set, action table. |
| `Table.Send(sig Signal)` | Add `sig` to the pending set. If `sig == SIGKILL` or `sig == SIGSTOP`, do not block (always pending). |
| `Table.Block(mask SignalSet)` | Add all signals in `mask` to the blocked set. `SIGKILL` and `SIGSTOP` cannot be blocked. |
| `Table.Unblock(mask SignalSet)` | Remove signals in `mask` from the blocked set. |
| `Table.Register(sig Signal, h Handler)` | Register a custom handler for `sig`. |
| `Table.Deliver() []Signal` | Return all pending, unblocked signals; clear them from the pending set. This simulates what the kernel does on return from a syscall. |

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step13_SendAndDeliver` | `Send(SIGINT)` → `Deliver()` returns `[SIGINT]` |
| `Step13_BlockedNotDelivered` | `Block({SIGINT})` → `Send(SIGINT)` → `Deliver()` returns `[]` |
| `Step13_UnblockDelivers` | Block, send, unblock → `Deliver()` returns the signal |
| `Step13_SIGKILLUnblockable` | `Block({SIGKILL})` → `Send(SIGKILL)` → `Deliver()` returns `[SIGKILL]` |
| `Step13_MultipleSignals` | `Send(SIGUSR1)` + `Send(SIGUSR2)` → `Deliver()` returns both |
| `Step13_RegisterHandler` | Register handler for SIGUSR1 → `Deliver()` calls the handler |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — SignalSet as a bitmask</summary>

```go
type SignalSet uint32

func (s *SignalSet) Add(sig Signal)         { *s |= 1 << (sig - 1) }
func (s *SignalSet) Remove(sig Signal)      { *s &^= 1 << (sig - 1) }
func (s SignalSet) Has(sig Signal) bool     { return s&(1<<(sig-1)) != 0 }
func (s SignalSet) Empty() bool             { return s == 0 }
```

Signal numbers start at 1; shift by `sig - 1` to put signal 1 in bit 0.

</details>

<details><summary>Hint 2 — the Table structure</summary>

```go
type Table struct {
    mu       sync.Mutex
    pending  SignalSet
    blocked  SignalSet
    handlers [32]Handler   // indexed by signal number - 1
}
```

</details>

<details><summary>Hint 3 — Block: cannot block SIGKILL/SIGSTOP</summary>

```go
const uncatchable = SignalSet(1<<(SIGKILL-1) | 1<<(SIGSTOP-1))

func (t *Table) Block(mask SignalSet) {
    t.mu.Lock()
    defer t.mu.Unlock()
    t.blocked |= mask &^ uncatchable   // remove SIGKILL/SIGSTOP from mask before OR-ing
}
```

</details>

<details><summary>Hint 4 — Deliver</summary>

```go
func (t *Table) Deliver() []Signal {
    t.mu.Lock()
    defer t.mu.Unlock()
    deliverable := t.pending &^ t.blocked
    t.pending &^= deliverable
    var out []Signal
    for sig := Signal(1); sig <= 31; sig++ {
        if deliverable.Has(sig) {
            out = append(out, sig)
            if h := t.handlers[sig-1]; h != nil {
                h(sig)
            }
        }
    }
    return out
}
```

</details>

---

## 6. Stretch challenges

1. **Real-time signals.** Add support for signals 32–64 (POSIX real-time signals). Unlike standard signals, real-time signals queue — if you send SIGRTMIN three times, it is delivered three times. Use a `[]Signal` queue instead of a bitmask for RT signals.
2. **`sigaction` struct.** Replace the `Handler` function with a full `sigaction`-equivalent: `{handler func(Signal), flags int, mask SignalSet}`. The `mask` is *additionally* blocked while the handler runs (Linux `sa_mask`).
3. **Signal stack (`sigaltstack`).** Signal handlers run on a separate stack to prevent stack overflow (the signal might arrive when the stack is nearly full). Simulate this by swapping a "signal stack" pointer before calling the handler.
4. **Pending signal count (`sigpending`).** Add `Pending() SignalSet` that returns the current pending set. User programs can call `sigpending` to check without consuming the signals.

---

## 7. Reflect — write your answers in a notes file

1. What is the difference between a **synchronous** signal (like `SIGSEGV`) and an **asynchronous** signal (like `SIGINT`)? Can you block a synchronous signal?
2. Why can't you call `printf` or `malloc` from a signal handler? What is the safe alternative pattern?
3. `SIGKILL` cannot be caught or blocked. Why is this necessary? What is the attack model it prevents?
4. After `fork()`, does the child inherit the parent's signal handlers? Signal mask? Pending signals? (Look up POSIX — the answers are different for each.)
5. What is a **signal mask**? What syscall sets it? Why would a process want to block signals temporarily?

---

## 8. Done when

```bash
go test ./internal/signal -run Step13 -race -v   # all 6 pass
go vet ./...
gofmt -l .
```

---

## 9. Next

**Step 14 — mutex and condition variable.** Signals are for communicating between processes. Mutexes and condition variables are for synchronising *within* a process — multiple goroutines or kernel threads accessing shared state. You will build both from scratch and understand why the canonical `cond.Wait()` loop is a `for`, not an `if`.

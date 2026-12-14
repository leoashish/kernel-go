# Step 04 — The timer interrupt and the scheduler's run queue

| | |
|---|---|
| **Build** | `internal/scheduler/scheduler.go` — `Timer`, `Scheduler` |
| **Tests** | `internal/scheduler/scheduler_test.go` — 5 tests |
| **Run** | `go test ./internal/scheduler -run Step04 -v` |
| **You'll learn** | timer interrupts, tick handlers, run queues, FIFO scheduling, preemption |
| **Time** | ~45–60 min |
| **Linux analogue** | `kernel/sched/core.c` — `schedule()`, `pick_next_task()`, `__schedule()` |

---

## 1. The story

Imagine a CPU running a user program. That program could loop forever — `while(true) {}`. Without some mechanism to interrupt it, the kernel would never get control back. No other process would ever run. The OS would appear to hang.

The solution is the **hardware timer interrupt**: a signal from a timer chip (HPET, APIC timer on x86) that fires periodically — every 1 millisecond on a default Linux system (HZ=1000). When it fires, the CPU stops whatever it was doing, saves its registers, and jumps to the kernel's interrupt handler.

The kernel's interrupt handler runs the **scheduler**: the piece of code that decides what to run next. The scheduler looks at the run queue — a list of processes that are ready to run — and picks one according to its policy.

This is **preemptive multitasking**: the OS can preempt (interrupt) any process at any time and switch to another. It contrasts with **cooperative multitasking** (older Macs, Windows 3.x) where the program had to voluntarily yield — which meant a buggy or malicious program could hang the whole machine.

---

## 2. Concept corner

### The timer is an abstraction over hardware

Real hardware timers are complicated: you program them with memory-mapped registers, they fire interrupts on specific IRQ lines, and the OS must acknowledge the interrupt before the next one fires. Our `Timer` abstracts all of that behind:
- `Interval()` — the period (how often it fires).
- `Fire()` — simulate one tick.
- `Stop()` — disable the timer.

In tests we call `Fire()` manually. In production a goroutine would call `Fire()` on a `time.Ticker`.

### The interrupt handler is just a function call

In this miniature, the interrupt handler is the `tick` function passed to `Timer.New`. When `Fire()` is called, it invokes `tick()`. That tick function is the scheduler's `RunNext`. The connection is:

```
Timer.Fire() → tick() → Scheduler.RunNext() → process runs
```

In real hardware, the CPU does this automatically: timer interrupt → interrupt vector → kernel handler function.

### The run queue is FIFO — but real schedulers aren't

Our run queue is a simple FIFO queue: processes run in the order they were added. This is easy to implement and reason about, but has obvious problems:
- A CPU-intensive process gets the same share as an I/O-bound process.
- A long-running process blocks a short one.

Real Linux uses **CFS (Completely Fair Scheduler)**: a red-black tree ordered by "virtual runtime" (how much CPU each process has used). The process with the smallest virtual runtime runs next. This gives each process a proportional share of CPU while still letting I/O-bound processes (which use less CPU) get fast responses.

Understanding the FIFO scheduler here makes CFS comprehensible later.

### An empty queue is not a crash

When no process is ready to run, the timer interrupt still fires. The scheduler just does nothing — it treats it as a "spurious" interrupt. In real Linux, the CPU runs the **idle task** (`swapper/0` in `ps` output) when nothing else is ready. The idle task executes `hlt` (halt) or `mwait` to put the core in a low-power state.

---

## 3. Requirements

Implement in `internal/scheduler/scheduler.go`:

| Piece | Behaviour |
|---|---|
| `Timer.New(interval time.Duration, tick func() error) *Timer` | A timer with the given period and tick handler. |
| `Timer.Fire() error` | Invoke the tick handler once, unless the timer is stopped (in which case return nil). |
| `Timer.Stop()` | Stop the timer; subsequent `Fire()` calls become no-ops. |
| `Timer.Stopped() bool` | Report whether the timer has been stopped. |
| `Timer.Interval() time.Duration` | Return the timer's period. |
| `NewScheduler(t *Timer, procs *process.ProcessTable) *Scheduler` | A scheduler bound to the given timer and process table. The scheduler's tick function = `RunNext`. |
| `Scheduler.Add(pid int)` | Enqueue a PID at the back of the run queue. |
| `Scheduler.Len() int` | Return the number of PIDs currently queued. |
| `Scheduler.RunNext() (*process.Process, error)` | Dequeue the front PID; look it up in the process table; return it. Return `ErrEmpty` if the queue is empty. |

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step04_TimerFiresTickHandler` | `Timer.Fire()` calls the tick function |
| `Step04_TimerStopPreventsFiree` | After `Stop()`, `Fire()` is a no-op |
| `Step04_TimerInterval` | `Interval()` returns the value passed to `New` |
| `Step04_SchedulerFIFO` | `Add(1); Add(2); RunNext()` returns pid 1; next call returns pid 2 |
| `Step04_SchedulerEmpty` | `RunNext()` on empty queue → `errors.Is(err, ErrEmpty)` |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the Timer struct</summary>

```go
type Timer struct {
    interval time.Duration
    tick     func() error
    stopped  bool
    mu       sync.Mutex
}
```

`Fire` checks `t.stopped` under the mutex; if stopped, return nil; otherwise call `t.tick()`.

</details>

<details><summary>Hint 2 — wiring the scheduler's tick</summary>

In `NewScheduler`, set the timer's tick function to invoke `s.RunNext`:

```go
t.tick = func() error {
    _, err := s.RunNext()
    if errors.Is(err, ErrEmpty) {
        return nil  // spurious tick is not an error
    }
    return err
}
```

</details>

<details><summary>Hint 3 — FIFO pop</summary>

The run queue is a `[]int` slice. Add appends; RunNext pops from the front:

```go
pid := s.queue[0]
s.queue = s.queue[1:]
```

If `len(s.queue) == 0` before the pop, return `ErrEmpty`.

</details>

<details><summary>Hint 4 — concurrency</summary>

`Add` and `RunNext` both touch `s.queue`. Protect with a `sync.Mutex`. The timer's `Fire` acquires the timer mutex; the scheduler's methods acquire the scheduler mutex. Keep them separate to avoid deadlock.

</details>

---

## 6. Stretch challenges

1. **Round-robin.** After `RunNext` returns a process, re-add it to the queue tail (so it runs again after all others have had a turn). This is **round-robin scheduling** — the simplest fair policy.
2. **Real `time.Ticker`.** Replace the manual `Fire()` interface with a goroutine that uses `time.NewTicker(t.interval)` and calls `tick()` on each tick. Add a `Start()` and proper `Stop()` with channel signalling.
3. **Priority queue.** Add a `Priority int` field to the queued item. `RunNext` always dequeues the highest-priority item. This is closest to Linux's `O(1)` scheduler.
4. **Idle task.** When the queue is empty, instead of returning `ErrEmpty`, call a registered `IdleFunc()`. Log "CPU idle — entering halt" to the console.

---

## 7. Reflect — write your answers in a notes file

1. Why does the timer interrupt handler live in the *scheduler*, not in the process or the kernel? Who should own the "what runs next" decision?
2. What is the difference between **preemptive** and **cooperative** multitasking? Why did modern OSes move to preemptive?
3. FIFO vs. round-robin vs. CFS — what is the trade-off each makes? Which is most "fair"?
4. What does the CPU actually do between timer interrupts when no process needs to run? (Think about `hlt` and power consumption.)
5. Why does `RunNext` return `ErrEmpty` rather than blocking? Who has the responsibility to decide what to do when the queue is empty?

---

## 8. Done when

```bash
go test ./internal/scheduler -run Step04 -race -v   # all 5 pass
go vet ./...
gofmt -l .
```

Compare with `_solutions/step04/`.

---

## 9. Next

**Step 05 — the context switch.** The scheduler picks the next process, but how does the CPU actually move from one process to another? It must save the current registers and load the next process's registers. That is a context switch — and it is what you build next.

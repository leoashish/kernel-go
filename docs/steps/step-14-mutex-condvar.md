# Step 14 — Mutex and condition variable: synchronisation primitives

| | |
|---|---|
| **Build** | `internal/mutex/mutex.go` — `Mutex`, `CondVar` |
| **Tests** | `internal/mutex/mutex_test.go` — 6 tests |
| **Run** | `go test ./internal/mutex -run Step14 -v` |
| **You'll learn** | spinlocks vs. mutexes, condition variables, spurious wakeups, priority inversion, the canonical wait loop |
| **Time** | ~60–75 min |
| **Linux analogue** | `kernel/futex/` — the futex fast path, `FUTEX_WAIT`, `FUTEX_WAKE`; `kernel/locking/mutex.c` |

---

## 1. The story

Two goroutines increment a shared counter concurrently:

```go
var counter int
// goroutine 1:          // goroutine 2:
counter++               counter++
```

This is a **data race**. `counter++` compiles to three instructions: load, add, store. If goroutine 2 loads `counter` between goroutine 1's load and store, it uses the old value and goroutine 1's increment is lost.

The solution: **mutual exclusion** — only one goroutine at a time can be in the critical section.

The simplest mutual exclusion is a **spinlock**: a boolean that goroutines try to CAS (compare-and-swap) to `true`. If they succeed, they own the lock; otherwise they spin (busy-wait). Spinlocks are fast when the critical section is short and the lock is uncontested. But if the lock is held for milliseconds, spinning wastes CPU.

A **mutex** (mutual exclusion lock) is a spinlock that knows how to *sleep*: if the lock is not available, the waiting goroutine goes to sleep and is woken up when the lock is released. No busy-waiting. Linux implements this with **futexes** (fast userspace mutexes): a mutex is just an integer in shared memory; `FUTEX_WAIT` atomically checks the integer and sleeps; `FUTEX_WAKE` increments and wakes a waiter.

A **condition variable** extends the mutex: it lets a goroutine sleep until a *predicate* becomes true, while atomically releasing the lock (so the predicate can change). Without this atomicity, there is a window between "check predicate" and "sleep" where another goroutine can change the predicate and signal — and the signal is missed.

---

## 2. Concept corner

### Spinlock vs. mutex

| | Spinlock | Mutex |
|---|---|---|
| **Waiting** | Burns CPU in a loop | Sleeps, wastes no CPU |
| **Latency** | Very low when uncontested | Slightly higher (syscall to sleep/wake) |
| **Best for** | Critical sections < 1 μs | Critical sections > 1 μs |
| **In Linux** | `spinlock_t` (IRQ context, scheduler) | `mutex_t`, `semaphore_t` |

Linux uses spinlocks in interrupt handlers (where sleeping is not allowed) and mutexes everywhere else.

### The canonical condition variable loop

```go
mu.Lock()
for !condition() {   // ← MUST be for, not if
    cond.Wait()      // atomically release mu and sleep; re-acquire mu on wake
}
// do work with condition guaranteed true
mu.Unlock()
```

**Why `for` and not `if`?**
1. **Spurious wakeups**: the OS can wake a sleeper for no reason (hardware/kernel artifact). If you check the condition only once, a spurious wakeup sends you into the critical section with the condition false.
2. **Multiple waiters**: if two goroutines are waiting and one `Signal` wakes both, only one can win the mutex. The other wakes up and finds the condition false — it needs to loop back.

Always use `for`. Always. This is the most common condition variable bug in production code.

### Priority inversion

Suppose: low-priority task L holds lock M. High-priority task H wants lock M and blocks. Medium-priority task C is running and preempts L. Now H is blocked waiting for L, and L can't run because C keeps preempting it. H's priority is effectively lowered to L's priority.

This is **priority inversion** — famous from the Mars Pathfinder mission (1997), where the kernel's priority inheritance was disabled and a medium-priority task starved a high-priority task.

The solution: **priority inheritance** — when H blocks on a lock held by L, temporarily boost L's priority to H's priority so L can run, release the lock, and let H proceed.

### Why `sync.Cond.Wait()` must hold the lock

The critical invariant of `Wait()`:
1. **Before sleeping**: release the mutex (so other goroutines can enter and change the condition).
2. **On waking**: re-acquire the mutex (so the caller can safely check the condition and access shared state).

This "release then re-acquire" is atomic at the kernel level — there is no window between releasing and sleeping where a `Signal` can be missed. If `Wait` released the lock and then slept separately, `Signal` could fire in between and be lost.

---

## 3. Requirements

Implement in `internal/mutex/mutex.go`:

> **Note:** Use Go's `sync.Mutex` and `sync.Cond` as the backing implementation. The goal of this step is to understand the semantics, build the right interface, and use the primitives correctly — not to implement mutex mechanics from scratch (which requires atomic ops and OS scheduler integration).

| Piece | Behaviour |
|---|---|
| `NewMutex() *Mutex` | Create a mutex (backed by `sync.Mutex`). |
| `Mutex.Lock()` | Acquire the mutex. Block until available. |
| `Mutex.Unlock()` | Release the mutex. Panic if not held by the caller. |
| `Mutex.TryLock() bool` | Acquire the mutex without blocking. Return `true` on success. |
| `NewCondVar(m *Mutex) *CondVar` | Create a condition variable associated with `m`. |
| `CondVar.Wait()` | Atomically release `m` and sleep. Re-acquire `m` on return. |
| `CondVar.Signal()` | Wake one waiter. No-op if no one is waiting. |
| `CondVar.Broadcast()` | Wake all waiters. |

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step14_MutexExcludesRace` | Two goroutines incrementing a counter under a mutex → no data race, correct final count |
| `Step14_TryLockSucceeds` | `TryLock` on uncontested mutex → `true` |
| `Step14_TryLockFails` | `TryLock` on held mutex → `false` |
| `Step14_CondVarWakeOne` | Producer signals; blocked consumer wakes and processes one item |
| `Step14_CondVarBroadcast` | Producer broadcasts; all blocked consumers wake |
| `Step14_CondVarSpuriousSafe` | Consumer uses `for !cond { cv.Wait() }` — passes even if `Wait` wakes spuriously |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — Mutex backed by sync.Mutex</summary>

```go
type Mutex struct {
    mu     sync.Mutex
    locked bool   // for the "panic if not held" check in Unlock
}

func (m *Mutex) Lock()         { m.mu.Lock(); m.locked = true }
func (m *Mutex) Unlock()       {
    if !m.locked { panic("mutex: Unlock of unlocked mutex") }
    m.locked = false; m.mu.Unlock()
}
func (m *Mutex) TryLock() bool { return m.mu.TryLock() }
```

</details>

<details><summary>Hint 2 — CondVar backed by sync.Cond</summary>

```go
type CondVar struct {
    cond *sync.Cond
}

func NewCondVar(m *Mutex) *CondVar {
    return &CondVar{cond: sync.NewCond(&m.mu)}
}

func (cv *CondVar) Wait()      { cv.cond.Wait() }
func (cv *CondVar) Signal()    { cv.cond.Signal() }
func (cv *CondVar) Broadcast() { cv.cond.Broadcast() }
```

</details>

<details><summary>Hint 3 — the canonical wait pattern in tests</summary>

```go
// Consumer:
m.Lock()
for len(queue) == 0 {   // ← for, not if
    cv.Wait()
}
item := queue[0]
queue = queue[1:]
m.Unlock()

// Producer:
m.Lock()
queue = append(queue, item)
cv.Signal()
m.Unlock()
```

</details>

<details><summary>Hint 4 — data race test</summary>

```go
func TestMutexExcludesRace(t *testing.T) {
    var m Mutex
    var counter int
    var wg sync.WaitGroup
    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            m.Lock()
            counter++
            m.Unlock()
        }()
    }
    wg.Wait()
    if counter != 1000 { t.Fatalf("want 1000, got %d", counter) }
}
```

Run with `-race` to verify no data race.

</details>

---

## 6. Stretch challenges

1. **Spinlock.** Implement `SpinLock` using `atomic.Bool.CompareAndSwap`. Measure the difference in performance vs. `sync.Mutex` for a tight loop of lock/unlock cycles.
2. **Read-write mutex.** Implement `RWMutex`: multiple readers can hold simultaneously; a writer gets exclusive access. This is `sync.RWMutex` semantics — build it on top of `sync.Mutex` and a counter.
3. **Semaphore.** Implement a counting semaphore: `Acquire(n)` decrements by `n` (blocking until available); `Release(n)` increments by `n`. Build it on top of `Mutex` + `CondVar`.
4. **Priority inheritance simulation.** Add a priority field to your `Mutex`. When a high-priority waiter blocks on a low-priority holder, temporarily boost the holder's priority. Log the boost and the release.

---

## 7. Reflect — write your answers in a notes file

1. What is the difference between a spinlock and a mutex? When should you use each?
2. Why must the condition variable wait loop use `for` and not `if`? Give two separate reasons.
3. What is **priority inversion**? Give the Mars Pathfinder example in your own words.
4. Why must `cond.Wait()` release the mutex and sleep **atomically**? What bug occurs if these are two separate operations?
5. `sync.Cond.Signal()` wakes one waiter, `Broadcast()` wakes all. When would you use each?

---

## 8. Done when

```bash
go test ./internal/mutex -run Step14 -race -v   # all 6 pass
go vet ./...
gofmt -l .
```

---

## 9. Next

**Step 15 — ELF loader.** When you type `./hello`, the kernel opens the ELF binary, parses its header, maps its segments into memory, and jumps to the entry point. You will parse a real ELF64 header and simulate that loading — the final link between "file on disk" and "running process".

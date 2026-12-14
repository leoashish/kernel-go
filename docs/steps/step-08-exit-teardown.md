# Step 08 — Exit and teardown: when a process leaves

| | |
|---|---|
| **Build** | `internal/process` (`Exit`), `internal/scheduler` (skip exited), `internal/kernel` (teardown on exit) |
| **Tests** | `internal/process` +2, `internal/scheduler` +1 — 3 new tests |
| **Run** | `go test ./internal/process -run Step08 -v` · `go test ./internal/scheduler -run Step08 -v` · `go test ./internal/kernel -run Step07 -v` |
| **You'll learn** | process exit states, zombie processes, teardown, scheduler skip logic |
| **Time** | ~30–45 min |
| **Linux analogue** | `kernel/exit.c` — `do_exit()`, `wait_consider_task()`, zombie processes |

---

## 1. The story

A process that calls `exit()` must **leave the system cleanly**. What does "cleanly" mean?

1. **State transition**: the process moves from `Running` to `Exited`. This is tracked in the PCB.
2. **Scheduler exclusion**: the scheduler must never try to run an exited process again. If it did, the CPU would jump to garbage — a kernel panic.
3. **Resource cleanup**: in a real kernel, `do_exit()` does a lot: releases open file descriptors, releases memory mappings, removes the process from namespaces, sends `SIGCHLD` to the parent, and transitions to zombie state until the parent calls `wait()`.
4. **Zombie state**: in real UNIX, an exited process is not removed from the process table immediately. It becomes a **zombie**: the PCB remains (so the parent can call `wait()` to retrieve the exit code), but all resources are freed. `wait()` reaps the zombie: the parent gets the exit code, and the PCB is removed.

Our miniature covers steps 1–3. Zombie semantics are a stretch challenge.

### Why zombies?

The zombie design is a consequence of the parent-child relationship in UNIX. When a process exits, its parent may want to know:
- Did it succeed or fail? (exit code)
- How much CPU time did it use? (resource accounting)

If the PCB were deleted immediately on exit, the parent would have no way to query this information. The kernel keeps the zombie until the parent calls `wait()`. If the parent exits without calling `wait()`, the zombie is re-parented to PID 1 (`init`), which calls `wait()` for all orphans.

This is why `ps aux` sometimes shows processes in state `Z` (zombie). A zombie hogs a PID but no other resources. A process table full of zombies (a "zombie apocalypse") means PIDs are exhausted — new processes can't be created.

---

## 2. Concept corner

### Process state machine (complete)

```
   fork()
     │
     ▼
   Ready ──► Running ──► (exit())
     ▲           │            │
     │        preempt         ▼
     └──────────┘           Exited
                              │
                           wait()   ← (zombie phase skipped in our miniature)
                              │
                           [removed from table]
```

### The scheduler invariant

The scheduler's run queue may contain PIDs of processes that have since exited (e.g., the process exited while waiting in the queue). The scheduler must check the state before "running" a process. The correct behaviour: skip exited processes (not an error — just move to the next one).

This is exactly how Linux's `pick_next_task()` works: it consults `task_struct.state` before scheduling.

---

## 3. Requirements

| Piece | Behaviour |
|---|---|
| `ProcessTable.Exit(pid int) error` | Mark the process `Exited`. Return `ErrNoSuchProcess` for unknown pids. |
| `Scheduler.RunNext()` | Skip over processes in `Exited` state when popping from the queue. If a dequeued process is exited, discard it and try the next one. Return `ErrEmpty` only when the queue is truly exhausted. |
| `Kernel.executeBoot` | When the boot action returns a `*syscall.ExitError`, call `ProcessTable.Exit(pid)` to mark the process exited (teardown). |

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step08_ExitMarksExited` | `Exit(pid)` → `Get(pid).State == Exited` |
| `Step08_ExitUnknownPid` | `Exit(unknown)` → `ErrNoSuchProcess` |
| `Step08_SchedulerSkipsExited` | Queue [pid1(exited), pid2(ready)]; `RunNext()` returns pid2, skips pid1 |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — Exit implementation</summary>

```go
func (t *ProcessTable) Exit(pid int) error {
    t.mu.Lock()
    defer t.mu.Unlock()
    p, ok := t.procs[pid]
    if !ok {
        return ErrNoSuchProcess
    }
    p.State = Exited
    return nil
}
```

</details>

<details><summary>Hint 2 — RunNext: skip exited</summary>

```go
func (s *Scheduler) RunNext() (*process.Process, error) {
    s.mu.Lock()
    defer s.mu.Unlock()
    for len(s.queue) > 0 {
        pid := s.queue[0]
        s.queue = s.queue[1:]
        p, err := s.procs.Get(pid)
        if err != nil { continue }  // unknown pid — skip
        if p.State == process.Exited { continue }  // exited — skip
        return p, nil
    }
    return nil, ErrEmpty
}
```

</details>

<details><summary>Hint 3 — kernel teardown on exit</summary>

After dispatching the boot action, check the error:

```go
err := bootAction()
var exitErr *syscall.ExitError
if errors.As(err, &exitErr) {
    _ = k.procs.Exit(currentPID)  // mark the process exited
}
```

</details>

---

## 6. Stretch challenges

1. **Zombie semantics.** Add a `Zombie` state between `Exited` and removal. `Exit(pid)` transitions to `Zombie`. `Reap(pid) (exitCode int, error)` retrieves the exit code and removes from the table (like `waitpid`). If the parent exits without reaping, re-parent zombies to PID 1.
2. **`Kill(pid int) error`** — force-exit a process from outside (kernel side of `SIGKILL`). Marks it `Exited` regardless of what it is doing.
3. **Exit code propagation.** When `SYS_EXIT` returns an `*ExitError`, store the exit code in the PCB. `Reap()` retrieves it.
4. **Resource cleanup tracking.** Add a `Resources` counter to the `Process` struct representing open file descriptors. `Exit` checks that all resources are released (counter == 0) and panics if not. This is the kernel side of "leaked file descriptor" detection.

---

## 7. Reflect — write your answers in a notes file

1. What is a **zombie process**? Why does UNIX keep it in the process table after exit instead of cleaning up immediately?
2. What happens if a parent exits without calling `wait()` on its children? Who cleans them up?
3. Why must the scheduler *skip* (not error on) exited processes? What would break if it returned `ErrEmpty` instead of skipping?
4. `SIGKILL` cannot be caught or ignored. Why? What makes it different from other signals?
5. In Linux, `do_exit()` does over 50 things (closes fds, releases mm, sends signals, …). Why does the kernel centralise all of this in one function rather than spreading it across the subsystems?

---

## 8. Done when

```bash
go test ./... -race -count=1   # all 35 tests green
go vet ./...
gofmt -l .
```

**Arc 1 is complete.** You have built the skeleton of an OS: console → syscall → process → scheduler/timer → context → memory → boot → exit.

---

## 9. Next

**Step 09 — virtual memory.** Every process thinks it owns all of RAM. That is a lie the kernel tells using page tables. You will implement the kernel's view: a page table, `mmap`, and a page-fault handler. This is where "virtual address" becomes a concrete, manipulable thing.

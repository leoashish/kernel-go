# Step 07 — The mini boot: wiring the kernel together

| | |
|---|---|
| **Build** | `internal/kernel/kernel.go` — the `Kernel` that wires all subsystems |
| **Tests** | `internal/kernel/kernel_test.go` — 1 test |
| **Run** | `go test ./internal/kernel -run Step07 -v` |
| **You'll learn** | boot sequence, subsystem composition, dependency injection, integration testing |
| **Time** | ~30–45 min |
| **Linux analogue** | `init/main.c` — `start_kernel()`, the real Linux boot sequence |

---

## 1. The story

You have six tested, working subsystems:
- **console** — the output sink
- **syscall dispatch** — the kernel's public API
- **process table** — tracking what runs
- **scheduler + timer** — deciding what runs next
- **context switch** — moving the CPU between tasks
- **memory allocator** — the kernel heap

Now comes the payoff: **wiring them together into one booting kernel**.

This is the moment that separates "components that work in isolation" from "a system". In engineering this is called integration. The surprising discovery is that if each piece was well-designed and well-tested, integration is *mostly* composition — there is very little new logic, just wiring.

This matches exactly what happens in the Linux `start_kernel()` function in `init/main.c`. It is about 200 lines of calls:
```c
start_kernel() {
    setup_arch(...);    // CPU/memory layout
    trap_init();        // interrupt handlers
    mm_init();          // memory management
    sched_init();       // scheduler
    softirq_init();     // soft interrupts
    console_init();     // console
    ...
    rest_init();        // create init process, idle loop
}
```

Each of those is a module that was developed independently. `start_kernel` just calls them in the right order.

---

## 2. Concept corner

### Boot sequence

The boot sequence of any OS follows this general pattern:

1. **Hardware init**: set up CPU mode, discover memory layout.
2. **Console init**: get output working so we can debug the rest.
3. **Memory init**: set up the allocator so other subsystems can allocate.
4. **Subsystem init**: initialise each kernel subsystem (scheduler, process table, syscalls, …).
5. **Spawn initial process**: create PID 1 (`init` on Linux, the first user process).
6. **Start running**: arm the timer, enter the scheduler loop.

Our boot sequence:
1. `New()` — allocate and wire all subsystems.
2. `Boot()` — register built-in syscall handlers, create the initial process, add it to the scheduler.
3. `Run()` — fire the timer → tick → run next process → dispatch `SYS_WRITE`.

### Composition, not inheritance

Each subsystem knows only about its own dependencies. The kernel `struct` holds references to all of them. The kernel is the **composition root** — it creates everything and wires the dependencies together. No subsystem reaches into another via global state (except the console, which is at the bottom of the dependency graph).

This is **dependency injection** applied to kernel design. It is also why each piece was testable in isolation: in tests, you inject mock/stub versions; in the real boot, you inject the real versions.

### The "boot line" test

The only integration test for Step 07 checks that `Boot()` causes the boot message to appear on stdout. This is a **contract test**: it does not test internal wiring — it tests the observable outcome. If the message appears, all the wiring is correct.

---

## 3. Requirements

Implement in `internal/kernel/kernel.go`:

| Piece | Behaviour |
|---|---|
| `New() *Kernel` | Build the kernel: allocate console (stdout/info level), syscall dispatch table, timer (10ms interval), scheduler (bound to timer + process table), process table, and memory allocator. Return the wired kernel. |
| `Boot() error` | 1. Register `SYS_WRITE` and `SYS_EXIT` handlers in the dispatch table. 2. Create an initial process (PID 1) in the process table. 3. Add PID 1 to the scheduler. 4. Run the kernel (call `Run()`). |
| `Run() error` | Fire the timer once → tick → `RunNext()` → dispatch `SYS_WRITE` with the boot line. Write `BootLine + "\n"` to the console. |

**Constant to define:** `BootLine = "kernel: boot ok"` (or similar).

---

## 4. What the test pins down

| Test | What it verifies |
|---|---|
| `Step07_BootWritesBootLine` | `Boot()` causes `BootLine + "\n"` to be written to stdout |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the Kernel struct</summary>

```go
type Kernel struct {
    con     *console.Console
    table   *syscall.DispatchTable
    procs   *process.ProcessTable
    sched   *scheduler.Scheduler
    timer   *scheduler.Timer
    mem     *memory.Allocator
}
```

`New()` allocates each field.

</details>

<details><summary>Hint 2 — wiring the boot action</summary>

The initial process needs to "do something" when it runs. In a real kernel, the initial process runs the `init` binary. Here, the initial process's "action" is a function that calls `SYS_WRITE`. You can store this as a closure or a registered boot action:

```go
bootAction := func() error {
    return k.table.Dispatch(syscall.SYS_WRITE, syscall.StdoutFd, BootLine)
}
```

</details>

<details><summary>Hint 3 — Run</summary>

```go
func (k *Kernel) Run() error {
    return k.timer.Fire()  // Fire → tick → RunNext → bootAction
}
```

The chain: `Fire()` → `tick()` (the scheduler's closure) → `RunNext()` → dispatch the boot action.

</details>

<details><summary>Hint 4 — capturing stdout in the test</summary>

The test redirects `os.Stdout` to a pipe to capture what `Boot()` writes. Your implementation does not need to do anything special — just write to the console (which is wired to `os.Stdout` in `New()`).

</details>

---

## 6. Stretch challenges

1. **Multi-process boot.** Create three initial processes (PIDs 1, 2, 3) each with a different boot message. Fire the timer three times and verify all three messages appear in order.
2. **Boot log.** Record all messages written to the console in a `[]string` log (like Linux's `dmesg` ring buffer). Add a `Dmesg() []string` method.
3. **Subsystem health checks.** Before `Boot()` returns, verify each subsystem initialised correctly — allocator has free memory, process table has PID 1, timer is armed. Return a detailed error if anything is wrong.
4. **Graceful shutdown.** Add `Shutdown() error` that stops the timer, marks all processes exited, and logs "kernel: shutdown complete".

---

## 7. Reflect — write your answers in a notes file

1. Which piece was hardest to wire? Why? What did that reveal about the design of that subsystem?
2. What would a *real* kernel's boot sequence add that this miniature doesn't? Name three things.
3. Why is composition (dependency injection) better than global state for kernel subsystems? What would break if the console were a global variable?
4. The integration test only checks for the boot line on stdout. Is this a sufficient test? What else might you test?
5. Linux's `start_kernel()` runs on the boot CPU with no other CPUs active. Why? What changes when SMP (multiple CPUs) starts up?

---

## 8. Done when

```bash
go test ./internal/kernel -run Step07 -race -v   # passes
go vet ./...
gofmt -l .
```

Compare with `_solutions/step07/`.

---

## 9. Next

**Step 08 — exit and teardown.** The kernel can now boot and run a process. But what happens when that process exits? The scheduler must skip it, and the kernel must clean up. Step 08 completes the process lifecycle.

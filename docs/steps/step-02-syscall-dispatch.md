# Step 02 — The syscall dispatch table: `write`, `exit`, `ENOSYS`

| | |
|---|---|
| **Build** | `internal/syscall/syscall.go` — the dispatch table + built-in handlers |
| **Tests** | `internal/syscall/syscall_test.go` — 6 tests |
| **Run** | `go test ./internal/syscall -run Step02 -v` |
| **You'll learn** | dispatch tables, `ENOSYS`/`EBADF` errnos, handler wiring, `errors.Is`/`errors.As` |
| **Time** | ~45–60 min |
| **Linux analogue** | `arch/x86/entry/syscalls/syscall_64.tbl`, `kernel/sys.c`, `arch/x86/entry/entry_64.S` |

---

## 1. The story

User programs live in **user space** — a restricted CPU mode where they cannot directly access hardware, kernel memory, or other processes' memory. This is the fundamental security boundary of every modern OS.

But user programs need *something* from the kernel: they need to write to files, read from the network, fork children, exit cleanly. How do they ask?

The answer is a **system call** (syscall): a special CPU instruction (`syscall` on x86-64, `svc` on ARM64) that atomically:
1. Switches the CPU from user mode to kernel mode.
2. Saves the user-space registers.
3. Jumps to a fixed kernel entry point (`entry_SYSCALL_64` on Linux/x86).
4. The kernel reads the syscall number from a register (`%rax` on x86-64).
5. The kernel looks up the handler in a table indexed by that number.
6. The handler runs, produces a result, and returns.
7. The CPU switches back to user mode with the result in `%rax`.

The **dispatch table** is step 5. It is literally an array of function pointers (or in Go, a map of function values). Linux's `sys_call_table` on x86-64 has 450+ entries. Ours has two: `SYS_WRITE` (1) and `SYS_EXIT` (60).

An unknown number returns `ENOSYS` — "function not implemented". This is the kernel's polite way of saying "that syscall doesn't exist here yet". It is not a panic. It is a graceful error that lets user programs detect missing functionality and fall back.

---

## 2. Concept corner

### The syscall interface is the kernel's public API

The syscall table is one of the most stable interfaces in computing. Linux has been adding syscalls for 30+ years without removing or changing any, because millions of binaries depend on each number meaning exactly one thing. `write` is syscall 1 on x86-64 and has been since Linux 1.0.

This stability is why old binaries still run on new kernels: the ABI is the syscall table.

### Why a table (map/array) instead of a switch statement?

Three reasons:
1. **Runtime extensibility.** A kernel module can register a new syscall handler without recompiling the kernel. A switch statement in the kernel binary cannot be changed at runtime.
2. **Separation of concerns.** The dispatch mechanism is separate from each handler. Each handler is registered independently. This matches the actual Linux `SYSCALL_DEFINE` macro pattern.
3. **Testability.** You can test `Dispatch` with mock handlers. You cannot do that with a monolithic switch.

### `ENOSYS` — the right error for an unimplemented syscall

The POSIX errno `ENOSYS` ("Function not implemented") is the kernel's signal to user space: "this syscall number is not registered". It is not `EINVAL` (the args are wrong), not `EPERM` (you're not allowed), and definitely not a segfault or panic. User programs can test for `ENOSYS` and work around it. `strace` reports it clearly. It is designed to be the graceful "not here yet" response.

### `EBADF` — bad file descriptor

Our miniature has file descriptors 1 (stdout) and 2 (stderr), both wired to the console. If `SYS_WRITE` is called with fd 99, the right error is `EBADF` — "bad file descriptor". On real Linux, this happens when you pass a closed or never-opened fd to `write(2)`.

### Sentinel errors vs. typed errors

- `ErrNoSys` is a **sentinel**: a package-level `var` that callers compare with `errors.Is`. Simple, cheap, good for "this condition has no additional data".
- `ExitError` is a **typed error**: a struct that implements `error` and carries the exit code. `errors.As` extracts the code. Good for "this condition has associated data the caller needs to act on".

Understanding when to use each is real Go error design — and it matches what real kernels do (Linux's error codes vs. structured return values).

---

## 3. Requirements

Implement in `internal/syscall/`:

| Piece | Behaviour |
|---|---|
| `New() *DispatchTable` | Returns an empty dispatch table (no handlers registered). |
| `Register(num int, h Handler)` | Install (or replace) the handler for syscall number `num`. |
| `Lookup(num int) (Handler, bool)` | Find the handler for `num`; second return indicates whether it exists. |
| `Dispatch(num int, args ...any) error` | Look up the handler for `num`; if none → return `ErrNoSys`; if found → call it with `args` and return its error. |
| `Write(args ...any) error` | The `SYS_WRITE` handler. Args: `(fd int, line string)`. fd must be `StdoutFd` (1) or `StderrFd` (2); otherwise return an error satisfying `errors.Is(err, ErrBadFd)`. Write `line` to the console; return nil on success. |
| `Exit(args ...any) error` | The `SYS_EXIT` handler. Returns a `*ExitError{Code: code}` where `code` comes from `args[0]`. |

**Errors to define:**
- `ErrNoSys` — sentinel for unknown syscall number.
- `ErrBadFd` — sentinel for bad file descriptor.
- `ExitError` — typed error carrying `Code int`.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step02_DispatchRegistered` | `Register` then `Dispatch` → handler is called, its return value comes back |
| `Step02_DispatchUnknown` | `Dispatch` with unregistered number → `errors.Is(err, ErrNoSys)` |
| `Step02_LookupHitMiss` | `Lookup` returns `(handler, true)` for registered; `(nil, false)` for unknown |
| `Step02_WriteToStdout` | `Dispatch(SYS_WRITE, StdoutFd, "line")` → `"line\n"` written to console |
| `Step02_WriteBadFd` | `Dispatch(SYS_WRITE, 99, "line")` → `errors.Is(err, ErrBadFd)` |
| `Step02_ExitReturnsCode` | `Dispatch(SYS_EXIT, 42)` → `errors.As(err, &exitErr)` && `exitErr.Code == 42` |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the table structure</summary>

A `DispatchTable` with an unexported `map[int]Handler` field. `Register` stores; `Lookup` reads.

```go
type Handler func(args ...any) error

type DispatchTable struct {
    handlers map[int]Handler
}
```

</details>

<details><summary>Hint 2 — Dispatch</summary>

```go
func (t *DispatchTable) Dispatch(num int, args ...any) error {
    h, ok := t.Lookup(num)
    if !ok {
        return ErrNoSys
    }
    return h(args...)
}
```

</details>

<details><summary>Hint 3 — Write handler</summary>

```go
func Write(args ...any) error {
    fd := args[0].(int)
    line := args[1].(string)
    if fd != StdoutFd && fd != StderrFd {
        return ErrBadFd
    }
    return console.New(os.Stdout, console.Info).Writef(console.Info, "%s", line)
}
```

</details>

<details><summary>Hint 4 — Exit handler and ExitError</summary>

```go
type ExitError struct{ Code int }
func (e *ExitError) Error() string { return fmt.Sprintf("exit status %d", e.Code) }

func Exit(args ...any) error {
    code := args[0].(int)
    return &ExitError{Code: code}
}
```

The process teardown itself happens in Step 03/08. `Exit` just signals "user asked to exit with this code".

</details>

<details><summary>Hint 5 — sentinel errors</summary>

```go
var ErrNoSys = errors.New("ENOSYS: function not implemented")
var ErrBadFd = errors.New("EBADF: bad file descriptor")
```

`errors.Is` works with these directly because `errors.Is` compares by identity for plain `errors.New` sentinels.

</details>

---

## 6. Stretch challenges

1. **Pre-registered table.** Add `NewWithDefaults() *DispatchTable` that returns a table with `SYS_WRITE` and `SYS_EXIT` already registered. This is the equivalent of Linux's `sys_call_table` compiled in.
2. **Injectable console sink.** The `Write` handler currently uses `os.Stdout` directly (hard to test). Make the console sink injectable: `NewWriteHandler(c *console.Console) Handler` returns a handler that uses `c`. Now tests can pass a `bytes.Buffer` console instead.
3. **`SYS_READ` stub.** Add a `SYS_READ` handler that always returns `ErrNoSys` — the equivalent of a syscall that exists in the table but isn't implemented yet.
4. **Concurrency safety.** Protect the map with a `sync.RWMutex` (read lock for Lookup/Dispatch, write lock for Register). Real kernels protect their syscall tables too — though they typically use static compile-time tables.

---

## 7. Reflect — write your answers in a notes file

1. Why is `ENOSYS` the right response for an unknown syscall number, rather than panicking or returning `EINVAL`?
2. Why do real kernels use a numbered table (or array) for syscalls instead of a switch statement in the kernel binary?
3. What is the difference between `errors.Is` and `errors.As`? When should you use each one?
4. Why does `SYS_EXIT` return an `*ExitError` rather than actually terminating the process? What does that imply about the caller's responsibility?
5. The syscall ABI on x86-64 passes arguments in registers (`%rdi`, `%rsi`, `%rdx`, `%r10`, `%r8`, `%r9`). Why does our miniature use `...any` instead? What do we lose by doing this?

---

## 8. Done when

```bash
go test ./internal/syscall -run Step02 -race -v   # all 6 pass
go vet ./...
gofmt -l .
```

Compare with `_solutions/step02/`.

---

## 9. Next

**Step 03 — processes.** The process table is the other side of the syscall: `SYS_WRITE` and `SYS_EXIT` make sense only when there is a *process* issuing them. Step 03 gives the kernel a process table with `fork`, `exec`, and process states.

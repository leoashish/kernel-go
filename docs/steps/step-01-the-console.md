# Step 01 — The kernel console: `Write`, `Writef`

| | |
|---|---|
| **Build** | `internal/console/console.go` — the console device |
| **Tests** | `internal/console/console_test.go` — 5 tests |
| **Run** | `go test ./internal/console -run Step01 -v` |
| **You'll learn** | log levels, minimum-level filtering, `io.Writer`, error propagation |
| **Time** | ~30–45 min |
| **Linux analogue** | `kernel/printk/printk.c` — `printk()`, `vprintk_emit()` |

---

## 1. The story

Before the scheduler runs. Before drivers initialise. Before syscalls exist. The kernel needs **one thing above all else**: a way to say "something happened." Without output you cannot debug boot failures. Without output you cannot tell if the memory allocator initialised correctly. Without output you are flying blind.

The Linux kernel's answer is `printk` — the kernel's `printf`. It is not `printf` from libc; it is a function that writes directly to kernel ring buffers and hardware consoles (UART, VGA, serial port). It has log levels (`KERN_DEBUG`, `KERN_INFO`, `KERN_WARNING`, `KERN_ERR`, `KERN_EMERG`) so that you can tune verbosity at runtime with `dmesg -n 3` or the `loglevel=` kernel parameter.

Step 01 builds a miniature of exactly that: a **console device** that is level-gated, writes to any `io.Writer` sink, and lets callers either pass a pre-formatted string (`Write`) or a format string (`Writef` — the `printk`-flavoured cousin).

**Everything later in this project prints through this console.** Syscalls print acknowledgements. The scheduler prints ticks. The boot sequence prints "kernel started". If this step is broken, everything else is blind.

---

## 2. Concept corner

### Log levels are just integers

Real kernels define log levels as integer constants. Linux uses:

```
KERN_EMERG   "0"   — system is unusable
KERN_ALERT   "1"   — action must be taken immediately
KERN_CRIT    "2"   — critical conditions
KERN_ERR     "3"   — error conditions
KERN_WARNING "4"   — warning conditions
KERN_NOTICE  "5"   — normal but significant condition
KERN_INFO    "6"   — informational
KERN_DEBUG   "7"   — debug-level messages
```

Ours are simpler: `Debug(0) < Info(1) < Warn(2) < Error(3)`. The comparison is still just `level >= minLevel`.

### The minimum level is a threshold, not a list

You could imagine the caller deciding per-call whether to show output. That would be wrong. The *console's* job is to filter. This separates concerns: callers just call `Writef(Debug, "allocator: freed %d bytes", n)` and trust the console to decide whether that is too noisy for the current configuration. This is *exactly* the design of `printk`: the console's minimum level is set at boot (or changed at runtime) and all callers just emit.

### Filtering happens *before* touching the sink

If a line is below the minimum level, return `nil` immediately — do not call the sink at all. This is important because:
1. It is cheap (avoid a syscall for every noisy debug line in production).
2. A dropped line is **not an error**. The caller asked for output; the console policy said "no". That is correct behaviour, not a failure.

### Errors propagate

If the sink (`io.Writer`) fails — disk full, broken pipe, closed connection — that error must come back to the caller. The console does not swallow errors, translate them, or log them recursively. It just passes the error up.

### Why `io.Writer` instead of `*os.File`?

Using `io.Writer` means the console works with:
- `os.Stdout` (normal boot)
- `bytes.Buffer` (in tests — capture output without touching real file descriptors)
- A network connection (remote logging)
- `/dev/kmsg` (the kernel message buffer device)

This is the *same reason* Linux's console abstraction has pluggable drivers. The concept is identical.

---

## 3. Requirements

Implement the console in `internal/console/console.go`:

| Method | Behaviour |
|---|---|
| `New(out io.Writer, minLevel Level) *Console` | Returns a working console. |
| `Write(level Level, msg string) error` | If `level < minLevel`: return `nil` (drop silently). Otherwise write `msg + "\n"` to the sink and return the sink's error. |
| `Writef(level Level, format string, args ...any) error` | Same, but first build the message with `fmt.Sprintf(format, args...)`. |

**Rules:**
- Lines at or above the minimum level are written to the sink.
- Lines below the minimum level are dropped; `nil` is returned (not an error).
- The sink's error is returned to the caller unchanged.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step01_WritefFormatsAndEmits` | `Writef` with format `"boot %s"` + arg `"kernel"` → `"boot kernel\n"` on the sink |
| `Step01_WriteEmitsOneLine` | `Write(Info, "hello")` → `"hello\n"` on the sink |
| `Step01_BelowMinLevelDropped` | `Write(Debug, "noise")` on a console with minLevel `Warn` → no bytes written, `nil` returned |
| `Step01_ErrorLevelAlwaysWritten` | `Write(Error, "oops")` on any console → written regardless |
| `Step01_SinkErrorPropagates` | A sink that always errors → `Writef` returns that error |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the shape of a write</summary>

The pattern is: compare level first, then format-and-emit.

```go
func (c *Console) Write(level Level, msg string) error {
    if level < c.minLevel {
        return nil
    }
    _, err := fmt.Fprintln(c.out, msg)
    return err
}
```

`fmt.Fprintln` adds the `\n` for you.

</details>

<details><summary>Hint 2 — where the newline comes from</summary>

Decide *once*: the console adds the newline. `Writef` does `fmt.Fprintf(c.out, format+"\n", args...)`. That way callers never need to remember to put `\n` in their format strings — the console is the newline authority.

</details>

<details><summary>Hint 3 — comparing levels</summary>

`level` and `c.minLevel` are both `Level` (an `int` typedef). `level >= c.minLevel` is the emit condition; `level < c.minLevel` is the drop condition. No type conversion needed.

</details>

<details><summary>Hint 4 — the error-sink test</summary>

The test passes a sink whose `Write` method always returns an error. Your `Write`/`Writef` must pass that error back. The only way to fail this test is to swallow the error or return `nil` unconditionally.

</details>

---

## 6. Stretch challenges

1. **Convenience wrappers.** Add `Debugf`, `Infof`, `Warnf`, `Errorf` — each delegating to `Writef` with the appropriate level. This is the same design as Go's `slog`, `zap`, and `logrus`.
2. **`Printk` alias.** Add `Printk(format string, args ...any) error` as an alias for `Writef(Error, …)` — the real kernel's `printk` always goes at the highest priority.
3. **Concurrency safety.** Make the console safe for concurrent use with a `sync.Mutex`. In a real kernel, interrupt context and process context can both call `printk` simultaneously.
4. **Timestamps.** Prefix each line with a monotonic timestamp (like Linux's `[    0.000000]` in dmesg). Use `time.Since(startTime)`.
5. **Ring buffer.** Instead of writing directly to the sink, buffer the last N lines in memory (like Linux's `/dev/kmsg`). Add a `Flush(w io.Writer)` method.

---

## 7. Reflect — write your answers in a notes file

> These questions are as important as the code. If you can explain *why*, you understand the concept; if you can only describe *what*, you have pattern-matched the solution.

1. Why is a "minimum level" a threshold decided by the console, not a per-call decision by the caller?
2. Why must a dropped line return `nil` and not an error? What would break if it returned an error?
3. Why does `Writef` exist instead of making callers call `fmt.Sprintf` and pass the result to `Write`? (Think about what `printk` saves you from in C.)
4. Why does the console take an `io.Writer` instead of a concrete type like `*os.File`? What does this enable?
5. In a real kernel, what happens if `printk` itself panics? (There is a `printk`-safe panic handler — why?)

---

## 8. Done when

```bash
go test ./internal/console -run Step01 -race -v   # all 5 pass
go vet ./...
gofmt -l .                                         # no output = formatted
```

Compare with `_solutions/step01/console.go`.

---

## 9. Next

**Step 02 — the syscall dispatch table.** The `write` syscall becomes a call into the console (`Writef(Info, "syscall write ...")`), and an unknown syscall number becomes `ENOSYS`. Now that the console exists, the kernel has an output channel for all future subsystems.

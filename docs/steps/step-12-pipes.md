# Step 12 — Pipes: kernel ring buffer and IPC

| | |
|---|---|
| **Build** | `internal/pipe/pipe.go` — `Pipe`, `ReadEnd`, `WriteEnd` |
| **Tests** | `internal/pipe/pipe_test.go` — 5 tests |
| **Run** | `go test ./internal/pipe -run Step12 -v` |
| **You'll learn** | inter-process communication, ring buffers, blocking I/O, EOF semantics, SIGPIPE |
| **Time** | ~45–60 min |
| **Linux analogue** | `fs/pipe.c` — `pipe_write()`, `pipe_read()`, `struct pipe_inode_info` |

---

## 1. The story

Type `ls | grep foo` in a shell. What actually happens?

1. The shell calls `pipe(pipefd)` — the kernel creates one **pipe** and returns two file descriptors: `pipefd[0]` (read end) and `pipefd[1]` (write end).
2. The shell forks two children: one for `ls`, one for `grep`.
3. In the `ls` child: `dup2(pipefd[1], STDOUT_FILENO)` — wire stdout to the pipe's write end. Close the read end.
4. In the `grep` child: `dup2(pipefd[0], STDIN_FILENO)` — wire stdin to the pipe's read end. Close the write end.
5. Both children call `exec` — the `ls` and `grep` programs run, talking to the pipe as if it were the terminal.

The pipe is a **kernel-managed ring buffer** sitting between two file descriptors. It has a fixed capacity (64 KiB on Linux). When `ls` writes to it, bytes accumulate. When `grep` reads from it, bytes are consumed.

**Key behaviours:**
- **Blocking writes**: if the pipe buffer is full, `write` blocks until space is available.
- **Blocking reads**: if the pipe buffer is empty but the write end is still open, `read` blocks.
- **EOF**: when all file descriptors pointing to the write end are closed, `read` returns 0 bytes — EOF. `grep` sees EOF and exits.
- **SIGPIPE**: if `grep` exits first (e.g., `ls | head -n 5` — `head` closes its read end after 5 lines), the next `write` by `ls` raises `SIGPIPE` (which by default terminates `ls`). If `SIGPIPE` is ignored, `write` returns `EPIPE`.

---

## 2. Concept corner

### Ring buffer

A ring buffer (circular buffer) is a fixed-size array used as a queue with two pointers: `head` (read position) and `tail` (write position). Both wrap around modulo the buffer size.

```
  capacity = 8
  [A][B][C][ ][ ][ ][ ][ ]
      ↑               ↑
     head            tail
  readable: B, C
  writable: 5 slots
```

Advantages:
- O(1) read and write.
- No allocation after initial setup.
- Naturally supports producer/consumer with two pointers.

A pipe's ring buffer in Linux is composed of **pipe buffer pages** — an array of page pointers. Each write appends pages; each read consumes them. The capacity is `PIPE_BUF` pages (default 16 × 4 KiB = 64 KiB).

### Why pipes are unidirectional

A pipe has one ring buffer, one read end, one write end. Data flows in one direction: write end → buffer → read end. This simplifies the implementation: no need for two buffers or bidirectional flow control.

For bidirectional communication, processes use **two pipes** (one in each direction) or a **socket pair** (`socketpair(AF_UNIX, SOCK_STREAM, 0, fds)`).

### EOF and write-end reference counting

EOF on the read end is signalled when the buffer is empty *and* all write-end file descriptors are closed. This requires tracking how many write-end fds are open — the reference count.

If the `grep` child forgets to close the write end of the pipe before calling `exec`, its write-end fd survives `exec`. Even after `ls` exits and closes its write end, the pipe's write-end count is still 1 (the `grep` process's inherited fd). `grep` will block on `read` forever — a classic pipe bug.

---

## 3. Requirements

Implement in `internal/pipe/pipe.go`:

| Piece | Behaviour |
|---|---|
| `New(capacity int) (*ReadEnd, *WriteEnd)` | Create a pipe with a ring buffer of `capacity` bytes. Return both ends. |
| `WriteEnd.Write(p []byte) (n int, err error)` | Write bytes to the pipe. Block (or return `ErrWouldBlock` in non-blocking mode) if full. Return `ErrBrokenPipe` if the read end is closed. |
| `WriteEnd.Close() error` | Close the write end. Decrement the write-end reference count. If it reaches 0, signal EOF to waiting readers. |
| `ReadEnd.Read(p []byte) (n int, err error)` | Read bytes from the pipe. Block (or return `ErrWouldBlock`) if empty and write end is still open. Return `0, io.EOF` if empty and all write ends are closed. |
| `ReadEnd.Close() error` | Close the read end. Signal `ErrBrokenPipe` to any subsequent writes. |

> For the miniature, implement **non-blocking** semantics: `Write` returns `ErrWouldBlock` if full, `Read` returns `ErrWouldBlock` if empty (not EOF). Use channels internally for blocking semantics in the stretch.

**Errors:** `ErrWouldBlock`, `ErrBrokenPipe`.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step12_WriteAndRead` | Write `"hello"` → `Read` returns `"hello"` |
| `Step12_FIFOOrder` | Write `"AB"`, write `"CD"` → Read returns `"AB"` then `"CD"` in order |
| `Step12_FullBufferBlocks` | Write more than capacity → `ErrWouldBlock` |
| `Step12_EmptyBufferEOF` | `WriteEnd.Close()` → `Read` on empty pipe returns `0, io.EOF` |
| `Step12_ReadAfterWriteClose` | Write `"data"`, close write end, `Read` returns `"data"` then `io.EOF` |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the shared pipe state</summary>

Both ends share a pointer to the same state:

```go
type pipeState struct {
    mu          sync.Mutex
    buf         []byte
    capacity    int
    writeClosed bool
    readClosed  bool
}

type ReadEnd  struct { state *pipeState }
type WriteEnd struct { state *pipeState }
```

</details>

<details><summary>Hint 2 — Write</summary>

```go
func (w *WriteEnd) Write(p []byte) (int, error) {
    w.state.mu.Lock()
    defer w.state.mu.Unlock()
    if w.state.readClosed {
        return 0, ErrBrokenPipe
    }
    space := w.state.capacity - len(w.state.buf)
    if space < len(p) {
        return 0, ErrWouldBlock
    }
    w.state.buf = append(w.state.buf, p...)
    return len(p), nil
}
```

</details>

<details><summary>Hint 3 — Read with EOF</summary>

```go
func (r *ReadEnd) Read(p []byte) (int, error) {
    r.state.mu.Lock()
    defer r.state.mu.Unlock()
    if len(r.state.buf) == 0 {
        if r.state.writeClosed {
            return 0, io.EOF
        }
        return 0, ErrWouldBlock
    }
    n := copy(p, r.state.buf)
    r.state.buf = r.state.buf[n:]
    return n, nil
}
```

</details>

<details><summary>Hint 4 — blocking semantics (stretch)</summary>

For true blocking, replace the buffer with a channel:

```go
type pipeState struct {
    ch          chan byte
    writeClosed atomic.Bool
}
```

`Write` sends bytes to `ch`; `Read` receives. `close(ch)` signals EOF. This is naturally blocking and goroutine-safe.

</details>

---

## 6. Stretch challenges

1. **Blocking I/O.** Replace `ErrWouldBlock` with true blocking: `Write` sleeps on a `sync.Cond` when full; `Read` sleeps when empty. Wake up on the other side's action. This is how real pipes work.
2. **`pipe2(O_NONBLOCK)`** flag. If the pipe is created with the non-blocking flag, `Write` and `Read` return `ErrWouldBlock` instead of sleeping. Otherwise they block.
3. **SIGPIPE simulation.** When `Write` detects the read end is closed, instead of returning `ErrBrokenPipe`, deliver a signal to the process (integrate with the signal system from Step 13).
4. **Large write atomicity.** POSIX guarantees that writes ≤ `PIPE_BUF` (512 bytes minimum) are atomic — they either all succeed or none do. Implement this guarantee: a write of ≤ `PIPE_BUF` bytes either fits entirely or returns `ErrWouldBlock`.

---

## 7. Reflect — write your answers in a notes file

1. What is a **ring buffer**? Why is it the right data structure for a pipe rather than a simple `[]byte` slice?
2. Walk through what happens at the kernel level when you run `ls | head -n 1`. What happens to `ls` after `head` exits and closes the read end?
3. Why are pipes **unidirectional**? What do you use for bidirectional pipe-like communication?
4. What is the difference between `ErrWouldBlock` / `EAGAIN` and `io.EOF` on the read end of a pipe?
5. After `fork()`, both parent and child have copies of both pipe fds. Why is it important for each process to close the ends it doesn't use? What bug occurs if they don't?

---

## 8. Done when

```bash
go test ./internal/pipe -run Step12 -race -v   # all 5 pass
go vet ./...
gofmt -l .
```

---

## 9. Next

**Step 13 — signals.** Pipes let processes communicate synchronously. Signals let the kernel communicate *asynchronously* with a process — interrupting it at any point, like `Ctrl-C` sending `SIGINT` or `kill -9` sending `SIGKILL`. You will implement signal delivery, masking, and handler registration.

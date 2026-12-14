# Step 10 — File descriptors: `open`, `close`, `dup`

| | |
|---|---|
| **Build** | `internal/fd/fd.go` — `Table`, `Open`, `Get`, `Close`, `Dup` |
| **Tests** | `internal/fd/fd_test.go` — 5 tests |
| **Run** | `go test ./internal/fd -run Step10 -v` |
| **You'll learn** | file descriptor semantics, fd tables, reference counting, POSIX fd rules |
| **Time** | ~45–60 min |
| **Linux analogue** | `fs/file.c` — `get_unused_fd_flags()`, `__fd_install()`, `filp_close()`, `struct fdtable` |

---

## 1. The story

One of UNIX's most elegant ideas is **"everything is a file"**. A regular file? A file. A directory? A file. A TCP socket? A file. A pipe? A file. A terminal? A file. `/dev/random`? A file.

The implication: *everything* can be accessed with the same four operations: `open`, `read`, `write`, `close`. Plus `select`/`poll`/`epoll` to wait on any of them. This uniformity is why `cat /dev/urandom | head -c 16 | base64` works — the same shell plumbing handles bytes from any source.

The **file descriptor** (fd) is the user-visible handle: a small non-negative integer (`int` in C, Go). When you call `open("foo.txt", O_RDONLY)`, the kernel:
1. Finds or creates the file's inode.
2. Creates an **open file description** (the internal state: position, flags, reference count).
3. Allocates the **lowest unused fd number** in the calling process's fd table.
4. Installs the open file description at that slot.
5. Returns the fd number.

After that, `read(fd, buf, n)` uses the fd to find the open file description, calls the file's `read` operation, and advances the position.

---

## 2. Concept corner

### fd, open file description, inode: three levels

This is the most common confusion in systems programming:

```
  Process A    Process B
  fd table     fd table
  [0] stdin    [0] stdin
  [1] stdout   [1] stdout
  [3] ──────────────────── Open file description (position=42, flags=O_RDWR)
                                     │
                                     ▼
                               Inode (data on disk)
```

- **fd**: per-process, per-open. An integer index into the fd table. `dup(fd)` creates a new fd that shares the same open file description.
- **Open file description** (Linux calls this `struct file`): created on `open`, destroyed when all fds pointing to it are closed. Holds the file position, flags, and a pointer to the inode.
- **Inode**: the file's identity and metadata on disk. Shared by all open file descriptions for the same file, and by all hard links.

### Why the lowest unused fd?

POSIX specifies that `open` and `dup` return the **lowest available fd number**. This is not arbitrary — it is the guarantee that makes shell redirections predictable:

```sh
./program > output.txt 2>&1
```

This works as:
1. `close(1)` — close stdout.
2. `open("output.txt")` — returns fd 1 (the lowest free).
3. `dup2(1, 2)` — make fd 2 point to the same description as fd 1.

If `open` returned a random fd, this pattern would break.

### Standard file descriptors

By POSIX convention:
- **fd 0**: stdin (standard input)
- **fd 1**: stdout (standard output)
- **fd 2**: stderr (standard error)

These are set up by the shell before `exec`'ing a child. They survive `exec` (unless marked `O_CLOEXEC`).

### `dup` and reference counting

`dup(fd)` creates a new fd pointing to the same open file description. Both fds share the same position and flags. The description is not destroyed until *all* fds pointing to it are closed. This is reference counting: the description has a count of how many fds point to it; closing one decrements the count; when it reaches zero, the description is freed.

This is the foundation of pipe semantics: a pipe's write end is not closed (and EOF is not signalled to the read end) until all fds pointing to the write end's description are closed.

---

## 3. Requirements

Implement in `internal/fd/fd.go`:

| Piece | Behaviour |
|---|---|
| `NewTable() *Table` | Create a new fd table with fd 0, 1, 2 pre-installed as stdin, stdout, stderr (backed by a stub `StdFile`). |
| `Open(f File) (int, error)` | Install `f` at the lowest free fd number. Return the fd. Error `ErrTooManyFiles` if no slots available (cap at 1024). |
| `Get(fd int) (File, error)` | Return the `File` at `fd`. Error `ErrBadFd` if fd is out of range or closed. |
| `Close(fd int) error` | Release the fd slot. Error `ErrBadFd` if fd is not open. Decrement the file's reference count; free the open file description if count reaches zero. |
| `Dup(fd int) (int, error)` | Allocate the lowest free fd and point it to the same `File` as `fd`. Increment the reference count. Error `ErrBadFd` if `fd` is not open. |

**Interfaces and types:**
```go
type File interface {
    Read(p []byte) (n int, err error)
    Write(p []byte) (n int, err error)
    Close() error
}
```

**Errors:** `ErrBadFd`, `ErrTooManyFiles`.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step10_OpenReturnsLowestFd` | `Open` returns fd 3, then fd 4 (0,1,2 pre-occupied) |
| `Step10_GetReturnedFile` | `Get(fd)` returns the file installed by `Open` |
| `Step10_CloseReleasesSlot` | After `Close(fd)`, `Get(fd)` → `ErrBadFd`; next `Open` reuses that fd |
| `Step10_DupSharesFile` | `Dup(1)` → `Get(newFd)` returns the same File as `Get(1)` |
| `Step10_GetBadFd` | `Get(-1)` and `Get(9999)` → `ErrBadFd` |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the Table structure</summary>

```go
type Table struct {
    mu    sync.Mutex
    slots [1024]File   // nil = free
}
```

Pre-install fd 0, 1, 2 in `NewTable`. Use `nil` to represent a free slot.

</details>

<details><summary>Hint 2 — lowest free fd</summary>

```go
func (t *Table) lowestFree() (int, bool) {
    for i, f := range t.slots {
        if f == nil {
            return i, true
        }
    }
    return 0, false
}
```

</details>

<details><summary>Hint 3 — Close and reuse</summary>

```go
func (t *Table) Close(fd int) error {
    t.mu.Lock()
    defer t.mu.Unlock()
    if fd < 0 || fd >= len(t.slots) || t.slots[fd] == nil {
        return ErrBadFd
    }
    _ = t.slots[fd].Close()   // call the File's own Close (may decrement refcount)
    t.slots[fd] = nil
    return nil
}
```

</details>

<details><summary>Hint 4 — reference counting for Dup</summary>

Wrap the `File` in a `refFile` struct that holds the actual file and a `*int` refcount:

```go
type refFile struct {
    file     File
    refcount *int
}
```

`Dup` creates a new `refFile` pointing to the same `file` and `refcount`, then increments `*refcount`.
`Close` decrements `*refcount`; when it reaches 0, calls `file.Close()`.

</details>

---

## 6. Stretch challenges

1. **`dup2(oldfd, newfd)`** — install a copy of `oldfd` at exactly `newfd`, closing whatever was there first. This is what shell redirections use.
2. **`O_CLOEXEC`** — a flag on the fd that causes it to be automatically closed on `exec`. Implement a `CloseOnExec(fd bool)` setter and a `CloseAllCloexec()` method that the kernel calls on `exec`.
3. **fd limits per process** — enforce a per-table limit (default 1024; configurable with `setrlimit(RLIMIT_NOFILE, ...)`). Return `ErrTooManyFiles` when exceeded.
4. **`/proc/self/fd` simulation** — add `List() map[int]string` that returns a map of open fd numbers to their description strings. This is what `ls -la /proc/$$/fd` shows.

---

## 7. Reflect — write your answers in a notes file

1. What is the difference between a **file descriptor**, an **open file description**, and an **inode**? Give a concrete example showing all three levels.
2. Why does `open` return the *lowest* available fd number? What would break if it returned a random number?
3. What happens to the file position when you `dup` an fd? Do both fds share the same position, or do they have independent positions?
4. A child process inherits all of its parent's file descriptors after `fork`. Why? What is the implication for pipes?
5. What is `O_CLOEXEC`? Why is it needed if fd inheritance after `fork` is useful?

---

## 8. Done when

```bash
go test ./internal/fd -run Step10 -race -v   # all 5 pass
go vet ./...
gofmt -l .
```

---

## 9. Next

**Step 11 — VFS + inode.** The fd table stores open file objects — but what *is* a file object? It is backed by an inode and a dentry in the virtual filesystem. Step 11 builds the VFS layer: the abstraction that lets one kernel support ext4, tmpfs, procfs, and anything else through one interface.

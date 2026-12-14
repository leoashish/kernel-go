# Step 11 — VFS and inode: the virtual filesystem abstraction

| | |
|---|---|
| **Build** | `internal/vfs/vfs.go` — `Inode`, `Dentry`, `Superblock`, `VFS` |
| **Tests** | `internal/vfs/vfs_test.go` — 7 tests |
| **Run** | `go test ./internal/vfs -run Step11 -v` |
| **You'll learn** | VFS layer, inodes, dentries, superblocks, filesystem agnosticism, path resolution |
| **Time** | ~60–90 min |
| **Linux analogue** | `fs/inode.c`, `fs/dcache.c`, `fs/namei.c` — `iget_locked()`, `d_lookup()`, path resolution |

---

## 1. The story

Linux supports dozens of filesystems: ext4 for your hard disk, tmpfs for `/tmp`, procfs at `/proc`, sysfs at `/sys`, NFS over the network, overlayfs in Docker containers. Each stores data differently and has different on-disk formats.

Yet to a user process, they all look the same: `open("/proc/self/status", O_RDONLY)` works, `open("/tmp/foo", O_RDWR|O_CREAT)` works, `open("/home/alice/file.txt", O_RDONLY)` works. Same syscall, same fd, same `read`/`write` interface.

How? The **VFS (Virtual File System)** layer.

The VFS is a set of data structures and interfaces that every filesystem must implement. The kernel operates on VFS objects; each concrete filesystem provides the implementations. This is **polymorphism at the kernel level** — the same mechanism as Go interfaces, but in C with function pointers.

The core VFS objects are:

- **Inode**: represents a file or directory on disk. Stores metadata: size, permissions, owner, timestamps, and pointers to the actual data. Crucially, an inode has *no name* — names are in dentries.
- **Dentry** (directory entry): one component of a path. Binds a *name* (a string) to an *inode*. The dentry cache (dcache) is the kernel's in-memory cache of path components, making path resolution fast.
- **Superblock**: metadata about the filesystem as a whole: block size, total inodes, total blocks, filesystem type. Created when the filesystem is mounted.
- **File** (`struct file` in Linux): represents one open instance of a file. Created by `open`; holds position, flags, and a pointer to the dentry. Destroyed by `close`. This is the "open file description" from Step 10.

---

## 2. Concept corner

### Why inodes have no names

A file can have multiple names (hard links). Both names point to the same inode. If the inode stored the name, two hard links would have two inodes — but they're supposed to be the same file.

```
/home/alice/original.txt  ──┐
                             ├──► inode 1234 (data, permissions, …)
/home/alice/hardlink.txt  ──┘
```

Both dentries point to inode 1234. The inode's link count is 2. When you `rm original.txt`, the link count drops to 1. When you `rm hardlink.txt`, the link count drops to 0 — now the inode's data is freed.

### Symlinks vs. hard links

- **Hard link**: a dentry pointing directly to an inode. Same filesystem only. Cannot cross mount points. Cannot link directories (would create cycles).
- **Symlink** (soft link): a file whose data is a path string. The kernel follows the path at access time. Can cross filesystems. Can be dangling (target deleted).

### Path resolution (namei)

`open("/usr/bin/ls")` triggers path resolution:
1. Start at the root inode (`/`).
2. Look up `usr` in the root dentry's children → inode for `/usr`.
3. Look up `bin` in `/usr`'s dentries → inode for `/usr/bin`.
4. Look up `ls` in `/usr/bin`'s dentries → inode for `/usr/bin/ls`.
5. Create an open file description from this inode.

The dentry cache makes steps 1–4 mostly in-memory lookups. If `/usr/bin` was accessed recently, its dentries are cached.

### Superblock and mount

A mounted filesystem has a superblock. `mount /dev/sda1 /mnt/data -t ext4` creates a superblock for the ext4 filesystem on `/dev/sda1` and grafts it into the namespace at `/mnt/data`. The dentry at `/mnt/data` becomes a **mount point** — path resolution continues into the mounted filesystem's root.

---

## 3. Requirements

Implement in `internal/vfs/vfs.go` — a simple in-memory VFS:

| Piece | Behaviour |
|---|---|
| `NewVFS() *VFS` | Create a VFS with a root directory inode and an empty dentry tree. |
| `MkDir(path string) error` | Create a directory at `path`. Error `ErrNotFound` if parent doesn't exist. Error `ErrExists` if `path` already exists. |
| `Create(path string) (*Inode, error)` | Create a regular file at `path`. Error `ErrNotFound` if parent doesn't exist. Error `ErrExists` if already exists. Returns the new inode. |
| `Lookup(path string) (*Inode, error)` | Resolve `path` to an inode via path traversal. Error `ErrNotFound` if any component is missing. |
| `Link(target, linkPath string) error` | Create a hard link: `linkPath` → same inode as `target`. Error `ErrNotFound` if `target` doesn't exist. |
| `Unlink(path string) error` | Remove the dentry at `path`. Decrement the inode's link count. Free the inode if link count reaches 0. Error `ErrNotFound`. |
| `ReadDir(path string) ([]string, error)` | Return the names of entries in directory `path`. Error `ErrNotFound`, `ErrNotDir`. |

**Types:**
```go
type InodeType int
const (
    RegularFile InodeType = iota
    Directory
    Symlink
)

type Inode struct {
    ID        uint64
    Type      InodeType
    LinkCount int
    Size      uint64
    Data      []byte   // content for regular files
}
```

**Errors:** `ErrNotFound`, `ErrExists`, `ErrNotDir`, `ErrIsDir`.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step11_RootExists` | `Lookup("/")` succeeds and returns a Directory inode |
| `Step11_CreateAndLookup` | `Create("/foo.txt")` → `Lookup("/foo.txt")` returns the same inode |
| `Step11_MkDir` | `MkDir("/usr")` → `Lookup("/usr")` returns a Directory |
| `Step11_CreateInSubdir` | `MkDir("/usr")` + `Create("/usr/bin")` → `Lookup("/usr/bin")` succeeds |
| `Step11_HardLink` | `Link("/a", "/b")` → `Lookup("/b")` returns same inode; link count = 2 |
| `Step11_UnlinkDecrementsCount` | `Unlink("/a")` after Link → link count = 1; `Unlink("/b")` → inode freed |
| `Step11_ReadDir` | `MkDir("/d")` + `Create("/d/x")` + `Create("/d/y")` → `ReadDir("/d")` = `["x", "y"]` |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the dentry tree</summary>

Represent the filesystem as a tree of dentry nodes:

```go
type dentry struct {
    name     string
    inode    *Inode
    children map[string]*dentry   // nil for regular files
}
```

The root is a `*dentry` with `name="/"` and `children` map.

</details>

<details><summary>Hint 2 — path resolution</summary>

Split the path by `/` and walk the dentry tree:

```go
func (v *VFS) resolve(path string) (*dentry, error) {
    parts := strings.Split(strings.Trim(path, "/"), "/")
    cur := v.root
    for _, part := range parts {
        if part == "" { continue }
        child, ok := cur.children[part]
        if !ok { return nil, ErrNotFound }
        cur = child
    }
    return cur, nil
}
```

</details>

<details><summary>Hint 3 — Create: resolve parent, add child</summary>

Split the path into parent directory and filename. Resolve the parent. Add the new dentry as a child.

```go
dir, name := filepath.Dir(path), filepath.Base(path)
parent, err := v.resolve(dir)
// ... create inode, add to parent.children[name]
```

</details>

<details><summary>Hint 4 — hard links and link count</summary>

`Link(target, linkPath)`:
1. Resolve `target` → get its `*Inode`.
2. Resolve the parent of `linkPath`.
3. Add a new dentry in the parent pointing to the *same* `*Inode`.
4. Increment `inode.LinkCount`.

`Unlink(path)`:
1. Resolve path → dentry.
2. Remove from parent.children.
3. Decrement `inode.LinkCount`.
4. If `LinkCount == 0`: the inode is now unreachable — free it (set to nil, or remove from an inode table).

</details>

---

## 6. Stretch challenges

1. **Symlinks.** Implement `Symlink(target, linkPath string) error` — create a Symlink inode whose `Data` field contains the target path. In `Lookup`, when you encounter a Symlink inode, recurse with the symlink's target path.
2. **`stat`-equivalent.** Add `Stat(path string) (*Inode, error)` as an alias for `Lookup`. Add `Lstat(path string)` that does not follow symlinks (returns the symlink inode itself).
3. **File content.** Implement `WriteFile(path string, data []byte) error` and `ReadFile(path string) ([]byte, error)` using the inode's `Data` field.
4. **Mount.** Add `Mount(mountPoint, fsType string) error` — grafts a new VFS instance at `mountPoint`. Path resolution crosses the mount point into the new VFS.

---

## 7. Reflect — write your answers in a notes file

1. Why do inodes not contain names? What would break if they did?
2. What is the difference between a **hard link** and a **symlink**? When would you choose each?
3. What is the dentry cache (dcache)? Why does it exist? What would happen if path resolution always read from disk?
4. What happens to a file's data when you `unlink` it while it is still open (by some process)? (Hint: link count vs. reference count.)
5. `procfs` has no on-disk storage — `/proc/self/status` is generated dynamically by the kernel. How does the VFS make this possible?

---

## 8. Done when

```bash
go test ./internal/vfs -run Step11 -race -v   # all 7 pass
go vet ./...
gofmt -l .
```

---

## 9. Next

**Step 12 — pipes.** A pipe is the simplest IPC mechanism: a kernel-managed ring buffer connecting two file descriptors. Building it ties together the fd table (Step 10) and VFS (Step 11), and explains how shell pipelines work at the kernel level.

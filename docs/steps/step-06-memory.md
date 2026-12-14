# Step 06 — The kernel heap allocator: free-list allocator

| | |
|---|---|
| **Build** | `internal/memory/memory.go` — `Allocator`, `Block` |
| **Tests** | `internal/memory/memory_test.go` — 4 tests |
| **Run** | `go test ./internal/memory -run Step06 -v` |
| **You'll learn** | heap allocation, free-list management, coalescing, fragmentation, `ErrOutOfMemory` |
| **Time** | ~45–60 min |
| **Linux analogue** | `mm/slab.c` / `mm/slub.c` — `kmalloc()`, `kfree()`, slab caches |

---

## 1. The story

The kernel needs memory constantly. Every `fork()` allocates a new `task_struct`. Every `open()` allocates a file descriptor and potentially an inode. Every TCP connection allocates socket buffers. Every `mmap()` allocates a VMA (virtual memory area) descriptor.

The kernel cannot use user-space `malloc` — that is built on top of the kernel's own memory management. Instead it has its own allocators:

- **`kmalloc(size, flags)`**: the general-purpose kernel allocator, backed by the slab allocator.
- **`vmalloc(size)`**: for large, virtually-contiguous allocations.
- **`get_free_pages(flags, order)`**: for page-granular allocations (the buddy allocator).

The simplest possible allocator — and the conceptual foundation of all of them — is a **free-list allocator**:
1. Start with one large free block covering all of heap memory.
2. `Alloc(size)`: find the first free block that is big enough, carve `size` bytes out of it, return the address.
3. `Free(addr, size)`: insert the block back into the free list. If it is adjacent to another free block, **coalesce** (merge) them into one larger block.

This is also how the classic `malloc` in C works under the hood — which makes this step doubly useful.

---

## 2. Concept corner

### Virtual addresses vs. physical addresses (preview of Step 09)

In this step, "addresses" are integers in the range `[0, heapSize)`. They are simulated addresses — not real memory addresses. This is fine for learning the allocator logic. In a real kernel, the heap allocator would work over physical memory pages or a kernel virtual address range (like the Linux `VMALLOC_START..VMALLOC_END` region).

### The free list

A free list is a list of free memory blocks, each described by `{addr, size}`. The key invariant: **the blocks in the free list are non-overlapping and sorted by address**.

Sorted by address makes coalescing fast: you just need to check whether the new block is adjacent to its left and/or right neighbours.

### First-fit allocation

**First-fit**: scan the free list from the beginning; return the *first* block that is big enough. Fast to implement. Can cause fragmentation at the beginning of the heap (small holes accumulate at low addresses).

**Best-fit**: scan the whole list; return the *smallest* block that fits. Reduces wasted space but is slower and can cause tiny unusable fragments.

**Worst-fit**: return the *largest* block. The idea is to leave a large remainder that is still useful. Rarely used in practice.

Linux's slab allocator avoids these problems entirely by maintaining *per-size caches*: a cache for 8-byte objects, one for 16-byte objects, and so on. Allocating an 8-byte object: pop from the 8-byte cache (O(1)). Freeing: push back into the cache (O(1)). No fragmentation within a cache; no searching.

### Coalescing

Without coalescing, repeated `alloc(8)` + `free(8)` calls leave the heap full of 8-byte holes that can't satisfy a 16-byte allocation. Coalescing merges adjacent free blocks after each `free`, keeping the heap healthy.

Coalescing requires the free list to be sorted by address so you can find the left and right neighbours of the freed block efficiently.

### External vs. internal fragmentation

- **External fragmentation**: enough total free space, but no single contiguous block is large enough. A fragmented heap full of small holes.
- **Internal fragmentation**: a block is allocated but only part is used (e.g., asking for 7 bytes from a 8-byte aligned allocator).

The free-list allocator has external fragmentation (coalescing reduces but doesn't eliminate it). Slab allocators have internal fragmentation (a 7-byte object in an 8-byte slot wastes 1 byte).

---

## 3. Requirements

Implement in `internal/memory/memory.go`:

| Piece | Behaviour |
|---|---|
| `New(heapSize uint64) *Allocator` | Create an allocator managing `heapSize` bytes addressed from 0. Initially one free block: `{addr:0, size:heapSize}`. |
| `Alloc(size uint64) (uint64, error)` | Find the first free block with `Size >= size`. Carve `size` bytes from the front of that block (update the block's addr and size; remove it if it empties). Return the starting address. Return `ErrOutOfMemory` if no block fits. |
| `Free(addr, size uint64)` | Insert `{addr, size}` back into the free list. Keep the list sorted by address. Coalesce adjacent blocks (if `block.Addr + block.Size == next.Addr`, merge them). |

**Error to define:** `ErrOutOfMemory`.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step06_AllocDistinctAscending` | Three sequential `Alloc` calls return distinct, ascending addresses |
| `Step06_AllocOutOfMemory` | Alloc beyond heap size → `ErrOutOfMemory` |
| `Step06_FreeAndReuse` | `Alloc(n)` → `Free(addr, n)` → `Alloc(n)` returns the same address |
| `Step06_CoalesceAdjacent` | Allocate two adjacent blocks, free both, then `Alloc(combinedSize)` succeeds (proving coalescing happened) |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the Block and Allocator types</summary>

```go
type Block struct {
    Addr uint64
    Size uint64
}

type Allocator struct {
    free []Block   // sorted by Addr, non-overlapping
}
```

</details>

<details><summary>Hint 2 — Alloc: first-fit scan</summary>

```go
for i, b := range a.free {
    if b.Size >= size {
        addr := b.Addr
        // carve: advance addr and shrink size
        a.free[i].Addr += size
        a.free[i].Size -= size
        if a.free[i].Size == 0 {
            a.free = append(a.free[:i], a.free[i+1:]...)
        }
        return addr, nil
    }
}
return 0, ErrOutOfMemory
```

</details>

<details><summary>Hint 3 — Free: insert sorted</summary>

Insert `{addr, size}` into `a.free` keeping it sorted by `Addr`. Use `sort.Slice` or a linear insertion.

</details>

<details><summary>Hint 4 — Free: coalescing</summary>

After inserting, scan the list for adjacent pairs and merge them:

```go
for i := 0; i < len(a.free)-1; {
    cur, next := a.free[i], a.free[i+1]
    if cur.Addr+cur.Size == next.Addr {
        a.free[i].Size += next.Size
        a.free = append(a.free[:i+1], a.free[i+2:]...)
    } else {
        i++
    }
}
```

</details>

---

## 6. Stretch challenges

1. **Buddy allocator.** Only allocate power-of-two sizes. Split a block by halving it; merge two adjacent same-size blocks into their parent. This is how Linux's buddy system (page allocator) works. Much faster splitting and coalescing.
2. **Allocation tracking.** Keep a separate `used []Block` list. In `Free`, validate that the freed `{addr, size}` matches an allocated block — detect double-free and invalid frees.
3. **Alignment.** Round up all allocation sizes to 8-byte alignment. This prevents misaligned accesses on hardware that requires it.
4. **Statistics.** Add `Stats() (freeBytes, usedBytes, numFreeBlocks uint64)`. Print them to the console. This is what `/proc/meminfo` exposes.

---

## 7. Reflect — write your answers in a notes file

1. Why can't the kernel use `malloc` from libc? What is `malloc` built on top of?
2. What is the difference between external and internal fragmentation? Give a concrete example of each.
3. After N allocations of size 8 and N frees in random order, what does the free list look like without coalescing? With coalescing?
4. Why does Linux use a **slab allocator** instead of a flat free list? What specific problem does the slab allocator solve?
5. The buddy allocator allocates only power-of-two sizes. What is the maximum internal fragmentation (wasted space) for a buddy allocator? Is this acceptable?

---

## 8. Done when

```bash
go test ./internal/memory -run Step06 -race -v   # all 4 pass
go vet ./...
gofmt -l .
```

Compare with `_solutions/step06/`.

---

## 9. Next

**Step 07 — the mini boot.** All the pieces exist. Now you wire them together: console → syscall table → process table → scheduler → context switch → memory allocator, and watch a process run end to end for the first time.

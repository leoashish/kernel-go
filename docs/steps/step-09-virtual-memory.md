# Step 09 — Virtual Memory: page tables and address translation

| | |
|---|---|
| **Build** | `internal/vmem/vmem.go` — `PageTable`, `Map`, `Translate`, `Fault` |
| **Tests** | `internal/vmem/vmem_test.go` — 6 tests |
| **Run** | `go test ./internal/vmem -run Step09 -v` |
| **You'll learn** | virtual vs. physical addresses, page tables, address translation, page faults, TLB concept |
| **Time** | ~60–90 min |
| **Linux analogue** | `mm/memory.c` — `handle_mm_fault()`, `__do_page_fault()`, `pgd_t`, `pmd_t`, `pte_t` |

---

## 1. The story

Right now, every process in our kernel lives in the same address space. If process A writes to address `0x1000`, it clobbers whatever is at `0x1000` — which might be process B's data, or the kernel's stack.

This is the problem that **virtual memory** solves. Every process gets its own **virtual address space** — a private map of addresses that *looks* like it owns all of RAM, but is translated by the hardware MMU (Memory Management Unit) to physical addresses before the memory bus sees them.

The kernel manages this translation through **page tables**: a data structure that maps virtual page numbers to physical page frames. On x86-64, the page table is a 4-level tree (PGD → PUD → PMD → PTE). On ARM64, it is similar. Each entry in the bottom level (PTE — Page Table Entry) contains the physical frame number plus permission bits (read/write/execute, user/kernel).

When the CPU accesses a virtual address:
1. It looks up the address in the TLB (Translation Lookaside Buffer) — a hardware cache of recent translations.
2. If found (TLB hit): use the physical address directly. Fast.
3. If not found (TLB miss): walk the page table to find the PTE.
4. If the PTE says "not present": the CPU raises a **page fault** exception. The kernel's page fault handler decides what to do.

The page fault handler is one of the most important pieces of kernel code. It handles:
- **Stack growth**: the stack grows down; a fault just below the stack pointer → allocate a new page, map it, resume.
- **Demand paging**: a page of an `mmap`'d file → read the page from disk, map it, resume.
- **Copy-on-write**: a fork'd page written for the first time → allocate a new page, copy, remap, resume.
- **Actual bad access**: a null pointer, a dangling pointer → send `SIGSEGV`.

---

## 2. Concept corner

### Pages and frames

Memory is divided into fixed-size chunks:
- A **page** is a contiguous block of *virtual* addresses. Typical size: 4096 bytes (4 KiB) on x86 and ARM.
- A **frame** (or page frame) is a contiguous block of *physical* addresses, the same size.

The page table maps pages → frames. A virtual address is split into two parts:
- **VPN (Virtual Page Number)**: the high bits. Indexes into the page table.
- **Offset**: the low 12 bits (for 4 KiB pages). Added directly to the physical frame address.

```
Virtual address (64-bit):
 [63..12]            [11..0]
 VPN (52 bits)       Offset (12 bits)

Physical address:
 [frame number][11..0 offset]
```

### Two-level page table (our miniature)

A full 4-level page table is complex. Our miniature uses a **two-level** structure:
- **L1 table** (Page Directory): indexed by VPN[high bits]. Each entry points to an L2 table or is "not present".
- **L2 table** (Page Table): indexed by VPN[low bits]. Each entry maps to a physical frame or is "not present".

```
VA[high]  → L1 table → L2 table pointer
VA[mid]   → L2 table → PTE (physical frame + flags)
VA[low]   → offset within frame
```

### TLB — the hardware cache for translations

The TLB caches the most recently used VPN → frame mappings. A TLB lookup is a single clock cycle. A page table walk is dozens of memory accesses (potentially cache misses).

TLB miss rate matters for performance. When you access memory in a large array sequentially, each new page causes one TLB miss and then hits for the rest of the page — the TLB miss rate is 1/1024 (once per 4 KiB / 4-byte element). Random access causes a miss on every unique page touched. This is why random access patterns in large data structures are slow even when the data "fits in RAM".

When the kernel modifies a page table (mapping a new page, unmapping an old one), it must **flush the TLB** to invalidate stale cached translations. This is `invlpg` on x86. On SMP systems, the kernel must issue **TLB shootdowns**: interrupts to all other CPUs to flush their TLBs too. This is expensive and is a significant source of overhead in heavily multi-process workloads.

### Page faults

A page fault is a CPU exception (not a signal — a hardware exception). The CPU pushes the faulting address (CR2 on x86) onto the kernel stack and jumps to the page fault handler. The handler:
1. Finds the VMA (Virtual Memory Area) that contains the faulting address.
2. Checks permissions (was this a write to a read-only page? → SIGSEGV).
3. Decides the action: allocate a new anonymous page, read from disk, copy-on-write, or SIGSEGV.
4. Maps the new page into the page table.
5. Returns to the faulting instruction — which now succeeds.

---

## 3. Requirements

Implement in `internal/vmem/vmem.go`:

| Piece | Behaviour |
|---|---|
| `New(physSize uint64) *PageTable` | Create a page table managing `physSize` bytes of simulated physical memory. Physical frames are numbered 0, 1, 2, … |
| `Map(vaddr, paddr uint64, perms Perms) error` | Map the virtual page containing `vaddr` to the physical frame containing `paddr`, with the given permissions. Error `ErrAlreadyMapped` if already mapped. |
| `Translate(vaddr uint64) (paddr uint64, perms Perms, err error)` | Translate a virtual address to a physical address. Error `ErrNotMapped` if the virtual page is not mapped (simulate a page fault). |
| `Unmap(vaddr uint64) error` | Remove the mapping for the virtual page containing `vaddr`. Error `ErrNotMapped` if not mapped. |
| `HandleFault(vaddr uint64) (paddr uint64, err error)` | Simulate a page fault handler: allocate a free physical frame, map `vaddr` to it with RW permissions, return the new physical address. Error `ErrOutOfPhysicalMemory` if no frames are available. |

**Types to define:**
- `Perms` — a bitmask: `PermRead`, `PermWrite`, `PermExec`, `PermUser`.
- `ErrAlreadyMapped`, `ErrNotMapped`, `ErrOutOfPhysicalMemory`.

**Constants:**
- `PageSize = 4096` — bytes per page/frame.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step09_MapAndTranslate` | `Map(vaddr, paddr, RW)` → `Translate(vaddr)` returns `paddr` and `RW` perms |
| `Step09_TranslateOffset` | `Map(0x0, 0x1000, R)` → `Translate(0x42)` returns `0x1042` (page base + offset) |
| `Step09_TranslateNotMapped` | `Translate` on unmapped vaddr → `ErrNotMapped` |
| `Step09_UnmapAndRemaps` | `Map` → `Unmap` → `Translate` → `ErrNotMapped`; then `Map` again succeeds |
| `Step09_HandleFaultAllocates` | `HandleFault(vaddr)` → returns a physical address; `Translate(vaddr)` now succeeds |
| `Step09_HandleFaultOutOfMemory` | Exhaust physical frames with `HandleFault`; next call → `ErrOutOfPhysicalMemory` |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — the page table structure</summary>

A simple `map[uint64]pte` where the key is the virtual page number (VPN = `vaddr / PageSize`):

```go
type pte struct {
    frame uint64   // physical frame number
    perms Perms
}

type PageTable struct {
    entries   map[uint64]pte   // VPN → PTE
    physSize  uint64
    nextFrame uint64           // next free frame (bump allocator for physical frames)
}
```

</details>

<details><summary>Hint 2 — Map</summary>

```go
func (pt *PageTable) Map(vaddr, paddr uint64, perms Perms) error {
    vpn := vaddr / PageSize
    if _, ok := pt.entries[vpn]; ok {
        return ErrAlreadyMapped
    }
    pt.entries[vpn] = pte{frame: paddr / PageSize, perms: perms}
    return nil
}
```

</details>

<details><summary>Hint 3 — Translate (preserve offset)</summary>

```go
func (pt *PageTable) Translate(vaddr uint64) (uint64, Perms, error) {
    vpn := vaddr / PageSize
    offset := vaddr % PageSize
    e, ok := pt.entries[vpn]
    if !ok {
        return 0, 0, ErrNotMapped
    }
    return e.frame*PageSize + offset, e.perms, nil
}
```

</details>

<details><summary>Hint 4 — HandleFault: physical frame allocator</summary>

Track used physical frames as a set. `HandleFault` picks the next free frame (or errors):

```go
func (pt *PageTable) HandleFault(vaddr uint64) (uint64, error) {
    if pt.nextFrame*PageSize >= pt.physSize {
        return 0, ErrOutOfPhysicalMemory
    }
    paddr := pt.nextFrame * PageSize
    pt.nextFrame++
    _ = pt.Map(vaddr, paddr, PermRead|PermWrite)
    return paddr, nil
}
```

</details>

---

## 6. Stretch challenges

1. **Permission enforcement.** Add `CheckPerm(vaddr uint64, op Perms) error` — returns `ErrPermissionDenied` if the mapped perms do not include `op`. Use this in `Translate` optionally.
2. **Two-level page table.** Replace the flat map with a real two-level structure: a PGD (array of 512 L2 table pointers) and L2 tables (arrays of 512 PTEs), indexed by bits of the VPN. This matches how x86-64 hardware works.
3. **TLB simulation.** Add a `tlb map[uint64]pte` cache with a fixed capacity (e.g., 16 entries, LRU eviction). `Translate` checks the TLB first; on a miss, walks the page table and inserts into the TLB.
4. **Copy-on-write.** Mark `fork`'d pages as read-only. On a write fault to a COW page, allocate a new frame, copy the content, remap as read-write.

---

## 7. Reflect — write your answers in a notes file

1. What is the difference between a virtual address and a physical address? Why does user code only ever see virtual addresses?
2. What is a TLB? What would happen to performance if the CPU had to walk the full page table on every memory access?
3. When a process accesses a valid but unmapped page (e.g., growing its stack), the kernel handles the fault and maps the page — the process never knows a fault occurred. What is this called, and why is it beneficial?
4. After `fork()`, both parent and child have page tables that map to the same physical frames. When one of them writes to a page, what happens? (Hint: copy-on-write.)
5. `mmap(file, offset, size, READ)` maps a region of a file into the process's address space without immediately reading it. How does this work? (Hint: demand paging and page faults.)

---

## 8. Done when

```bash
go test ./internal/vmem -run Step09 -race -v   # all 6 pass
go vet ./...
gofmt -l .
```

---

## 9. Next

**Step 10 — file descriptors.** From the user's perspective, files, sockets, and pipes are all accessed through file descriptors — small integers that the kernel maps to open file objects. You will build that mapping table, the foundation of the UNIX "everything is a file" abstraction.

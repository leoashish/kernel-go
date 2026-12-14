# Step 15 — ELF loader: from file on disk to running process

| | |
|---|---|
| **Build** | `internal/elf/elf.go` — `Header`, `ProgramHeader`, `Load` |
| **Tests** | `internal/elf/elf_test.go` — 5 tests |
| **Run** | `go test ./internal/elf -run Step15 -v` |
| **You'll learn** | ELF binary format, program headers, segment types and flags, entry point, simulated mmap |
| **Time** | ~60–90 min |
| **Linux analogue** | `fs/binfmt_elf.c` — `load_elf_binary()`, `load_elf_phdrs()`, `elf_map()` |

---

## 1. The story

You run `./hello`. The shell calls `execve("./hello", argv, envp)`. The kernel:

1. Opens `./hello` and reads the first 4 bytes — the **ELF magic number**: `\x7fELF`.
2. Reads the **ELF header** (64 bytes for ELF64): architecture, entry point, locations of program headers.
3. Reads the **program headers** (also called "segments"): each describes a region of the file to be mapped into memory.
4. For each loadable segment (`PT_LOAD`): maps it into the process's virtual address space at the specified virtual address with the specified permissions (read/write/execute).
5. Sets the **stack pointer** (loads `argv`, `envp`, `auxv` onto the stack).
6. Sets the **program counter** to the entry point (`e_entry` from the ELF header).
7. Returns to user space — at the entry point.

The program starts running. It calls `_start` (the C runtime entry point), which calls `main()`. The binary's first instruction executes.

This is what `exec` actually does. After Step 03, you knew `exec` sets the PC to the entry point. After Step 15, you know *how* the kernel finds that entry point.

---

## 2. Concept corner

### ELF — Executable and Linkable Format

ELF is the binary format used by Linux, FreeBSD, Solaris, Android, and many others. A compiled `./hello` is an ELF file. So is `libc.so.6`. So is a kernel module (`.ko`).

ELF has three views:
- **Linking view**: sections (`.text`, `.data`, `.bss`, `.symtab`, `.strtab`, …) used by the linker when building the binary.
- **Execution view**: segments (program headers) used by the kernel/loader when loading the binary.
- **Object file**: a relocatable `.o` file — neither linked nor loaded yet.

For loading, only the **program headers** matter. We don't need sections.

### ELF64 header layout

```
Offset  Size  Field
  0      4    e_ident[0..3]  = {0x7f, 'E', 'L', 'F'}   (magic)
  4      1    e_ident[4]     = EI_CLASS: 2 = ELF64
  5      1    e_ident[5]     = EI_DATA: 1 = little-endian
  6      1    e_ident[6]     = EI_VERSION: 1
  7      1    e_ident[7]     = EI_OSABI: 0 = System V
 16      2    e_type         = 2 = ET_EXEC (executable)
 18      2    e_machine      = 0x3e = EM_X86_64
 20      4    e_version      = 1
 24      8    e_entry        = entry point virtual address
 32      8    e_phoff        = offset of program header table
 40      8    e_shoff        = offset of section header table (not needed for loading)
 48      4    e_flags        = processor-specific flags
 52      2    e_ehsize       = size of this header (64 bytes for ELF64)
 54      2    e_phentsize    = size of one program header entry (56 bytes for ELF64)
 56      2    e_phnum        = number of program header entries
 58      2    e_shentsize    = size of one section header entry
 60      2    e_shnum        = number of section headers
 62      2    e_shstrndx     = section name string table index
```

### ELF64 program header layout

```
Offset  Size  Field
  0      4    p_type    = segment type: PT_LOAD (1), PT_DYNAMIC (2), PT_INTERP (3), …
  4      4    p_flags   = permissions: PF_X (1) = exec, PF_W (2) = write, PF_R (4) = read
  8      8    p_offset  = offset of segment data in the file
 16      8    p_vaddr   = virtual address to load at
 24      8    p_paddr   = physical address (usually same as vaddr for executables)
 32      8    p_filesz  = size of segment in file (may be < memsz for .bss)
 40      8    p_memsz   = size of segment in memory (may be > filesz — zero-filled gap = .bss)
 48      8    p_align   = alignment requirement (usually 4096 = page size)
```

### Segments vs. sections

- **Sections** are for the linker: `.text` (code), `.data` (initialised data), `.bss` (zero-initialised data), `.rodata` (read-only data).
- **Segments** are for the loader: a PT_LOAD segment typically covers `.text` + `.rodata` (R+X) or `.data` + `.bss` (R+W). The kernel only sees segments.

### `p_filesz` vs. `p_memsz`

The `.bss` section contains zero-initialised global variables. It has no content in the file (why store zeros?). The segment that contains `.bss` has `p_filesz` = size of the actual file content (before .bss) and `p_memsz` = `p_filesz` + size of .bss. The loader maps `p_filesz` bytes from the file, then zero-fills `p_memsz - p_filesz` bytes.

---

## 3. Requirements

Implement in `internal/elf/elf.go`:

| Piece | Behaviour |
|---|---|
| `ParseHeader(data []byte) (*Header, error)` | Parse the first 64 bytes as an ELF64 header. Return `ErrInvalidMagic` if the magic bytes don't match. Return `ErrNot64Bit` if not ELF64. |
| `ParseProgramHeaders(data []byte, hdr *Header) ([]ProgramHeader, error)` | Parse `hdr.PhNum` program header entries starting at `data[hdr.PhOff]`. Return the slice. |
| `Load(data []byte) (*LoadedELF, error)` | Parse the header, parse the program headers, collect all `PT_LOAD` segments. For each: copy `p_filesz` bytes from `data[p_offset:]` into a simulated memory buffer at `p_vaddr`. Zero-fill `p_memsz - p_filesz` bytes. Return a `LoadedELF` with entry point and simulated memory. |
| `LoadedELF.ReadAt(vaddr, size uint64) ([]byte, error)` | Read `size` bytes from the simulated memory at virtual address `vaddr`. Return `ErrAddressNotMapped` if the range is not covered by any loaded segment. |

**Types:**

```go
type Header struct {
    Entry    uint64   // e_entry
    PhOff    uint64   // e_phoff
    PhEntSz  uint16   // e_phentsize
    PhNum    uint16   // e_phnum
}

type ProgramHeader struct {
    Type    uint32   // p_type
    Flags   uint32   // p_flags
    Offset  uint64   // p_offset
    VAddr   uint64   // p_vaddr
    FileSz  uint64   // p_filesz
    MemSz   uint64   // p_memsz
    Align   uint64   // p_align
}

const (
    PT_LOAD    = 1
    PF_X       = 1
    PF_W       = 2
    PF_R       = 4
)
```

**Errors:** `ErrInvalidMagic`, `ErrNot64Bit`, `ErrAddressNotMapped`.

---

## 4. What the tests pin down

| Test | What it verifies |
|---|---|
| `Step15_ParseHeader` | Parse a crafted ELF64 header bytes → correct `Entry`, `PhOff`, `PhNum` |
| `Step15_InvalidMagic` | Random bytes → `ErrInvalidMagic` |
| `Step15_ParseProgramHeaders` | Parse crafted program header bytes → correct `Type`, `VAddr`, `FileSz` |
| `Step15_LoadMapsSegment` | `Load` on a minimal ELF → `ReadAt(vaddr, ...)` returns the loaded bytes |
| `Step15_LoadBSSZeroed` | `Load` with `memsz > filesz` → bytes in the gap are zero |

---

## 5. Hints (open one at a time)

<details><summary>Hint 1 — parsing with encoding/binary</summary>

```go
import "encoding/binary"

func ParseHeader(data []byte) (*Header, error) {
    if len(data) < 64 { return nil, ErrInvalidMagic }
    if string(data[0:4]) != "\x7fELF" { return nil, ErrInvalidMagic }
    if data[4] != 2 { return nil, ErrNot64Bit }
    le := binary.LittleEndian
    return &Header{
        Entry:   le.Uint64(data[24:]),
        PhOff:   le.Uint64(data[32:]),
        PhEntSz: le.Uint16(data[54:]),
        PhNum:   le.Uint16(data[56:]),
    }, nil
}
```

</details>

<details><summary>Hint 2 — parsing program headers</summary>

```go
func ParseProgramHeaders(data []byte, hdr *Header) ([]ProgramHeader, error) {
    out := make([]ProgramHeader, hdr.PhNum)
    le := binary.LittleEndian
    for i := range out {
        base := int(hdr.PhOff) + i*int(hdr.PhEntSz)
        b := data[base:]
        out[i] = ProgramHeader{
            Type:   le.Uint32(b[0:]),
            Flags:  le.Uint32(b[4:]),
            Offset: le.Uint64(b[8:]),
            VAddr:  le.Uint64(b[16:]),
            FileSz: le.Uint64(b[32:]),
            MemSz:  le.Uint64(b[40:]),
            Align:  le.Uint64(b[48:]),
        }
    }
    return out, nil
}
```

</details>

<details><summary>Hint 3 — simulated memory in LoadedELF</summary>

```go
type LoadedELF struct {
    Entry   uint64
    regions []region   // {vaddr, data []byte}
}

type region struct {
    vaddr uint64
    data  []byte
}
```

`Load` appends one region per PT_LOAD segment. `ReadAt` finds the region containing `vaddr`.

</details>

<details><summary>Hint 4 — building a minimal test ELF</summary>

You don't need a real compiled binary. Build the bytes manually in the test:

```go
// Build a minimal ELF64 header
var buf [128]byte
copy(buf[0:], "\x7fELF")   // magic
buf[4] = 2                  // 64-bit
buf[5] = 1                  // little-endian
binary.LittleEndian.PutUint64(buf[24:], 0x401000)   // entry
binary.LittleEndian.PutUint64(buf[32:], 64)          // phoff = right after header
binary.LittleEndian.PutUint16(buf[54:], 56)          // phentsize
binary.LittleEndian.PutUint16(buf[56:], 1)           // phnum = 1
// ... then write one PT_LOAD program header at offset 64
```

</details>

---

## 6. Stretch challenges

1. **Real ELF binary.** Write the test to load a real compiled ELF binary (compile `int main() { return 42; }` with `gcc -static -o hello hello.c`). Parse its headers and verify the entry point matches what `readelf -h hello` reports.
2. **Dynamic linker detection.** If the ELF has a `PT_INTERP` segment, extract the interpreter path (e.g., `/lib64/ld-linux-x86-64.so.2`). Real `execve` loads this interpreter first and passes control to it.
3. **ASLR (Address Space Layout Randomisation).** Add a random base address offset to each segment's `p_vaddr` when loading position-independent executables (`ET_DYN` type). This is what `pie` binaries expect.
4. **Symbol table.** Parse the `.symtab` section to extract function names and their addresses. Build a simple symbol resolver: `Resolve("main") → vaddr`. This is what `gdb` and `nm` do.

---

## 7. Reflect — write your answers in a notes file

1. What is the difference between ELF **sections** and ELF **segments**? Who uses each?
2. Why does a PT_LOAD segment have both `p_filesz` and `p_memsz`? What is in the gap between them, and why isn't it in the file?
3. After the kernel maps the segments, it sets the PC to `e_entry`. What runs at `e_entry`? Is it `main()`?
4. What is a **dynamic linker** (`ld.so`)? For dynamically-linked binaries, `e_entry` points to `_start` in the dynamic linker, not in the program. Why?
5. What is **ASLR**? Why is it a security feature? What attack does it prevent?

---

## 8. Done when

```bash
go test ./internal/elf -run Step15 -race -v   # all 5 pass
go vet ./...
gofmt -l .
```

---

## 9. What you've built

You started with a bare console and built every major subsystem of an operating system:

```
console → syscall → process → scheduler + timer → context switch
       → memory allocator → boot
       → virtual memory → file descriptors → VFS
       → pipes → signals → mutex + condvar → ELF loader
```

You now understand *how* Linux works from the inside:
- Why `fork` + `exec` is UNIX's way to spawn programs.
- Why page faults are not crashes but the fundamental mechanism of demand paging and COW.
- How shell pipelines are implemented at the kernel level.
- Why `Ctrl-C` works, and why signal handlers cannot call `malloc`.
- What the kernel actually does when you type `./hello`.

**Congratulations.** This is production kernel knowledge. Go read the Linux source for each subsystem — you will recognise every concept.

---

## What's next?

Suggested further explorations:
- **Networking**: implement a minimal TCP/IP stack (socket, bind, listen, accept, connect). This is the sockets layer on top of the fd table.
- **Multi-core (SMP)**: give the scheduler multiple CPU cores. Add per-CPU run queues and work stealing.
- **Filesystem on disk**: implement a simple block-device-backed filesystem (like a minimal ext2) on top of the VFS interface.
- **Containers**: add namespaces (PID namespace, mount namespace, network namespace) and cgroups (resource limits). This is how Docker works.

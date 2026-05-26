# 8.02 — `sbrk` and `mmap`

## The Problem This File Solves

The C library's `malloc` is a user-space function; it needs raw memory from the OS to parcel out. The two OS interfaces it uses are `sbrk` (historical, linear) and `mmap` (modern, flexible). This file describes both, when each is used, and why modern allocators prefer `mmap` for large allocations.

---

## `sbrk`: Extending the Heap Linearly

The original Unix heap-extension call:

```c
#include <unistd.h>

void *sbrk(intptr_t increment);
```

`sbrk(n)` extends the **program break** — the boundary at the top of the heap — by `n` bytes. It returns a pointer to the start of the new region. `sbrk(0)` returns the current break without changing it (a query).

```c
void *base = sbrk(0);              // get current break
void *new_region = sbrk(4096);     // add 4 KB; returns start of the new region (= old break)
```

After this:
- The heap is 4 KB larger.
- `new_region == base` (the new region starts where the old break was).
- Memory from `new_region` to `new_region + 4096` is now available.

`sbrk` can also shrink: `sbrk(-4096)` returns 4 KB to the OS.

### Limitations

- Only works at the top of the heap. You cannot extend the heap "from the middle"; only from the program break.
- Shrinking requires releasing memory in LIFO order (most recent first).
- Doesn't support multiple disconnected heap regions.

For these reasons, modern allocators use `sbrk` only for small allocations from a main heap arena, falling back to `mmap` for larger or more flexible needs.

`sbrk` is also deprecated in POSIX 2001+; the standard says new code should not rely on it. But many existing allocator implementations still use it under the hood.

---

## `mmap`: Mapping Arbitrary Regions

```c
#include <sys/mman.h>

void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
```

`mmap` creates a mapping into the process's address space. The kernel chooses an address (if `addr` is NULL), reserves `length` bytes, and gives the program permission to access them.

For an anonymous (heap-like) allocation:

```c
void *region = mmap(NULL,                    // let kernel choose address
                    65536,                    // 64 KB
                    PROT_READ | PROT_WRITE,   // read/write permission
                    MAP_PRIVATE | MAP_ANONYMOUS,
                    -1,                       // no file
                    0);                       // no offset
```

The returned `region` is the start of a 64-KB block. The memory is **lazily allocated** — the kernel reserves the virtual addresses but doesn't allocate physical pages until you touch them (Stage 3.01).

To release the memory:

```c
munmap(region, 65536);
```

`munmap` releases the mapping back to the OS. The physical pages are freed; the virtual addresses become unmapped.

### Advantages over `sbrk`

- **Arbitrary location**: the OS picks (or you suggest) any free region in the address space.
- **Per-mapping release**: you can `munmap` an individual mapping, freeing it immediately, without affecting other mappings.
- **Multiple disconnected mappings**: an allocator can manage many regions in parallel.
- **More fine-grained control**: permissions (`PROT_*`), backing file (file-mapped memory), copy-on-write semantics.

These advantages make `mmap` the natural choice for large allocations.

---

## When Allocators Use Each

A modern glibc-style `malloc` typically:

- **Small allocations (< ~128 KB)**: served from a main arena obtained via `sbrk`. The arena is a large region (e.g., several MB) extended in chunks; user `malloc` calls parcel it into smaller blocks.
- **Large allocations (>= ~128 KB)**: each allocation goes directly to `mmap`. The allocator allocates one mapping per call; on `free`, it `munmap`s the entire mapping immediately.

The threshold (`128 KB` in glibc, configurable via `M_MMAP_THRESHOLD`) is a tradeoff:

- Below the threshold: `sbrk`-based allocations are fast (no syscall on each malloc) but don't return memory to the OS on free.
- Above the threshold: `mmap`-based allocations cost a syscall but return memory immediately on free.

For typical programs (lots of small allocations, few large ones), the threshold gives good behavior.

---

## A Worked Example: Direct `mmap` Allocation

```c
#include <sys/mman.h>
#include <stdio.h>
#include <string.h>

int main(void) {
    size_t size = 1024 * 1024;     // 1 MB
    void *p = mmap(NULL, size, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) {
        perror("mmap");
        return 1;
    }
    memset(p, 0xAA, size);          // fill with 0xAA
    printf("Allocated 1 MB at %p\n", p);
    munmap(p, size);                // release
    return 0;
}
```

`mmap` returned a pointer into the mmap region of the address space (Stage 3.03). The memory is initially zero-filled (the kernel guarantees this for anonymous mappings). `munmap` returns it to the OS.

You can use `mmap` directly for large allocations in your own code, bypassing `malloc`. This is useful when you want immediate OS-level release, or for very large buffers where `malloc`'s overhead matters.

---

## `MAP_ANONYMOUS` vs File-Backed Mappings

`MAP_ANONYMOUS` (or `MAP_ANON` on BSDs) creates a mapping not associated with any file — pure heap-like memory. The kernel zero-fills on first access.

`mmap` can also map files: open a file with `open(2)`, `mmap` it, and the bytes of the file become accessible as memory. This is used for:

- Fast file I/O (memory-mapped files are sometimes faster than read/write loops).
- Shared memory between processes (via `mmap` of `/dev/shm` files or with `MAP_SHARED`).
- Loading shared libraries (the dynamic linker `mmap`s libc.so).

For heap allocation, you always use `MAP_ANONYMOUS`.

---

## The `MAP_PRIVATE` vs `MAP_SHARED` Distinction

`MAP_PRIVATE`: changes to the mapping are private to this process. If the mapping is file-backed, writes don't go back to the file (copy-on-write).

`MAP_SHARED`: changes are shared with other processes mapping the same file. For file-backed mappings, writes go to the file.

For anonymous heap allocation, `MAP_PRIVATE` is the only sensible choice.

For inter-process shared memory, `MAP_SHARED` with a file (or `/dev/shm`) is the right pattern.

---

## Performance Comparison

Allocating 100 small blocks (say, 1 KB each):

- `sbrk` once for 100 KB, then parcel out → 1 syscall, 99 user-space partitions: ~100 ns total.
- `mmap` for each → 100 syscalls: ~100,000 ns total.

`sbrk` is much faster for small allocations because syscalls are expensive (~1 μs each on x86-64).

Allocating 1 large block (10 MB):

- `sbrk` 10 MB → extends heap; can't be released until heap top is reached: keeps memory pinned.
- `mmap` 10 MB → 1 syscall; can `munmap` immediately on free, returning to OS.

For large allocations, `mmap` is preferred because it lets you give memory back to the OS.

The allocator's threshold heuristic captures both: small → batched via `sbrk`; large → direct via `mmap`.

---

## A Subtle Point: Demand-Paging Both Sides

Both `sbrk` and `mmap` are lazy in terms of physical RAM. The OS reserves the virtual addresses but doesn't allocate physical pages until the first touch.

```c
void *p = sbrk(1024 * 1024);    // 1 MB virtual; 0 KB physical so far
memset(p, 0xFF, 1024);           // touch first 1 KB → 1 physical page (4 KB) allocated
                                  // physical use is ~4 KB, not 1 MB
```

Process memory tools (`top`, `ps`) report two values:

- **VSZ (virtual size)**: total virtual address space reserved. Includes everything `sbrk`/`mmap` allocated, even untouched pages.
- **RSS (resident set size)**: physical RAM actually backing the process. Only pages that have been touched.

A program with VSZ = 1 GB and RSS = 50 MB has reserved a lot of virtual space but is only using 50 MB of physical RAM.

---

## When the OS Says No

`mmap` can fail (returns `MAP_FAILED`) if:

- The system has run out of virtual address space (very rare).
- A configured limit (`RLIMIT_AS` for address space, `RLIMIT_DATA` for the heap) is reached.
- The system has truly run out of memory and the OS killed the request (out-of-memory).

`malloc` returns NULL when `mmap` (or `sbrk`) fails. Always check.

Linux has an additional layer: the **OOM killer**. When physical RAM and swap are exhausted, the kernel may kill processes (including yours) instead of returning errors. Configurable, but the default behavior makes `malloc` returns less reliable on Linux than on, say, FreeBSD.

For critical systems, configure overcommit (`/proc/sys/vm/overcommit_memory`) to require allocations to succeed or fail honestly.

---

## Exercises

**Exercise 8.02.1** — Use `sbrk(0)` to print the current program break. Allocate 100 ints with `malloc`. Print the break again. How much did it move?

**Exercise 8.02.2** — Use `mmap` directly to allocate 1 MB. Write a value to one byte. Use `cat /proc/self/maps` to find the mapping. Confirm the size and permissions.

**Exercise 8.02.3** — Allocate 100 KB with `malloc` and 1 MB with `malloc`. Use `pmap` or `/proc/self/maps` to see where each lives. Is the second allocation in a different region?

**Exercise 8.02.4** — Why is `sbrk` deprecated in POSIX? What is the recommended replacement, and why?

**Exercise 8.02.5** — A program allocates many small chunks, then frees them all, then runs more code. Why might `top` still show high memory usage for this process even after the frees?

---

Next: `03-what-malloc-does.md` — the algorithm `malloc` performs to satisfy an allocation request.

# 3.05 — What The OS Does When Your Program Starts

## The Problem This File Solves

You type `./myprog`. The shell forks a child, calls `execve`, and a process is born. What happens between the call to `execve` and your `main` running? This file traces the lifecycle: how the OS loads your binary, sets up the address space, and transfers control to your code. By the end you should understand why `_start` exists, what runs before `main`, and the role of the dynamic linker.

---

## The `execve` System Call

When you run `./myprog`, the shell calls `execve("/path/to/myprog", argv, envp)`. This is the kernel syscall that replaces the calling process's image with a new program.

`execve`'s job:

1. **Open the file** and read its header.
2. **Parse the ELF format** (or whatever executable format applies — ELF for Linux, Mach-O for macOS, PE for Windows). Determine the architecture, the loadable segments, the entry point, and (for dynamically linked binaries) the dynamic linker.
3. **Tear down the current address space.** All previous mappings (heap, stack, mmap'd regions) are unmapped. The page tables are essentially wiped.
4. **Map in the new program's segments.** Each loadable segment of the ELF file (text, data, BSS) is mapped into the new address space at the addresses the linker chose.
5. **Set up an initial stack.** The kernel allocates a stack region, places `argv`, `envp`, and auxiliary vectors (`auxv`) on it.
6. **For dynamically linked executables**: instead of jumping to the program's entry point, jump to the **dynamic linker** (`/lib64/ld-linux-x86-64.so.2` on Linux x86-64). The dynamic linker is itself an ELF file specified in the binary's `PT_INTERP` segment.
7. **Set the instruction pointer** to either the program's entry point or the dynamic linker's entry point and resume execution.

The new program starts executing with a fresh address space, the kernel-provided initial stack, and (if dynamic) the dynamic linker getting first pass.

---

## The Dynamic Linker

For dynamically linked programs (the common case), the dynamic linker (`ld.so`) runs before your `main`. Its job:

1. **Load shared libraries** referenced by the program. For each library (`libc.so.6`, `libm.so.6`, etc.), find the file, `mmap` its segments into the address space.
2. **Resolve symbols** referenced by the program. For each undefined symbol (e.g., `printf`), find which library defines it and patch the program's calls to point to the right address.
3. **Run library initializers.** Libraries often have constructor functions (`__attribute__((constructor))`) that should run before `main`. The dynamic linker calls them.
4. **Set up the GOT and PLT** (Global Offset Table, Procedure Linkage Table). These are tables the program uses to call into shared library functions through one level of indirection, making relocations cheaper.

When all setup is done, the dynamic linker jumps to the program's actual entry point.

For statically linked programs, this step is skipped entirely. Symbol resolution happened at link time; all the code is already in the executable.

---

## The Entry Point: `_start`

The program's entry point is **not** `main`. It is a small assembly function called `_start`, provided by the C runtime (`crt1.o` from glibc).

`_start` does roughly:

1. Read `argc`, `argv`, `envp` from the initial stack (where the kernel placed them).
2. Initialize the C runtime: set up the stack pointer, the heap (call `__libc_start_main`).
3. Run global C++ constructors (if any).
4. Run the `__attribute__((constructor))` functions of any object files in the program.
5. Call `main(argc, argv, envp)`.
6. When `main` returns, call `exit(status)` with the return value.
7. `exit` runs C atexit handlers, global destructors, and finally calls the `_exit` syscall to terminate the process.

You can see the entry point with `readelf -h myprog | grep Entry`:

```
Entry point address:               0x4003c0
```

That's the address of `_start`. If you write your own `_start` (using `-nostdlib`), you bypass the C runtime entirely — but then you must call `_exit` yourself, because the C runtime's wrap-up code won't run.

---

## What's on the Initial Stack

When `_start` runs, the kernel has placed a specific structure on the stack:

```
High address                           ← initial stack pointer (rsp)
┌─────────────────────────────────────┐
│ argc                                │
├─────────────────────────────────────┤
│ argv[0] (pointer to first arg str)  │
│ argv[1]                             │
│ ...                                 │
│ argv[argc] = NULL (terminator)      │
├─────────────────────────────────────┤
│ envp[0] (pointer to first env str)  │
│ envp[1]                             │
│ ...                                 │
│ envp[n] = NULL (terminator)         │
├─────────────────────────────────────┤
│ auxv (auxiliary vector, see below)  │
│ ...                                 │
├─────────────────────────────────────┤
│ argv strings ("./myprog\0", ...)    │
├─────────────────────────────────────┤
│ envp strings ("PATH=/...\0", ...)   │
└─────────────────────────────────────┘
Low address
```

The kernel placed `argc`, `argv` pointers, `envp` pointers, and the actual string data on the stack. `_start` reads them off and passes them to `__libc_start_main`, which eventually calls your `main`.

### Auxiliary Vector

The `auxv` (auxiliary vector) is a list of key-value pairs the kernel uses to tell the program useful things:

- `AT_PAGESZ`: the system's page size (typically 4096).
- `AT_PHDR`: address of the program headers (used by the dynamic linker).
- `AT_RANDOM`: 16 random bytes (used for stack canaries).
- `AT_EXECFN`: the filename used to invoke the program.

You can dump it via `LD_SHOW_AUXV=1 ./myprog` on Linux.

---

## Order of Events Before `main`

For a typical dynamically linked C program:

1. Shell calls `fork()`, then `execve(...)` in the child.
2. Kernel sets up the address space: maps the executable's segments, creates an initial stack.
3. Kernel maps the dynamic linker into the address space.
4. Kernel jumps to the dynamic linker's entry point.
5. Dynamic linker loads shared libraries, resolves symbols, runs library constructors.
6. Dynamic linker jumps to `_start`.
7. `_start` calls `__libc_start_main`.
8. `__libc_start_main` runs init functions, initializes per-thread state (TLS), sets up signal handlers, etc.
9. `__libc_start_main` calls `main(argc, argv, envp)`.
10. `main` runs your code.

When `main` returns:

1. `__libc_start_main` catches the return value.
2. It calls `exit(return_value)`.
3. `exit` runs all `atexit` handlers in reverse registration order.
4. `exit` runs all destructor functions (`__attribute__((destructor))`).
5. `exit` flushes stdio buffers (closes file streams).
6. `exit` calls `_exit(return_value)` — the syscall that terminates the process.
7. The kernel cleans up: closes file descriptors, unmaps the address space, removes the process.

---

## Why Care?

Three reasons this matters in practice:

1. **Init order bugs.** If you have C++ constructors with dependencies, or `__attribute__((constructor))` functions, the order of their execution matters. The dynamic linker runs library constructors in dependency order — but within one library, the order is determined by source-file order and priority attributes. Bugs in this area are notoriously hard to diagnose.

2. **Library loading.** Setting `LD_LIBRARY_PATH` or `LD_PRELOAD` changes which libraries are loaded and in what order. This is used for debugging, interception, and (sometimes) malicious purposes. Understanding the lifecycle helps you reason about what's happening.

3. **Static vs dynamic linking.** A statically linked program has no dynamic linker step. Startup is faster (no library loading), the binary is bigger (all code is included), and the process is more self-contained. Dynamically linked programs share library pages across processes — better for memory, slightly slower startup.

---

## Inspecting the Lifecycle

A few practical tools:

- **`strace -e trace=execve,mmap,brk,openat ./myprog`** — trace the syscalls executed during startup.
- **`LD_DEBUG=files ./myprog`** — see which shared libraries are loaded.
- **`readelf -d myprog`** — dump the dynamic section of an ELF binary.
- **`ldd myprog`** — list the shared libraries the program depends on.
- **`/proc/PID/maps`** — see the current address space layout.

These don't matter for everyday programming but are invaluable when something goes wrong with library loading or startup.

---

## End of Stage 3

You now have a complete picture of the memory model:

- Every process has its own virtual address space, mapped to physical RAM by the MMU on every access.
- The address space is divided into regions: text, data, BSS, heap, mmap region, stack, kernel space.
- Pages (4 KB on x86-64) are the unit of mapping and translation; the TLB caches recent translations.
- When you run a program, the kernel sets up the address space; the dynamic linker loads libraries; `_start` calls the C runtime; the runtime calls `main`.

You are now ready for pointers (Stage 4). A pointer is just an integer holding a virtual address. With the model from Stage 3, you know what addresses look like and where they come from.

---

## Exercises

**Exercise 3.5.1** — Run `strace -e trace=execve,mmap,brk ./bin/ls /` and look at the output. Identify (at least): the `execve` call that started the process, the `mmap` calls loading shared libraries, the `brk` call that grew the heap. (Your `ls` may be at `/bin/ls` or `/usr/bin/ls`.)

**Exercise 3.5.2** — Write a C program with one `printf` in a `__attribute__((constructor))` function and one in `main`. Compile, run, and confirm the constructor runs before `main`.

**Exercise 3.5.3** — Compile a hello-world program with `-static`. Compare its file size to the dynamically linked version. Run `ldd` on each — what's the difference?

**Exercise 3.5.4** — Why does `_start` exist? Why doesn't the OS just jump directly to `main`?

**Exercise 3.5.5** — A program crashes during dynamic linker setup, before `main`. The error message references a missing symbol in a shared library. What was the dynamic linker trying to do at the moment of the crash?

---

This completes Stage 3. Stage 4 (pointers) begins next.

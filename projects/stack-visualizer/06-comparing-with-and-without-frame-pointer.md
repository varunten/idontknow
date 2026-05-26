# Project: Stack Visualizer

## 06 — Comparing With and Without Frame Pointers

Build the same demo program twice: once with `-fno-omit-frame-pointer`, once with `-fomit-frame-pointer`. Observe the difference.

---

## With Frame Pointers

```bash
gcc -fno-omit-frame-pointer -O0 -g -rdynamic demo.c -ldl -o demo_fp
./demo_fp
```

Expected output:

```
Frame 0: rbp=0x7ffe...a000 (inner+0x12)
Frame 1: rbp=0x7ffe...a020 (middle+0x1a)
Frame 2: rbp=0x7ffe...a040 (outer+0x10)
Frame 3: rbp=0x7ffe...a060 (main+0x1c)
Frame 4: rbp=0x7ffe...a080 (__libc_start_main+0xe7)
```

The chain works. Each frame is found by following the saved-rbp links.

---

## Without Frame Pointers

```bash
gcc -fomit-frame-pointer -O2 -g -rdynamic demo.c -ldl -o demo_nofp
./demo_nofp
```

Expected output (varies, but typically broken):

```
Frame 0: rbp=0x4040401040201010 (no symbol)
Frame 1: chain broken
```

The `rbp` register no longer holds the frame pointer — it's a general-purpose register, holding whatever the function decided. The "saved rbp" at the current `rbp` address is garbage; the chain breaks immediately or wanders into nonsense.

---

## Why It Breaks

At `-O2` with `-fomit-frame-pointer`:

- Function prologues skip `push rbp; mov rbp, rsp` to save instructions.
- `rbp` is available for general use. The compiler may use it to hold a frequently-used local variable, an array base pointer, or anything else.
- Each function's "frame" is tracked via `rsp` offsets, computed at each instruction.

Our backtrace function assumes `rbp` holds the frame pointer. With the assumption violated, we read garbage.

---

## DWARF: The Alternative

Even without frame pointers, the compiler emits **DWARF unwind tables** (with `-g` or `-funwind-tables`). These tables describe, for each program counter range, how to compute the saved registers and the previous stack pointer.

A debugger like `gdb` uses DWARF to walk the stack:

```bash
$ gdb ./demo_nofp
(gdb) run
(gdb) bt
#0  inner () at code.c:5
#1  middle () at code.c:10
#2  outer () at code.c:15
#3  main () at code.c:20
```

`gdb` resolves correctly because it reads DWARF.

To make our hand-rolled backtrace work without frame pointers, we'd need to:
- Parse DWARF unwind tables.
- For each return address, look up the unwind instructions.
- Apply them to recover the previous frame's registers.

This is what `libunwind` does. It's significantly more complex than the saved-rbp chain.

For learning: stick with frame pointers. For production: use `libunwind`, `glibc's backtrace()`, or `gdb`.

---

## A Diagnostic

Add a check to your backtrace function:

```c
unsigned long *rbp = (unsigned long *)__builtin_frame_address(0);
// Sanity check: rbp must be a stack address
if ((unsigned long)rbp > 0x7fff00000000UL || (unsigned long)rbp < 0x100000UL) {
    fprintf(stderr, "rbp = %p is not a valid stack address\n", rbp);
    fprintf(stderr, "(was the program compiled without -fno-omit-frame-pointer?)\n");
    return;
}
```

If `rbp` doesn't look like a stack address, warn that the program probably wasn't compiled with frame pointers.

---

## Performance: The Cost of Frame Pointers

Frame pointers cost:
- Two extra instructions per function: `push rbp; mov rbp, rsp` in prologue; `pop rbp` in epilogue.
- One register reserved: `rbp` can't hold a regular variable.

On x86-64, the cost is real but small — a few percent for typical code. For numerical kernels, every register counts.

The Linux kernel and many distros compile with `-fno-omit-frame-pointer` because the debug/profile benefit outweighs the performance cost. Many user-space programs use `-fomit-frame-pointer` at higher optimization levels, accepting that detailed backtraces require DWARF.

Newer x86-64 CPUs have hardware features (Last Branch Record, Intel PT) that record control flow without frame pointers. This is changing the calculus.

---

## What You Learned

After this project:

- Stack frames are linked via saved `rbp` pointers (when frame pointers are enabled).
- The return address sits just above the saved `rbp` in each frame.
- `dladdr` resolves runtime addresses to symbols.
- Recursive functions have independent frames with independent state.
- `-fomit-frame-pointer` breaks the simple chain; DWARF or `libunwind` is the alternative.

You now know the mechanics behind every stack trace you see — from `gdb` to crash reports to profilers.

---

## Verification Checklist

- [ ] Backtrace function compiles with `-Wall -Wextra`.
- [ ] Resolves at least 4 frames for a nested-call demo.
- [ ] `dladdr` provides function names for symbols.
- [ ] Demonstrates recursion with multiple same-named frames.
- [ ] Documented behavior with `-fomit-frame-pointer`.
- [ ] Includes a chain-break safety check.

---

## Extensions

1. **Capture and re-print**: store the trace in an array, print later. Use for crash logging.
2. **Filter system frames**: don't print `__libc_start_main` and other runtime frames.
3. **Color output**: use ANSI colors to highlight function names.
4. **Format as JSON**: for ingestion by log analyzers.
5. **Lambda-style callbacks**: a function taking a callback called once per frame.

For maximum portability, swap to glibc's `backtrace()` API and the corresponding `backtrace_symbols()`.

---

## Exercises

**Exercise** — Build the same demo with and without `-fomit-frame-pointer`. Compare backtraces.

**Exercise** — Add the rbp sanity check and verify it warns when frame pointers are off.

**Exercise** — Use `gdb`'s `bt` on the no-FP version. How does it produce a clean backtrace where ours fails?

**Exercise** — Read the man page for `backtrace(3)`. Compare its API to ours.

**Exercise** — Profile the cost of `-fno-omit-frame-pointer`. Run a CPU-intensive benchmark twice (with and without). Measure the difference.

---

End of project. Next: Struct Layout Analyzer.

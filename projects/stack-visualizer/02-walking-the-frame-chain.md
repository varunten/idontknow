# Project: Stack Visualizer

## 02 — Walking the Frame Chain

Walk the linked list of frame pointers. Print each frame's address and return address.

---

## The Walk

```c
void backtrace(int max_depth) {
    unsigned long *rbp = (unsigned long *)__builtin_frame_address(0);
    for (int i = 0; i < max_depth && rbp != NULL; i++) {
        unsigned long saved_rbp = *rbp;
        unsigned long ret_addr = *(rbp + 1);    // at rbp + 8 bytes = +1 unsigned long
        printf("Frame %d: rbp=%p, ret=0x%lx\n", i, (void *)rbp, ret_addr);
        rbp = (unsigned long *)saved_rbp;
    }
}
```

Walk by following the saved rbp at each level. Stop when:
- `max_depth` is reached.
- `rbp` becomes NULL or invalid.

Each iteration:
1. Read the saved rbp (one level up).
2. Read the return address (at offset +8 from rbp).
3. Print.
4. Advance to the saved rbp.

---

## A Test

```c
#include <stdio.h>

__attribute__((noinline))
void backtrace(int max_depth) {
    // ... as above ...
}

__attribute__((noinline))
void inner(void) {
    backtrace(5);
}

__attribute__((noinline))
void middle(void) {
    inner();
}

__attribute__((noinline))
void outer(void) {
    middle();
}

int main(void) {
    outer();
    return 0;
}
```

Compile with `-fno-omit-frame-pointer -O0 -g`. Run.

Expected output:

```
Frame 0: rbp=0x7ffe...a000, ret=0x55fa...1245
Frame 1: rbp=0x7ffe...a020, ret=0x55fa...1267
Frame 2: rbp=0x7ffe...a040, ret=0x55fa...1289
Frame 3: rbp=0x7ffe...a060, ret=0x55fa...12ab
Frame 4: rbp=0x7ffe...a080, ret=0x7fff...ffff
```

Five frames: `backtrace`, `inner`, `middle`, `outer`, `main`. Each rbp is higher than the last. Each return address points into the caller's code.

Frame 4's return address is likely in `__libc_start_main` (the C runtime, which called `main`).

---

## When the Chain Ends

The chain ends when:

- `rbp` becomes 0 (which we check for).
- `rbp` points outside the valid stack range.
- The "saved rbp" at the current location is garbage (not a real previous frame).

The last case happens if you've walked past `main`'s frame into the C runtime, where the convention may differ. We add a safety check:

```c
while (i < max_depth && rbp != NULL) {
    // Sanity check: rbp should be a sensible stack address
    if ((unsigned long)rbp < 0x1000) break;     // too small to be a stack address
    if ((unsigned long)rbp > 0x800000000000UL) break;     // too large
    
    // ... print frame ...
    
    rbp = (unsigned long *)*rbp;
}
```

Imperfect, but catches the common runaway cases.

A more robust check: read the saved rbp and verify it's greater than the current rbp (stack grows down, so previous frames are at higher addresses):

```c
unsigned long *next_rbp = (unsigned long *)*rbp;
if ((unsigned long)next_rbp <= (unsigned long)rbp) break;   // backwards or same; corrupt
rbp = next_rbp;
```

This catches the case where the chain breaks.

---

## A Robust Version

```c
__attribute__((noinline))
void backtrace(int max_depth) {
    unsigned long *rbp = (unsigned long *)__builtin_frame_address(0);
    for (int i = 0; i < max_depth; i++) {
        if (rbp == NULL) break;
        if ((unsigned long)rbp < 0x1000) break;
        
        unsigned long *next_rbp = (unsigned long *)*rbp;
        if (next_rbp != NULL && next_rbp <= rbp) {
            printf("Frame %d: chain broken\n", i);
            break;
        }
        
        unsigned long ret_addr = *(rbp + 1);
        printf("Frame %d: rbp=%p, ret=0x%lx\n", i, (void *)rbp, ret_addr);
        
        rbp = next_rbp;
    }
}
```

This walks safely, stopping on detection of an invalid chain.

---

## What the Output Tells You

Each frame's `ret` is an address in the caller's code. With `addr2line` (or `dladdr`, next file), you can resolve it to a source location:

```bash
$ addr2line -e demo 0x55fa...1245
/path/to/code.c:10
```

So the return address `0x55fa...1245` corresponds to line 10 of `code.c`. That's where the call to `backtrace` is, roughly.

`gdb` does the same lookup automatically when showing a backtrace.

---

## Exercises

**Exercise** — Implement and test the backtrace function on the nested-call example. Verify 4–5 frames.

**Exercise** — Use `addr2line -e your_binary <ret_addr>` to look up source line. Confirm it matches the call site.

**Exercise** — Add the "chain broken" detection. Construct a scenario where it triggers (e.g., manually overwrite a saved rbp).

**Exercise** — Compile with `-O2`. What changes in the backtrace? Are some frames missing (due to inlining)?

**Exercise** — Walk the chain beyond `main`. What's the return address of `main`? Where does the chain end?

---

Next: `03-resolving-function-names.md` — using `dladdr` to get function names from addresses.

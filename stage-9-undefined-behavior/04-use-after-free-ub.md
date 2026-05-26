# 9.04 — Use-After-Free UB

## The Problem This File Solves

Using memory after it has been freed is undefined behavior. The allocator may have reused the block for a different allocation; the bytes you read may belong to something else; the bytes you write may corrupt that something else. This file shows the rule, the patterns that trigger it, and the optimizer's role.

---

## The Rule

After `free(p)`, the pointer `p` becomes **dangling** — it holds the address of memory that no longer belongs to your program (from the allocator's perspective). Any read or write through `p` (or any other pointer to the same memory) is undefined behavior.

```c
int *p = malloc(sizeof(int));
*p = 42;
free(p);
*p = 100;     // UB: write to freed memory
int x = *p;    // UB: read from freed memory
```

This is true regardless of:

- Whether the memory has been reused yet (the allocator's free list may still hold the block).
- Whether the values appear correct (the bytes may still be there until reused).
- Whether any code "depends" on the access (the compiler may make assumptions either way).

---

## The Allocator's Perspective

After `free(p)`, the block goes back to the allocator's free list. The allocator can:

- Reuse the block in a future `malloc` call.
- Coalesce it with adjacent free blocks.
- Return it to the OS (for `mmap`-based large blocks).

Any of these may happen between your `free(p)` and your accidental `*p`. The result of reading `*p` depends on which:

- If not reused: the bytes are still there. `*p` returns the original value. "Looks fine."
- If reused for another allocation: `*p` returns whatever's there now. Random.
- If coalesced or returned to OS: `*p` may read allocator bookkeeping or fault.

This nondeterminism is what makes UAF (use-after-free) bugs so frustrating. They sometimes "work."

---

## The Optimizer's Role

The compiler can also exploit UAF. Consider:

```c
int *p = malloc(sizeof(int));
*p = 42;
int x = *p;        // x = 42
free(p);
int y = *p;        // y = ???
printf("%d %d\n", x, y);
```

The compiler reasons:
- `*p = 42` then `*p` reads 42 — `x = 42`.
- `free(p)` makes `p` dangling.
- `*p` after `free` is UB; the compiler assumes it doesn't happen.
- But here it does — the read is in the source code.
- The compiler may keep `42` in a register from the earlier read, optimize away the second `*p`, and use the register value for `y`. Result: `y = 42`.

Or it might emit a real load from `*p`, which after `free` could be anything.

Or it might not emit anything for the second read.

The "compiler may cache the value in a register" outcome is particularly tricky: the program *appears* correct (`y == 42`) even though the bytes at `*p` could now be anything. The bug is invisible until you remove the optimization.

This is why UAF is sometimes hard to reproduce: the symptoms depend on the compiler's optimization choices, which can change between versions.

---

## Patterns That Cause UAF

### 1. Use After Explicit Free

```c
int *p = malloc(sizeof(int));
free(p);
*p = 100;
```

Direct. Easy to catch with ASan.

### 2. Iteration That Frees Current Node

```c
struct Node *p = head;
while (p) {
    free(p);
    p = p->next;     // p was freed; reading p->next is UAF
}
```

Fix: save `next` before `free`:

```c
struct Node *p = head;
while (p) {
    struct Node *next = p->next;
    free(p);
    p = next;
}
```

### 3. Aliased Pointers

```c
int *p = malloc(sizeof(int));
int *q = p;
free(p);
*q = 100;     // UAF via the alias
```

`free` doesn't update `q`. The alias is still dangling.

### 4. Returning a Pointer to a Freed Buffer

```c
char *get_name(void) {
    char *buf = malloc(64);
    strncpy(buf, "Alice", 63);
    char *result = buf;
    free(buf);
    return result;    // returned pointer is dangling
}
```

The caller receives a pointer to freed memory. Any use is UAF.

### 5. Long-Lived Pointer to Short-Lived Allocation

```c
struct Cache *cache;
void process(void) {
    char *data = malloc(64);
    cache->ref = data;     // store pointer in long-lived structure
    // ... process ...
    free(data);
    // cache->ref is now dangling
}
```

A long-lived data structure (the cache) holds a pointer to a short-lived allocation. After the local `free`, the cache's pointer is dangling.

Fix: either don't store the pointer (copy instead), or make the cache responsible for the allocation's lifetime.

---

## Use-After-Return: The Stack Variant

A related bug:

```c
int *bad(void) {
    int x = 42;
    return &x;      // returns address of stack local
}

int *p = bad();
*p;                  // use-after-return: x's frame is gone
```

`bad`'s stack frame is popped when `bad` returns. The address `&x` is now in dead stack space. Reading `*p` reads whatever the next function call wrote there.

ASan's `detect_stack_use_after_return=1` option catches this (it's expensive, off by default).

---

## A Subtle Variant: Reallocation

```c
char *buf = malloc(64);
char *mid = buf + 32;
buf = realloc(buf, 1024);     // may move buf
*mid;                          // mid is dangling if realloc moved
```

If `realloc` moves the allocation, the old block is freed. Any interior pointer (`mid`) is dangling.

Fix: recompute interior pointers after `realloc`:

```c
char *buf = malloc(64);
size_t offset = 32;
buf = realloc(buf, 1024);
char *mid = buf + offset;
```

---

## Detection: AddressSanitizer

ASan is the gold standard for UAF detection:

```bash
gcc -fsanitize=address -g code.c
```

ASan instruments allocations to:
- Mark freed memory as "poisoned" (inaccessible).
- Quarantine freed blocks for a while before reusing them, so UAF is detected even if the program would re-malloc soon.
- Report on access to poisoned memory.

Example output:

```
==12345==ERROR: AddressSanitizer: heap-use-after-free on address 0x6020...
WRITE of size 4 at 0x6020... thread T0
    #0 0x55fa1234 in main code.c:5

0x6020... is located 0 bytes inside of 4-byte region
freed by thread T0 here:
    #0 0x55fa9999 in free
    #1 0x55fa1230 in main code.c:4

previously allocated by thread T0 here:
    #0 0x55fa8888 in malloc
    #1 0x55fa1228 in main code.c:2
```

The report gives the access stack, the free stack, and the original allocation stack. You can pinpoint the bug in seconds.

Without ASan, the same bug might cause a crash hours later in a completely different function — much harder to diagnose.

---

## Patterns for Avoiding UAF

### 1. Single-Owner Discipline

Each allocation has one owner. Only the owner can free. Other code may "borrow" the pointer but must not outlive the owner.

```c
struct Foo *create_foo(void) {
    return malloc(sizeof(struct Foo));  // caller is owner
}

void use_foo(struct Foo *f) {
    // f is borrowed; don't free
}

void destroy_foo(struct Foo *f) {
    free(f);  // owner frees
}
```

Document who owns what.

### 2. Reference Counting

```c
struct RC {
    int count;
    void *data;
};

void *rc_get(struct RC *rc) {
    rc->count++;
    return rc->data;
}

void rc_release(struct RC *rc) {
    if (--rc->count == 0) {
        free(rc->data);
        free(rc);
    }
}
```

Multiple references; the resource is freed when the last reference is released.

### 3. Set Freed Pointers to NULL

```c
free(p);
p = NULL;
```

Converts use-after-free into NULL dereference (which crashes immediately, with a clear cause). Doesn't help with aliases.

### 4. Smart Pointer Patterns (C++)

C++ has `std::unique_ptr` and `std::shared_ptr` that automate ownership. In pure C, similar patterns exist as libraries.

### 5. Static Analysis

Tools like Clang static analyzer, Coverity, and Infer detect some UAF patterns at compile time. Worth running in CI.

---

## Why Programs Sometimes "Work" After Free

The bytes are still there. The allocator's metadata (the header before the block) may be intact. The OS hasn't recycled the page.

Reading `*p` after `free(p)`:
- Returns the bytes that were stored (the original value, unless overwritten).
- Doesn't fault unless the allocator returned the page to the OS.

Writing `*p` after `free(p)`:
- Writes to the bytes. If the block is on the free list, you're overwriting the allocator's `next` pointer or other bookkeeping.
- Doesn't fault unless the page is unmapped.

The bug is invisible until the allocator reuses the block (often for an unrelated allocation). Then the symptoms appear in the unrelated code.

---

## Exercises

**Exercise 9.04.1** — Construct a UAF in a small program. Run with and without ASan. Compare.

**Exercise 9.04.2** — Fix the buggy linked-list traversal:

```c
struct Node *p = head;
while (p) {
    free(p);
    p = p->next;
}
```

Show the corrected version.

**Exercise 9.04.3** — A function takes `const char *` and stores it in a global variable. When can the global be safely read later? When not?

**Exercise 9.04.4** — Why does setting `p = NULL` after `free(p)` only partially help? What does it not protect against?

**Exercise 9.04.5** — A program uses `realloc` extensively. List two ways its use can introduce UAF.

---

Next: `05-strict-aliasing.md` — the rule that lets the compiler assume different-type pointers don't overlap.

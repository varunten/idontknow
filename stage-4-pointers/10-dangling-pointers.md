# 4.10 — Dangling Pointers

## The Problem This File Solves

A **dangling pointer** is one that points to memory that is no longer valid. The pointer still holds an address, but the address is meaningless — the memory has been freed, the stack frame has been popped, or the object has been destroyed. Dereferencing a dangling pointer is undefined behavior; the bug is one of the most common in C, and the symptoms range from silent corruption to delayed crashes. This file enumerates the canonical forms, the diagnostic patterns, and the prevention strategies.

---

## The Three Sources of Dangling Pointers

### 1. Pointer to a Freed Heap Allocation

```c
int *p = malloc(sizeof(int));
*p = 42;
free(p);
*p = 100;        // p is dangling
```

After `free(p)`, the bytes at the address `p` holds are no longer "owned" by your program. The allocator can reuse them for a future `malloc`. Whatever values they contain after the free may have nothing to do with `42`.

The dereference `*p = 100` writes to a memory the allocator may consider free or part of another allocation. In the best case, it corrupts allocator bookkeeping and crashes later. In the worst case, it silently overwrites another allocation's data.

### 2. Pointer to a Local Variable After Its Function Returned

```c
int *bad(void) {
    int x = 42;
    return &x;        // returns address of stack variable
}

int main(void) {
    int *p = bad();
    *p = 100;         // p is dangling
}
```

When `bad` returns, its stack frame is popped. The local variable `x` no longer exists — its bytes are still on the stack physically, but they're now part of the unused stack space below the new top. The next function call will write over them.

Compilers warn about this specific pattern (`-Wreturn-stack-address`).

### 3. Pointer to a Static or Global Object That Was Destroyed

Less common in C, more common in C++:

```c
char *get_name(void) {
    char buf[64];
    snprintf(buf, sizeof(buf), "user_%d", getpid());
    return buf;    // returns address of local; same as case 2
}
```

Variants involve thread-local storage being destroyed when a thread exits, or memory-mapped regions being unmapped.

---

## What the Bug Looks Like

The defining property of dangling pointer bugs: **the dereference may appear to work**.

After `free(p)`, the bytes at `p` are not zeroed. They still contain whatever they did before. Reading `*p` returns those bytes. If the allocator hasn't reused the memory yet, the values look correct. The program continues, until:

- The allocator reuses the block for another allocation, and now `*p` reads the new allocation's data.
- The program writes through the dangling pointer, corrupting another allocation.
- Some unrelated function later crashes because allocator metadata is corrupted.

The crash, if any, often happens **far from the dangling pointer use**. The actual bug is in code that has long since returned. Debugging is correspondingly hard.

> **[WHAT BEGINNERS ASSUME]**
>
> "If the program crashes at line X, the bug is at line X."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Dangling pointer bugs often crash hundreds or thousands of lines from where the actual bug occurred. The dangling write corrupts memory; the corruption is invisible until later code reads the corrupted memory and trips over the inconsistency. Tracing the path from crash to bug is impossible without sanitizers; **with** sanitizers (next file), the runtime catches the use-after-free as it happens.

---

## Memory Diagram of a Dangling Pointer

Before free:

```
Heap:                                     Stack:
0x1000: 00 00 00 2A  (= 42)             p = 0x1000
                                          (p points into the heap allocation)
```

After `free(p)`:

```
Heap:                                     Stack:
0x1000: 00 00 00 2A  (still 42; allocator hasn't touched it yet)
        but the block is now FREE          p = 0x1000  (unchanged)
```

`*p` would read `42` — looks fine. But the allocator may now return `0x1000` from a future `malloc`, and someone else writes to it:

```c
int *q = malloc(sizeof(int));   // allocator may return 0x1000 again
*q = 99;                        // writes 99 to 0x1000
```

Now:

```
Heap:                                     Stack:
0x1000: 00 00 00 63  (= 99, written via q)   p = 0x1000  (still dangling)
                                              q = 0x1000  (new alias)
```

`*p` now reads 99, even though nothing in our code obviously wrote through `p`. The program's behavior is now nondeterministic and dependent on allocator behavior.

This is the **aliasing problem**. Two pointers (`p` and `q`) refer to the same memory but for different purposes; modifying one affects the other through the shared memory.

---

## The Fix Patterns

### Pattern 1: Set Pointers to NULL After Freeing

```c
free(p);
p = NULL;
```

After this, any accidental `*p` crashes loudly (null dereference) rather than silently corrupting. It's defensive coding.

Downside: it can hide double-free bugs. `free(p); p = NULL; free(p);` becomes a no-op (since `free(NULL)` is legal), masking the bug instead of crashing on it.

### Pattern 2: Use Ownership Conventions

Decide who owns each pointer. The owner is responsible for freeing; non-owners must not free and must not outlive the owner's free.

Examples:

- The function that calls `malloc` owns the result; if it returns the pointer, ownership transfers to the caller.
- A "view" pointer references data owned by another object; the view must not outlive the owner.
- A "borrowed" pointer is similar but used for parameter passing.

C doesn't enforce these. They're documentation conventions. Modern Rust enforces them at compile time; Modern C++ uses smart pointers (`unique_ptr`, `shared_ptr`) to make ownership explicit. C requires discipline.

### Pattern 3: Don't Return Pointers to Locals

```c
// BAD
char *make_name(int id) {
    char buf[64];
    snprintf(buf, sizeof(buf), "user_%d", id);
    return buf;       // dangling on return
}

// GOOD (caller provides buffer)
void make_name(int id, char *buf, size_t size) {
    snprintf(buf, size, "user_%d", id);
}

// ALSO GOOD (allocate; transfer ownership to caller)
char *make_name(int id) {
    char *buf = malloc(64);
    if (buf) snprintf(buf, 64, "user_%d", id);
    return buf;       // caller must free
}
```

Make ownership clear, and never return a pointer whose lifetime is shorter than the caller's use.

### Pattern 4: Use the Stack for Short-Lived Objects

If an object only lives within one function, declare it as a local; no `malloc`, no `free`, no dangling. Lifetime is automatic.

```c
void process(void) {
    char buf[256];
    // use buf
    // no cleanup needed — buf is freed when the function returns
}
```

The downside is that local objects can't outlive the function. If you need to return data, allocate.

### Pattern 5: Use `static` for Long-Lived Globals

```c
const char *get_default_name(void) {
    static char name[64] = "guest";
    return name;     // OK — static lifetime
}
```

The `static` keyword gives the variable global lifetime — it lives for the entire program. Returning a pointer to it is safe. But it's shared across all callers, so it's not thread-safe and the value can change between calls if the function mutates the static.

---

## Worked Example: Double Free

```c
int *p = malloc(64);
free(p);
free(p);     // double-free — UB
```

The second `free` corrupts the allocator's internal data structures. The corruption may not crash immediately; the next `malloc` or `free` (much later) reads the corrupted structures and crashes mysteriously.

Sanitizers (next file) catch this immediately:

```
==12345==ERROR: AddressSanitizer: attempting double-free on 0x602000000010
```

Without sanitizers, the bug is nearly impossible to track down.

---

## Worked Example: Use-After-Free in a Linked List

```c
struct Node *head = ...;
struct Node *p = head;
while (p) {
    free(p);
    p = p->next;     // dereferences freed memory
}
```

After `free(p)`, the memory `p` pointed to may be reused. Reading `p->next` reads whatever happens to be there now. Sometimes the value is the correct next pointer (if the allocator didn't touch the freed memory yet); sometimes it's garbage; sometimes it's been overwritten by another allocation.

The fix: save the next pointer before freeing.

```c
struct Node *p = head;
while (p) {
    struct Node *next = p->next;
    free(p);
    p = next;
}
```

---

## Sanitizers (Brief)

AddressSanitizer (ASan), discussed in the next file, instruments your program at compile time to detect:

- Use-after-free
- Double-free
- Heap buffer overflow
- Stack buffer overflow
- Stack use-after-return (sometimes; expensive)

Enable: `gcc -fsanitize=address -O0 -g code.c -o code`. The resulting binary is ~2× slower and ~3× larger in memory, but catches dangling pointer bugs the instant they occur, with a stack trace showing the original allocation and the original free.

For development and testing, **always run with ASan**. It is the single most effective way to find C memory bugs. Production builds typically don't ship with ASan (because of the overhead), but CI should always run the test suite with it.

---

## Exercises

**Exercise 4.10.1** — Write a function that demonstrates each of the three kinds of dangling pointer (freed heap, returned local, etc.). Compile and run. Observe the behavior — does it crash? Print garbage? "Work"?

**Exercise 4.10.2** — Compile the same programs with `-fsanitize=address`. Compare the output. What does ASan tell you that the un-instrumented version did not?

**Exercise 4.10.3** — Fix the buggy linked-list traversal:

```c
while (p) {
    free(p);
    p = p->next;
}
```

Show the corrected version and explain why the bug is dangerous.

**Exercise 4.10.4** — A function takes a `const char *` parameter and stores it in a global for later use:

```c
const char *g_last_message;
void log(const char *msg) {
    g_last_message = msg;
}
```

When is `g_last_message` safe to dereference later? When is it not? Refer to the caller's contract about the lifetime of `msg`.

**Exercise 4.10.5** — Why does setting `p = NULL` after `free(p)` not protect against use-after-free if other pointers still alias the freed memory? Sketch a 2-line code example.

---

Next: `11-pointer-bugs-and-sanitizers.md` — the four canonical pointer bugs, ASan/UBSan, and what they catch.

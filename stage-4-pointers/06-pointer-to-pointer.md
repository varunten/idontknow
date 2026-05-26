# 4.06 — Pointer to Pointer

## The Problem This File Solves

A pointer is a variable. Variables have addresses. So a pointer has an address, and another pointer can hold that address. The result is a "pointer to pointer." This pattern lets a function modify a pointer variable in the caller — the only way to do so in pass-by-value C. This file explains the mechanics, the diagrams, and the canonical use cases.

---

## The Declaration

```c
int x = 42;
int *p = &x;       // p holds the address of x
int **pp = &p;     // pp holds the address of p
```

`pp` has type `int **` — "pointer to pointer to int." Read pointer types right-to-left: `**` is "pointer to pointer," `int **` is "pointer to pointer to int."

`pp` is, like every other pointer, 8 bytes on a 64-bit system. The "double indirection" is conceptual; the storage is just an address.

---

## The Three-Level Diagram

Assume:
- `x` is at address `0x1000`.
- `p` is at address `0x2000`.
- `pp` is at address `0x3000`.

```
Address    Bytes (little-endian)            Variable
0x1000     2A 00 00 00                       x (int 42)
0x2000     00 10 00 00 00 00 00 00           p (pointer, value 0x1000)
0x3000     00 20 00 00 00 00 00 00           pp (pointer, value 0x2000)
```

Three variables, three locations. The values:
- `x` is `42`.
- `p` is the address of `x` (`0x1000`).
- `pp` is the address of `p` (`0x2000`).

Three useful dereferences:
- `*pp` is `p` — the value at address `0x2000`, which is `0x1000`. Type: `int *`.
- `**pp` is `x` — dereference `*pp` (which is `p`), getting the value at `0x1000`, which is `42`. Type: `int`.
- `*p` is `x` — same as `**pp` via the shorter chain. Type: `int`.

---

## The Two-Step Model, Applied Twice

To evaluate `**pp`:

Step 1: What is the value of `pp`? Answer: `0x2000`.

Step 2: What is at `0x2000`? Read 8 bytes (because `pp` is `int **`, dereferencing yields an `int *` which is 8 bytes). Get `0x1000`.

Now we have a `int *` value `0x1000`. Apply the model again for the second `*`:

Step 3: What is at `0x1000`? Read 4 bytes (`int`). Get `42`.

So `**pp == 42`. Two dereferences, two memory reads. Each dereference follows the address held in the previous result.

---

## The Canonical Use Case: Modify a Pointer in the Caller

C passes by value. If you pass a pointer to a function and the function reassigns it:

```c
void try_set(int *p) {
    int x = 42;
    p = &x;          // changes only the local copy of p
}

int main(void) {
    int *q = NULL;
    try_set(q);
    printf("%p\n", (void *)q);   // still NULL
    return 0;
}
```

`try_set` received `q` by value. Reassigning `p` inside the function doesn't affect `q` in `main`. To let the function modify the caller's pointer, pass the **address of the pointer**:

```c
void set(int **pp) {
    static int x = 42;
    *pp = &x;        // dereferences pp, writes new value to the pointer variable in the caller
}

int main(void) {
    int *q = NULL;
    set(&q);
    printf("%d\n", *q);   // 42
    return 0;
}
```

`set` receives `&q` (a `int **`). Inside, `*pp = &x` writes to the location `pp` points to — which is `q`. So after the call, `q` holds the address of `x`.

Note: `x` here is `static` so it survives after `set` returns. If `x` were a non-static local, `set` would return a dangling pointer.

---

## Use Case: Output Parameter for an Allocator

A function that allocates memory might return success/failure as an `int` and write the pointer to an output parameter:

```c
int alloc_buffer(size_t size, char **out) {
    char *buf = malloc(size);
    if (!buf) return -1;
    *out = buf;
    return 0;
}

int main(void) {
    char *buf;
    if (alloc_buffer(1024, &buf) != 0) {
        return 1;
    }
    // use buf
    free(buf);
    return 0;
}
```

The caller passes `&buf` (a `char **`). The function writes the allocated address through it.

Alternative pattern: return the pointer directly and use NULL for failure. Both are common; the choice depends on style and whether the function might return other error codes.

---

## Use Case: Linked List Insertion

```c
struct Node {
    int data;
    struct Node *next;
};

void insert_sorted(struct Node **head, int value) {
    struct Node *new_node = malloc(sizeof(struct Node));
    new_node->data = value;

    struct Node **link = head;
    while (*link != NULL && (*link)->data < value) {
        link = &(*link)->next;
    }
    new_node->next = *link;
    *link = new_node;
}
```

The function uses `struct Node **link` to traverse the list while keeping a reference to the *pointer that needs to be updated*. When we find the insertion point, `*link = new_node` writes through the right pointer — which might be the `head` itself (if inserting at the front) or some `node->next` field (if inserting in the middle).

This pattern eliminates the special-case code for "insert at front" vs "insert in the middle." With single-pointer iteration, you would need to check "is this the head?" at insertion time; with double-pointer iteration, you treat the head and internal links uniformly.

---

## Use Case: Reading `argv`

In `main`:

```c
int main(int argc, char **argv) {
    for (int i = 0; i < argc; i++) {
        printf("%s\n", argv[i]);
    }
    return 0;
}
```

`argv` has type `char **` — "pointer to (array of) pointer(s) to char." Each element `argv[i]` is a `char *` (one string). `**argv` would be the first character of the first argument.

The double indirection makes sense: `argv` points to an array; each array element is itself a pointer to a string. This is the classic "array of strings" data structure.

---

## More Levels

You can have `int ***ppp` ("pointer to pointer to pointer to int"). Each `*` adds one level of indirection.

```c
int x = 42;
int *p = &x;
int **pp = &p;
int ***ppp = &pp;
// ***ppp == 42
```

In practice, more than two levels is rare. Three levels appears in some pieces of UNIX code (e.g., `argv` to functions that need to modify it). More than three is almost always a sign of a design problem — wrap in a struct.

---

## A Confusing Case: `char **`

The type `char **` is used for two distinct things:

1. **Output parameter for a function that produces a string**:
   ```c
   void get_name(char **out) { *out = "Alice"; }
   ```
2. **An array of strings** (like `argv`):
   ```c
   char *names[] = {"Alice", "Bob", "Charlie"};
   char **p = names;
   ```

The compiler doesn't distinguish: both are `char **`. The semantics depend on how the function or code treats the pointer. Documentation matters.

---

## A Subtle Point: Indirection vs Iteration

When you write `**pp`, you do two dereferences. When you write `pp + 1`, you do pointer arithmetic on a single-level pointer (advancing by `sizeof(int *) = 8` bytes on x86-64).

```c
int *arr[3];      // arr is an array of 3 pointers
int **pp = arr;   // pp points to arr[0]
*(pp + 1);        // pp+1 advances by 8 bytes (sizeof(int *)); *(pp+1) is arr[1]
**(pp + 1);       // dereference once more: the int that arr[1] points to
```

Pointer arithmetic on a `T **` advances by `sizeof(T *)`, not by `sizeof(T)`. Don't confuse the two.

---

## Exercises

**Exercise 4.6.1** — Draw a memory diagram for:

```c
int x = 10;
int *p = &x;
int **pp = &p;
int ***ppp = &pp;
```

Assign symbolic addresses. Show the value of each variable. State the value of `*p`, `**pp`, `***ppp`.

**Exercise 4.6.2** — Write a function `void make_null(int **pp)` that sets `*pp = NULL`. Use it in `main`:

```c
int x = 5;
int *p = &x;
make_null(&p);
// after this, p is NULL
```

**Exercise 4.6.3** — Implement `bool string_dup(const char *src, char **out)` that duplicates a string and writes the new pointer to `*out`. Return `false` if allocation fails or `src` is NULL.

**Exercise 4.6.4** — Walk through the linked-list insertion code above. Trace what happens when inserting `5` into `[3 -> 7 -> 10]`. Identify what `link` points to at each step.

**Exercise 4.6.5** — The signature of `main` is `int main(int argc, char **argv)`. What is the type of `argv[0]`? Of `*argv`? Of `*argv[0]`? Of `**argv`?

---

Next: `07-const-and-pointers.md` — the four combinations of `const` and pointers, and how to read them.

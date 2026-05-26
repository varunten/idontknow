# 4.09 — Function Pointers

## The Problem This File Solves

Functions, like variables, live in memory. Their address — the address of the first byte of their compiled code in the text segment — can be stored in a variable. That variable is a **function pointer**. This file shows the syntax (notoriously awkward), the canonical use cases (callbacks, dispatch tables, plugin systems), and the patterns that make function pointers readable.

---

## Functions Have Addresses

The compiled code of every function lives in the text segment at some address. You can take the address with `&`:

```c
void hello(void) { printf("hi\n"); }

void (*fp)(void) = &hello;     // fp holds the address of hello's code
```

You can also drop the `&` — function names decay to function pointers in most contexts (similar to array decay, Stage 5.02):

```c
void (*fp)(void) = hello;      // same: implicit conversion to function pointer
```

To call through the pointer, use either of:

```c
fp();         // call (modern idiom; treats fp as a function)
(*fp)();      // explicit dereference and call (older idiom)
```

Both compile to identical code. The first form is cleaner; the second emphasizes the dereference.

---

## The Syntax

The declaration of a function pointer:

```c
return_type (*pointer_name)(parameter_types);
```

The parentheses around `*pointer_name` are essential. Without them:

```c
int *func(int);     // declares func as a function returning int *
int (*fp)(int);     // declares fp as a pointer to function taking int, returning int
```

The parentheses bind `*` to `fp`, making it a pointer. Without parentheses, the precedence makes it a function declaration.

### Examples

```c
int (*op)(int, int);              // pointer to function taking two ints, returning int
void (*callback)(void);           // pointer to function taking no args, returning void
double (*math_fn)(double);        // pointer to function taking double, returning double
int (*comparator)(const void *, const void *);   // qsort comparator type
```

The syntax is notoriously awkward — much more so than C's already-difficult pointer syntax. **Always typedef function pointer types**:

```c
typedef int (*binary_op)(int, int);
binary_op op = add;        // much cleaner

typedef void (*callback_t)(void);
callback_t cb = my_callback;
```

A typedef converts the pointer type into a named type that can be used like any other type name. New code should use typedefs (or `using` in C++) for any non-trivial function pointer type.

---

## Calling Through a Pointer

```c
int add(int a, int b) { return a + b; }
int multiply(int a, int b) { return a * b; }

int main(void) {
    int (*op)(int, int);
    op = add;
    printf("%d\n", op(3, 4));     // prints 7
    op = multiply;
    printf("%d\n", op(3, 4));     // prints 12
}
```

Calling through a function pointer is a single CPU instruction (`call rax` on x86-64, where `rax` holds the target address). The cost is roughly the same as a direct call, except the address comes from a register rather than from the instruction stream — which means the branch predictor has more work to do. For tight loops with predictable targets, modern CPUs handle this well. For highly variable targets (dispatching to many different functions), the cost can be noticeable.

---

## Canonical Use Cases

### 1. Callbacks

A function takes a function pointer as a parameter; the caller supplies a function to be invoked at the right time.

```c
void for_each(int *arr, size_t n, void (*func)(int *)) {
    for (size_t i = 0; i < n; i++) {
        func(&arr[i]);
    }
}

void print_int(int *p) { printf("%d ", *p); }
void double_int(int *p) { *p *= 2; }

int arr[] = {1, 2, 3, 4, 5};
for_each(arr, 5, print_int);     // prints 1 2 3 4 5
for_each(arr, 5, double_int);    // doubles every element
for_each(arr, 5, print_int);     // prints 2 4 6 8 10
```

`for_each` provides the iteration scaffolding; the caller provides the per-element operation. This is the foundation of many higher-order patterns (map, filter, reduce).

### 2. qsort and Other Standard Library Functions

We saw `qsort` in the previous file:

```c
int compare_ints(const void *a, const void *b) { ... }

qsort(arr, n, sizeof(int), compare_ints);
```

`qsort` takes a comparator as a function pointer. Without function pointers, you would need a separate `qsort_int`, `qsort_double`, `qsort_string`, etc. With function pointers, one `qsort` handles all types.

Other examples: `bsearch`, `atexit` (register cleanup functions), `signal` (register signal handlers), `pthread_create` (specify the thread function).

### 3. Dispatch Tables

Replace a `switch` with a table of function pointers:

```c
typedef void (*handler_t)(int arg);

void handle_a(int arg) { ... }
void handle_b(int arg) { ... }
void handle_c(int arg) { ... }

handler_t handlers[] = {handle_a, handle_b, handle_c};

void dispatch(int op, int arg) {
    if (op < 0 || op >= 3) return;
    handlers[op](arg);
}
```

A dispatch table can be faster than a `switch` when there are many cases (the CPU computes an index and jumps once, vs evaluating multiple comparisons in a switch). It's also more extensible — you can register new handlers at runtime by writing to the table.

This is the foundation of:
- Virtual function tables in C++ (each class has a table of function pointers; `obj->virtual_method()` looks up the right function via the table).
- Plugin systems where modules export function pointers.
- Interpreters that dispatch by opcode.

### 4. Polymorphism in C

C doesn't have classes, but you can simulate object-oriented dispatch with structs of function pointers:

```c
struct Shape {
    double (*area)(struct Shape *self);
    double (*perimeter)(struct Shape *self);
};

struct Rectangle {
    struct Shape base;     // first member is the vtable
    double width, height;
};

double rect_area(struct Shape *self) {
    struct Rectangle *r = (struct Rectangle *)self;
    return r->width * r->height;
}

double rect_perimeter(struct Shape *self) {
    struct Rectangle *r = (struct Rectangle *)self;
    return 2 * (r->width + r->height);
}

struct Rectangle r = {{rect_area, rect_perimeter}, 5.0, 3.0};
struct Shape *s = (struct Shape *)&r;
double a = s->area(s);   // dispatches to rect_area
```

This is roughly how C++ implements virtual functions under the hood. Each "class" has a vtable; each object has a pointer to its vtable; method calls dereference the pointer to find the right function.

For most C code, this pattern is overkill — write specialized functions instead. But it's worth knowing when porting C++ code or when you genuinely need runtime polymorphism in C.

---

## Function Pointers Aren't `void *`

You cannot portably convert between function pointers and data pointers (including `void *`):

```c
void hello(void) { ... }
void *p = (void *)hello;     // technically UB under C
void (*fp)(void) = (void (*)(void))p;   // ditto
```

The C standard treats function pointers as a distinct kind from data pointers. On most modern systems, the conversion works because both are 64-bit and live in the same address space, but it's not guaranteed.

POSIX systems require this conversion to work (for `dlsym`, which returns `void *` for both data and function symbols), so on Linux/macOS/UNIX it's safe. On portable code, prefer typed function pointers.

---

## Returning Function Pointers

Awkward syntax:

```c
int (*get_op(char op))(int, int);     // function taking a char, returning a pointer to (function taking two ints, returning int)
```

Use typedefs:

```c
typedef int (*binary_op)(int, int);

binary_op get_op(char op) {
    if (op == '+') return add;
    if (op == '*') return multiply;
    return NULL;
}
```

Much more readable. Always use a typedef for return types of this form.

---

## Function Pointer Type Compatibility

Two function pointers are compatible if their signatures match exactly: same return type, same parameter types in the same order. Differences in parameter count or type produce a different function pointer type.

```c
int (*op1)(int, int);
int (*op2)(double, int);

op1 = op2;      // ERROR: incompatible types
```

Casting between incompatible function pointer types is allowed but the result is UB if called:

```c
op1 = (int (*)(int, int))op2;   // OK to assign
op1(5, 10);                     // UB: op2's signature is different
```

Don't do this. If you need to dispatch with different signatures, use a tagged union or a small wrapper function.

---

## Calling a Function Pointer to NULL

```c
void (*fp)(void) = NULL;
fp();             // crash (SIGSEGV)
```

Calling a null function pointer dereferences null (sort of — the CPU jumps to address 0). On systems with a null guard page, this faults immediately. On embedded systems without one, the CPU may try to execute random bytes at address 0, with unpredictable results.

Always initialize function pointers (to NULL or a real function) and check before calling, especially in plugin/callback systems where the caller might forget to register a function.

---

## Exercises

**Exercise 4.9.1** — Declare a function pointer that holds the address of `strlen` (which has signature `size_t strlen(const char *)`). Assign and call.

**Exercise 4.9.2** — Write `void map(int *arr, size_t n, int (*transform)(int))` that applies `transform` to every element of `arr`. Test with a `square` transform and a `negate` transform.

**Exercise 4.9.3** — Implement a calculator using a dispatch table. Define functions `add`, `subtract`, `multiply`, `divide`, all with signature `int (*)(int, int)`. Build a `binary_op handlers[4]` and dispatch based on an input character (`'+'`, `'-'`, `'*'`, `'/'`).

**Exercise 4.9.4** — Define a typedef for "a comparator: takes two `const void *`, returns an int." Use it in a signature for a custom `qsort`-like function.

**Exercise 4.9.5** — Why is calling a NULL function pointer UB in standard C, even though dereferencing a NULL data pointer is "just" UB (which often crashes deterministically)? Speculate on the difference.

---

Next: `10-dangling-pointers.md` — pointers that survive past the lifetime of what they point to, the canonical bugs, and detection with sanitizers.

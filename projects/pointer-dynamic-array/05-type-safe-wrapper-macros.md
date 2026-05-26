# Project: Pointer-Based Dynamic Array

## 05 — Type-Safe Wrapper Macros

Add macros that take a type, so calls look type-safe and avoid the cast noise.

---

## The Macros

```c
#define DA_PUSH(da, T, val) do { \
    T _tmp = (val); \
    da_push((da), &_tmp); \
} while (0)

#define DA_GET(da, T, i) (*(T *)da_get((da), (i)))

#define DA_SET(da, T, i, val) do { \
    T _tmp = (val); \
    da_set((da), (i), &_tmp); \
} while (0)
```

Each macro takes a `T` (the type) and produces a `T`-typed expression.

`DA_PUSH(arr, int, 42)`:
- `int _tmp = 42` — local variable of type int.
- `da_push(arr, &_tmp)` — pass its address.
- The do-while wraps for safety in if/else contexts.

`DA_GET(arr, int, 0)`:
- `da_get(arr, 0)` — returns void *.
- Cast to `int *`, dereference — type int.

The user writes `int x = DA_GET(arr, int, 0)` and gets a properly-typed value.

---

## Usage

```c
DynArray *arr = da_create(sizeof(int));

DA_PUSH(arr, int, 10);
DA_PUSH(arr, int, 20);
DA_PUSH(arr, int, 30);

for (size_t i = 0; i < da_len(arr); i++) {
    int x = DA_GET(arr, int, i);
    printf("%d ", x);
}
printf("\n");
```

Output:

```
10 20 30
```

The macro hides the `void *` plumbing. The code reads almost like C++ `std::vector<int>` usage.

---

## A Type Check

The macro doesn't truly check the type — if you pass the wrong `T`, you get garbage:

```c
DynArray *arr = da_create(sizeof(int));    // element size 4
DA_PUSH(arr, int, 42);                      // OK, 4 bytes
DA_PUSH(arr, double, 3.14);                 // WRONG: copies 8 bytes
                                            // overflows array's element slot
```

The macro `DA_PUSH(arr, double, 3.14)` creates an `_tmp` of type `double` (8 bytes), and `da_push` copies `elem_size = 4` bytes (the array's setting). So we copy only the first 4 bytes of the double — likely producing a corrupted value.

For real type safety, you'd need to embed the type in the array's struct. Possible, but complex.

For our project: rely on convention. Users pass the same `T` consistently.

---

## A Diagnostic Macro

For development, check that the size matches:

```c
#define DA_PUSH_CHECKED(da, T, val) do { \
    assert(sizeof(T) == (da)->elem_size); \
    T _tmp = (val); \
    da_push((da), &_tmp); \
} while (0)
```

Asserts that `sizeof(T)` matches the array's `elem_size`. If they differ, `assert` fires.

This catches the int/double mistake at runtime in debug builds. For release builds, remove the assert by compiling with `-DNDEBUG`.

---

## A Note on Multi-Statement Macros

The `do { ... } while (0)` wrapper makes the macro a single statement:

```c
if (condition) DA_PUSH(arr, int, 42);
else DA_PUSH(arr, int, 0);
```

Without the wrapper, the second statement (`else DA_PUSH(arr, int, 0)`) would attach to the `if` differently, and the macros would not be substitutable for "a single statement."

The do-while idiom is standard in C macros for this reason.

---

## Using Compound Literals (C99)

An alternative to `_tmp`:

```c
#define DA_PUSH_LIT(da, T, val) da_push((da), &(T){val})
```

`(T){val}` is a **compound literal** (C99): an anonymous object of type T with value val. Its address is valid in the surrounding scope.

```c
DA_PUSH_LIT(arr, int, 42);
// expands to: da_push(arr, &(int){42});
```

Cleaner. The compound literal exists in the surrounding scope; we take its address and pass it. The compiler treats it like any other local.

For C99+ code, compound literals are idiomatic. Use them.

---

## A Full Example

```c
int main(void) {
    DynArray *arr = da_create(sizeof(int));
    
    for (int i = 0; i < 10; i++) {
        DA_PUSH(arr, int, i * i);
    }
    
    for (size_t i = 0; i < da_len(arr); i++) {
        printf("[%zu] = %d\n", i, DA_GET(arr, int, i));
    }
    
    DA_SET(arr, int, 5, 999);
    printf("After set: arr[5] = %d\n", DA_GET(arr, int, 5));
    
    da_destroy(arr);
    return 0;
}
```

Reads almost like C++. The macros are doing the type erasure work behind the scenes.

---

## Trade-Offs

Type-safe macros are convenient but not perfectly safe:

- They don't enforce element type consistency across calls.
- They expand to multiple statements (the `do-while` wrapper).
- They evaluate arguments more than once if not careful (we use `_tmp` to avoid this).
- They don't provide IDE/autocomplete benefits the same way templates do.

For a learning project: macros are fine. For production: consider if a fully type-safe approach (code generation, separate types per element type) might be better, despite the verbosity.

---

## Exercises

**Exercise** — Implement the macros. Test on int, double, and a struct.

**Exercise** — Try `DA_PUSH(arr, double, 3.14)` on an int-sized array. Verify it produces garbage. Then add the size-check assert. Verify the assert catches it.

**Exercise** — Use compound literals (`(T){val}`) instead of `_tmp`. Compare assembly.

**Exercise** — Use the macros with a struct: `DA_PUSH(arr, struct Point, ((struct Point){.x = 1, .y = 2}))`. Get back, verify the fields.

**Exercise** — Write a macro `DA_FOREACH(da, T, var, body)` that iterates with a typed variable. Test it.

---

Next: `06-testing-and-sanitizing.md` — comprehensive test suite.

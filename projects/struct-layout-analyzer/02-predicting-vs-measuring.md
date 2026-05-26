# Project: Struct Layout Analyzer

## 02 — Predicting vs Measuring

Compare the analyzer's predictions to the actual compiler-produced layout. Use `offsetof` to verify.

---

## The Test Pattern

For each struct definition, we:
1. Define the struct in actual C code.
2. Use `offsetof` and `sizeof` to extract its actual layout.
3. Run the analyzer with the same fields.
4. Compare.

If they match, the algorithm is correct. If they differ, either the algorithm is wrong or the compiler uses a different rule (e.g., `__attribute__((packed))`).

---

## A Test Harness

```c
#define COMPARE(struct_type, ...) do { \
    struct field_spec specs[] = { __VA_ARGS__ }; \
    size_t n = sizeof(specs) / sizeof(specs[0]); \
    struct layout predicted; \
    compute_layout(specs, n, &predicted); \
    \
    printf("Comparing %s:\n", #struct_type); \
    printf("  Predicted size: %zu\n", predicted.total_size); \
    printf("  Actual size:    %zu\n", sizeof(struct_type)); \
    if (predicted.total_size == sizeof(struct_type)) { \
        printf("  MATCH\n"); \
    } else { \
        printf("  MISMATCH\n"); \
    } \
} while (0)
```

Use:

```c
struct Foo { char a; int b; char c; };

COMPARE(struct Foo,
    {"a", sizeof(char), _Alignof(char)},
    {"b", sizeof(int),  _Alignof(int)},
    {"c", sizeof(char), _Alignof(char)}
);
```

Expected: predicted size = actual size = 12. MATCH.

---

## Field-Level Comparison

To compare each field's offset, we need a way to extract offsets from the real struct. Macros help:

```c
#define COMPARE_FIELD(struct_type, predicted, i, field_name) do { \
    size_t actual = offsetof(struct_type, field_name); \
    size_t predicted_off = predicted.fields[i].offset; \
    if (actual == predicted_off) { \
        printf("  %s: offset %zu (MATCH)\n", #field_name, actual); \
    } else { \
        printf("  %s: offset %zu predicted %zu (MISMATCH)\n", \
               #field_name, actual, predicted_off); \
    } \
} while (0)
```

Use:

```c
struct Foo { char a; int b; char c; };

struct field_spec specs[] = {
    {"a", sizeof(char), _Alignof(char)},
    {"b", sizeof(int),  _Alignof(int)},
    {"c", sizeof(char), _Alignof(char)}
};
struct layout l;
compute_layout(specs, 3, &l);
COMPARE_FIELD(struct Foo, l, 0, a);
COMPARE_FIELD(struct Foo, l, 1, b);
COMPARE_FIELD(struct Foo, l, 2, c);
```

For each field, print predicted vs actual offset.

---

## A Suite of Tests

```c
void run_tests(void) {
    {
        struct A { char a; int b; char c; };
        // Predicted: 12. Actual: 12.
    }
    {
        struct B { double d; int i; char c; };
        // Predicted: 16. Actual: 16.
    }
    {
        struct C { char a; double b; };
        // Predicted: 16. Actual: 16.
    }
    {
        struct D { int a; int b; int c; };
        // Predicted: 12. Actual: 12.
    }
    {
        struct E { char arr[10]; int x; };
        // Field "arr" has size 10, alignment 1.
        // Predicted: round(10, 4) + 4 = 16.
    }
}
```

For each, build specs, predict, compare to actual.

If all match, the algorithm is solid.

---

## When Predictions Fail

Reasons the predictor may disagree with the compiler:

1. **`__attribute__((packed))`**: removes padding; the compiler's actual size is smaller.
2. **`__attribute__((aligned(N)))`**: forces a stricter alignment than natural.
3. **Compiler-specific extensions**: e.g., MSVC's `#pragma pack`.
4. **Non-standard types**: `__int128`, SIMD types may have unusual alignments.
5. **Bit-fields**: completely different rules; not covered here.

For our project: assume standard C without these extensions. The predictor should match.

If you encounter a mismatch, investigate:

```bash
$ gcc -Wpadded -c code.c
warning: padding struct to align 'b'
```

`-Wpadded` warns about padding. Useful for spotting layout decisions.

---

## A Diagnostic Tool

Print both predicted and actual layouts side-by-side:

```c
void diagnose(const char *struct_name, size_t actual_size, struct layout *predicted) {
    printf("===== %s =====\n", struct_name);
    printf("Actual size: %zu, predicted: %zu\n", actual_size, predicted->total_size);
    if (actual_size != predicted->total_size) {
        printf("MISMATCH!\n");
    }
    print_layout(predicted);
    printf("\n");
}
```

Run on each test struct. Visually compare to `offsetof` values.

---

## Exercises

**Exercise** — Run the predictor on 5 test structs. Verify all match the actual layout.

**Exercise** — Add `__attribute__((packed))` to a test struct. Run the predictor and compare to actual. Why do they disagree?

**Exercise** — Add `__attribute__((aligned(16)))` to a field. How does the actual layout change? Update the predictor.

**Exercise** — Predict and verify the layout of `struct sockaddr_in` (from `<netinet/in.h>`). It's a standard struct with well-known layout.

**Exercise** — Why might the C standard not require predictable layouts? Refer to ABI variation.

---

Next: `03-the-field-reorder-optimizer.md` — finding the smaller layout.

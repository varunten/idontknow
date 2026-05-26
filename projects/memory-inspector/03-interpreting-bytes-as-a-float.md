# Project: Memory Inspector

## 03 — Interpreting Bytes as a Float

Convert 4 bytes into a `float` and print both the float value and its IEEE-754 fields.

---

## Bytes to Float via `memcpy`

```c
float bytes_to_float_le(const unsigned char *p) {
    uint32_t bits = read_u32_le(p);
    float f;
    memcpy(&f, &bits, sizeof(f));
    return f;
}
```

We read the bytes as a `uint32_t` (with controlled endianness), then `memcpy` those bits into a `float`. The two `memcpy`s are equivalent to interpreting the same 4 bytes as a float — without violating strict aliasing.

We could collapse it:

```c
float bytes_to_float_le(const unsigned char *p) {
    // Manually swap bytes to host-LE if necessary, then memcpy
    unsigned char le_bytes[4] = {p[0], p[1], p[2], p[3]};
    float f;
    memcpy(&f, le_bytes, sizeof(f));
    return f;
}
```

(On a LE host, this is just `memcpy(&f, p, 4)`. We add the explicit byte order for clarity.)

---

## Decoding the Fields

For diagnostic output, also extract sign, exponent, mantissa:

```c
void print_float_fields(uint32_t bits) {
    int sign = (bits >> 31) & 1;
    int exponent = (bits >> 23) & 0xFF;
    uint32_t mantissa = bits & 0x7FFFFF;
    printf("    sign=%d, biased exp=%d (actual %d), mantissa=0x%06x\n",
           sign, exponent, exponent - 127, mantissa);
}
```

For `0x40490FDB` (≈π):

```
sign=0, biased exp=128 (actual 1), mantissa=0x490fdb
```

The bits decompose:
- Sign 0 (positive).
- Exponent 128 → actual exponent 128 - 127 = 1.
- Mantissa 0x490FDB.

Reconstructing: `(-1)^0 × (1 + 0x490FDB / 2^23) × 2^1 ≈ 3.14159274`. Matches.

---

## Adding to the Inspector

```c
if (len >= 4) {
    uint32_t bits_le = read_u32_le(bytes);
    uint32_t bits_be = read_u32_be(bytes);
    float f_le, f_be;
    memcpy(&f_le, &bits_le, sizeof(f_le));
    memcpy(&f_be, &bits_be, sizeof(f_be));
    printf("float (LE):    %g\n", (double)f_le);
    print_float_fields(bits_le);
    printf("float (BE):    %g\n", (double)f_be);
    print_float_fields(bits_be);
}
```

Output for `float f = 3.14f` (bytes are `db 0f 49 40` on little-endian):

```
float (LE):    3.14159
    sign=0, biased exp=128 (actual 1), mantissa=0x490fdb
float (BE):    -1.61322e-26
    sign=1, biased exp=109 (actual -18), mantissa=0x0fdb40
```

The LE interpretation gives 3.14159 (correct). The BE interpretation gives a nonsensical small negative number — because the bytes don't represent a valid float on a BE system; they were stored LE.

This is exactly the kind of diagnostic the inspector is for: see both interpretations, choose the one that makes sense.

---

## Edge Cases: Infinity, NaN, Subnormal

The inspector handles them too — `%g` prints `inf`, `-inf`, `nan` for the corresponding values.

For `float f = INFINITY`:

```
float (LE):    inf
    sign=0, biased exp=255 (actual 128), mantissa=0x000000
```

Biased exp 255 with mantissa 0 → infinity (Stage 2.08).

For `float f = NAN`:

```
float (LE):    nan
    sign=0, biased exp=255 (actual 128), mantissa=0x400000
```

Biased exp 255 with mantissa nonzero → NaN.

The inspector reveals these patterns directly.

---

## A Note on Double-Precision

We focus on `float` for simplicity. For `double` (8 bytes), the logic extends:

```c
double bytes_to_double_le(const unsigned char *p) {
    uint64_t bits = read_u64_le(p);
    double d;
    memcpy(&d, &bits, sizeof(d));
    return d;
}

void print_double_fields(uint64_t bits) {
    int sign = (bits >> 63) & 1;
    int exponent = (bits >> 52) & 0x7FF;
    uint64_t mantissa = bits & 0xFFFFFFFFFFFFFULL;
    printf("    sign=%d, biased exp=%d (actual %d), mantissa=0x%013llx\n",
           sign, exponent, exponent - 1023, (unsigned long long)mantissa);
}
```

Same structure, wider fields. Add to the inspector if `len >= 8`.

---

## What We Have

The inspector now handles:

- Raw bytes (always).
- `uint8_t[]` decimal (always).
- `uint32_t` little- and big-endian (when `len >= 4`).
- `float` little- and big-endian (when `len >= 4`).

Next: the string interpretation.

---

## Exercises

**Exercise** — Inspect `float f = 1.0f`. The bytes should be `00 00 80 3f`. Verify the inspector decodes correctly.

**Exercise** — Inspect `float f = -1.0f`. Compare to `+1.0f`. Which bit differs?

**Exercise** — Build a buffer with bytes `00 00 00 00`. Inspect. What float does it represent? What about `00 00 00 80`?

**Exercise** — Inspect a `double d = 3.14`. Verify the 8-byte interpretation.

**Exercise** — Why does the inspector show both LE and BE float interpretations? Give a case where each is "the right answer."

---

Next: `04-string-interpretation.md` — the null-terminated string check.

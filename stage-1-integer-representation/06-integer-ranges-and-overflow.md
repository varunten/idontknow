# 1.06 — Integer Ranges and Overflow

## The Problem This File Solves

Every integer type has a finite range. Operations that would produce a result outside that range cause **overflow**, and the result that ends up in the variable is not the mathematical answer. This file collects the ranges of all common types in one reference, defines overflow precisely at the bit level, and previews the difference between unsigned overflow (well-defined) and signed overflow (undefined). The next two files dive into each case.

---

## Ranges of Common Integer Types

| Type        | Bits | Signed range                                              | Unsigned range            |
|-------------|------|-----------------------------------------------------------|---------------------------|
| `int8_t` / `uint8_t`   | 8    | -128 to +127                                  | 0 to 255                  |
| `int16_t` / `uint16_t` | 16   | -32,768 to +32,767                            | 0 to 65,535               |
| `int32_t` / `uint32_t` | 32   | -2,147,483,648 to +2,147,483,647              | 0 to 4,294,967,295        |
| `int64_t` / `uint64_t` | 64   | -9,223,372,036,854,775,808 to +9,223,372,036,854,775,807 | 0 to 18,446,744,073,709,551,615 |

The boundary values have standard macros from `<limits.h>` (`INT_MIN`, `INT_MAX`, `UINT_MAX`, ...) or from `<stdint.h>` (`INT8_MIN`, `INT32_MAX`, `UINT64_MAX`, ...). Use these constants in code; do not hardcode the numbers.

A useful pattern to memorize, derived from two's complement:

- N-bit **unsigned** range: `0` to `2^N - 1`.
- N-bit **signed** range: `-2^(N-1)` to `+(2^(N-1) - 1)`.

The unsigned max is one bit's worth larger than the signed max. The signed min is one further in magnitude than the signed max (the asymmetric range from `04-twos-complement.md`).

---

## What Overflow Means at the Bit Level

Overflow occurs when an arithmetic operation produces a result that does not fit in the destination type. At the hardware level, the operation still happens — the adder runs, produces N bits — but the bits no longer represent the mathematical answer correctly.

### Unsigned Addition Overflow

```
uint8_t a = 200;     // 1100 1000
uint8_t b = 100;     // 0110 0100

a + b = 300         ← mathematical answer
But 300 = 0001 0010 1100 (9 bits)
The low 8 bits are 0010 1100 = 44.

The carry-out bit is 1 (bit 8 was set).
The 8-bit register holds 44 (= 300 - 256).
```

The mathematical result was 300; the stored result is 44, which is `300 mod 256`. This is **wrapping** behavior: the result is the mathematical answer reduced modulo `2^N`.

### Signed Addition Overflow

```
int8_t a = 100;      // 0110 0100
int8_t b = 50;       // 0011 0010

a + b = 150         ← mathematical answer
But 150 doesn't fit in int8_t (max is +127).
Bit pattern: 1001 0110 = -106 in two's complement.

Result: -106. The mathematical answer was +150.
```

The stored value is `150 - 256 = -106` (equivalent to wrapping `+150` around the negative side of the range). But this is the *hardware* behavior; the C standard does not promise this behavior for signed types. Under the C standard, the entire program's behavior is undefined when signed overflow occurs. The optimizer can use this to transform code.

---

## Why the Hardware Behavior and C Behavior Differ

The hardware (x86, ARM, every actual CPU) wraps signed overflow modulo `2^N`. This is what two's complement gives you naturally — the adder doesn't know about sign, so it produces the same bits as unsigned wrap-around.

But **the C standard says signed overflow is undefined behavior**. Why the mismatch?

1. **Legacy.** C was designed in an era when not all machines used two's complement; some used ones' complement or sign-magnitude. The standard couldn't promise wrap-around behavior because it varied by machine. C23 mandates two's complement, but signed overflow remains UB for the next reason.

2. **Optimization.** Compilers exploit "signed overflow is impossible" to optimize aggressively. If the compiler knew signed overflow wraps, it could not safely transform `i + 1 > i` to `true`, could not promote loop counters to wider types without a bounds check, could not assume `a + b > a` implies `b > 0`. These optimizations matter for performance.

For now: **unsigned overflow wraps and is defined; signed overflow is undefined behavior, even though the underlying hardware wraps the same way.** The compiler may exploit this difference in ways that produce code that looks wrong but is legal.

---

## Overflow in Other Operations

### Subtraction

```
uint8_t a = 5;
uint8_t b = 10;
a - b = ?            // Mathematical answer: -5. uint8_t cannot hold negatives.

5 - 10 = 5 + (-10) = 5 + 246 (the two's complement of 10 in 8 bits) = 251.
Bits: 0000 0101 + 1111 0110 = 1111 1011 = 251.

Result: 251 (= -5 mod 256). Defined for unsigned.
```

For signed types, signed subtraction overflow occurs when the result doesn't fit. `INT_MIN - 1` and `INT_MAX - (-1)` both overflow. Both are UB.

### Multiplication

Multiplication can overflow dramatically because the result can be up to 2N bits wide.

```
uint16_t a = 50000;
uint16_t b = 50000;
a * b = ?            // Mathematical answer: 2,500,000,000.
                     // 2^32 = 4,294,967,296. So mathematical answer < 2^32 but > 2^16.
                     // Stored in uint16_t: 2,500,000,000 mod 2^16 = 27904.
```

In C, the operands are first promoted to `int` (which is at least 32 bits) before multiplication. So in C, `a * b` would actually compute the 32-bit product 2,500,000,000 — but `INT_MAX` is 2,147,483,647 on 32-bit `int` platforms, so the value 2,500,000,000 overflows `int`. Whether that overflow is defined depends on whether the result fits in `unsigned int` (it does, since `UINT_MAX` ≥ 2,500,000,000 on 32-bit platforms). But the integer promotion rules in C are subtle and account for many real bugs.

For now, the takeaway: multiplication overflows are common and easy to miss. When multiplying two large values of the same type, the result might not fit in that type even when each operand seems small.

### Division and Shifts

Division does not "overflow" in the usual sense, except for one case: `INT_MIN / -1` in signed arithmetic. Mathematically, the answer is `-INT_MIN`, which is one greater than `INT_MAX` — it doesn't fit. This is **undefined behavior** (and on x86, it raises a hardware exception, just like division by zero).

Shifts have their own rules (Stage 1.09).

---

## Integer Promotion: A Trap

In C, when you perform arithmetic on small types (`char`, `short`, `int8_t`, `int16_t`), the operands are first **promoted** to `int` (or `unsigned int` if the value doesn't fit in `int`). This is called **integer promotion**, governed by C17 §6.3.1.1.

A subtle consequence:

```c
uint8_t a = 200;
uint8_t b = 100;
uint8_t c = a + b;
```

The expression `a + b` is computed as `((int)a + (int)b)`, which is `300` — an `int` value, no overflow. The assignment to `c` then truncates to 8 bits, producing 44.

So the overflow doesn't happen during the addition; it happens during the assignment (or, more precisely, during the implicit conversion to `uint8_t`). For unsigned destination types, the conversion is defined: the result is `(a + b) mod 2^N`. For signed destination types where the value doesn't fit, the result is **implementation-defined** (not undefined, but the compiler chooses how to handle it, usually by truncation).

Promotion also bites with mixed signedness:

```c
int a = -1;
unsigned int b = 1;
if (a < b) { ... }   // FALSE — a is converted to unsigned, becoming UINT_MAX
```

The signed `-1` is converted to `unsigned int`, becoming `4,294,967,295` (UINT_MAX). The comparison `4294967295 < 1` is false. Many real bugs come from this rule. The compiler usually warns; pay attention.

> **[COMMON MISTAKE]**
>
> Assuming `uint8_t + uint8_t` produces a `uint8_t` result. It doesn't. C promotes both operands to `int` first, computes the addition in `int`, and only converts to `uint8_t` at assignment. This matters when the intermediate value is checked, printed, or used in a wider context.

---

## How to Detect Overflow

Several approaches:

1. **Check the operands before the operation.** For unsigned addition, overflow occurs iff `a + b < a` (because `a + b` wraps below `a` only when overflow happened, since both are non-negative).

```c
uint32_t a, b, c;
c = a + b;
if (c < a) {
    // overflow
}
```

2. **Use builtins.** GCC and Clang provide `__builtin_add_overflow`, `__builtin_sub_overflow`, `__builtin_mul_overflow` that return a boolean indicating overflow. These compile to a single instruction on most platforms.

```c
uint32_t c;
if (__builtin_add_overflow(a, b, &c)) {
    // overflow
}
```

3. **Check using wider types.** Compute the operation in `uint64_t`, then check whether the result fits in 32 bits.

```c
uint64_t wide = (uint64_t)a + (uint64_t)b;
if (wide > UINT32_MAX) {
    // overflow
}
uint32_t c = (uint32_t)wide;
```

4. **Use checked arithmetic libraries.** Rust's checked arithmetic, C++20's `<numeric>`, etc.

In safety-critical or security-critical code, **every** integer operation that could overflow should have an overflow check. In ordinary code, you can be more relaxed, but be aware of the boundaries.

---

## Exercises

**Exercise 1.6.1** — For each of `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, write the maximum and minimum representable values both in decimal and in hex.

**Exercise 1.6.2** — Compute these `uint8_t` operations and give the wrapped result:

```
200 + 100
255 + 1
0 - 1
50 * 10
```

**Exercise 1.6.3** — Compute these `int8_t` operations and give the bit-level (wrapping) result. State for each whether the operation would be undefined behavior under C.

```
100 + 50
INT8_MAX + 1
INT8_MIN - 1
-INT8_MIN
INT8_MIN / -1
```

**Exercise 1.6.4** — Write a function `bool safe_add_u32(uint32_t a, uint32_t b, uint32_t *out)` that adds `a` and `b`, stores the result in `*out`, and returns `false` if overflow would occur (without invoking UB to detect it). Hint: see the `a + b < a` trick above.

**Exercise 1.6.5** — `INT_MAX` is `2147483647` on 32-bit-int platforms. What is the result of `INT_MAX + 1` on x86 under GCC `-O0`? What does the C standard say about this expression? (Hint: the two answers are not the same.)

---

Next: `07-unsigned-overflow-is-defined.md` — the formal guarantee, what you can rely on, and why unsigned arithmetic is the safe choice for bit manipulation.

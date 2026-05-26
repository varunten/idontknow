# Project: Hex Viewer

## 02 — Printing Hex Values

We can read bytes. Now print them in hex format: two hex digits per byte, separated by spaces, with a wider gap after the 8th byte.

---

## The `%02x` Format Specifier

```c
printf("%02x", byte);
```

Decoding the format string:
- `%` introduces a format specifier.
- `0` is the **flag**: pad with leading zeros (not spaces).
- `2` is the **minimum width**: at least 2 characters.
- `x` is the **conversion**: format as lowercase hex.

Combined: print as hex, padded with leading zero to at least 2 digits.

Why `02`? A single-digit hex value (`0x0F` = 15) prints as `f` with `%x`, but `0f` with `%02x`. To keep columns aligned, every byte must be exactly 2 characters wide.

For uppercase: `%02X`. `hexdump -C` uses lowercase; we will too.

---

## Printing One Row of Hex Bytes

```c
for (size_t i = 0; i < n; i++) {
    printf("%02x ", buffer[i]);
}
```

This prints each byte as 2 hex digits followed by a space. After the loop, we've printed `n * 3` characters (16 bytes → 48 chars). The trailing space is unnecessary at the very end but harmless.

Output for `Hello, world!` plus newline plus 2 null bytes:

```
48 65 6c 6c 6f 2c 20 77 6f 72 6c 64 21 0a 00 00 
```

Almost right. `hexdump -C` adds an extra space between the 8th and 9th byte for readability:

```
48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a 00 00
```

Note the wider gap (two spaces) between `77` and `6f`. We can produce this:

```c
for (size_t i = 0; i < n; i++) {
    printf("%02x ", buffer[i]);
    if (i == 7) printf(" ");    // extra space after the 8th byte
}
```

Or, equivalently:

```c
for (size_t i = 0; i < n; i++) {
    if (i == 8) printf(" ");
    printf("%02x ", buffer[i]);
}
```

Both work. Pick the one you find clearer.

---

## A Minimal "Read and Print Hex" Program

Combining file reading and hex printing:

```c
#include <stdio.h>

int main(int argc, char **argv) {
    FILE *f = (argc > 1) ? fopen(argv[1], "rb") : stdin;
    if (f == NULL) { perror("fopen"); return 1; }

    unsigned char buffer[16];
    size_t n;
    while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
        for (size_t i = 0; i < n; i++) {
            if (i == 8) printf(" ");
            printf("%02x ", buffer[i]);
        }
        printf("\n");
    }

    if (argc > 1) fclose(f);
    return 0;
}
```

Test:

```bash
$ echo "Hello, world!" > test.txt
$ ./hexview test.txt
48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a 
```

One row, since the file is 14 bytes (less than 16). The row is incomplete — only 14 hex pairs followed by spaces. We'll fix this in `05-aligning-partial-rows.md`.

---

## A Note on `%x` vs `%X`

```c
printf("%02x\n", 255);    // "ff"
printf("%02X\n", 255);    // "FF"
```

Lowercase (`%x`) and uppercase (`%X`) differ only in the letter case. `hexdump -C` uses lowercase. The `xxd` tool uses uppercase by default but has a flag to switch. The standard library doesn't care; pick the case that matches your needs.

For this project: lowercase, to match `hexdump -C`.

---

## A Note on `%hhx` vs `%x`

```c
unsigned char byte = 0xFF;
printf("%x\n", byte);     // "ff" — usually works
printf("%hhx\n", byte);   // "ff" — explicit
```

`%x` expects an `int`. Due to integer promotion, `unsigned char` is promoted to `int`, so passing `byte` works — but if `byte` had a high bit set, the promotion might (in theory) extend it as a sign. For `unsigned char` to `int`, the promotion is zero-extension, so it's fine.

`%hhx` is the explicit "short short hex" — print the byte's value. Some style guides prefer it for clarity; the standard library treats `%x` and `%hhx` identically for `unsigned char` arguments.

We'll use `%02x` for simplicity, since it's what `hexdump -C` produces and the promotion behavior is well-defined.

---

## A Common Confusion: Hex Output Width

```c
printf("%2x", 0);     // " 0"  — pad with space
printf("%02x", 0);    // "00"  — pad with zero
printf("%x", 0);      // "0"   — no padding
```

The leading `0` flag is what gives zero-padding. Without it, the width is achieved with spaces. For our purposes, zero-padding is correct: each byte must be exactly 2 hex digits.

---

## Verifying Against `hexdump -C`

Run both on the same file:

```bash
$ hexdump -C test.txt
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a        |Hello, world!.|

$ ./hexview test.txt
48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a 
```

Differences from `hexdump -C`:
- Our output lacks the offset column (left of the bytes). Add in `04`.
- Our output lacks the ASCII column (right of the bytes). Add in `03`.
- The trailing space after the last byte: visible in our output, not in `hexdump -C`. Cosmetic; fixed in integration.
- Partial rows: not padded in our output. Add in `05`.

We'll add each in subsequent files.

---

## Exercises

**Exercise** — Modify the program to print each row's bytes. Test on `Hello, world!`. Compare to `hexdump -C`. Note the missing pieces.

**Exercise** — Change `%02x` to `%X`. What happens? To `%2x`?

**Exercise** — Print without the extra space after byte 8. Compare to `hexdump -C` output side-by-side. Why is the extra space visually helpful?

**Exercise** — Print using `%hhx` instead of `%02x`. Are the outputs identical for `unsigned char` arguments?

**Exercise** — Why is zero-padding (`%02x`) preferred over space-padding (`%2x`) for hex output?

---

Next: `03-the-printable-ascii-column.md` — adding the ASCII view at the right.

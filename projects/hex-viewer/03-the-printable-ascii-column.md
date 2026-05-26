# Project: Hex Viewer

## 03 — The Printable-ASCII Column

The rightmost column of hex-dump output shows each byte as a character if it's printable, otherwise as a period. This file implements that.

---

## The Printable Range

ASCII characters from `0x20` (space) through `0x7E` (tilde) are printable. Outside this range:

- `0x00`–`0x1F`: control characters (null, tab, newline, etc.).
- `0x7F`: DEL (control character).
- `0x80`–`0xFF`: extended ASCII / Latin-1 (not standard printable ASCII; bytes here may be parts of UTF-8 multi-byte sequences).

`hexdump -C` shows everything outside `0x20`–`0x7E` as `.`.

```c
bool is_printable(unsigned char b) {
    return b >= 0x20 && b <= 0x7E;
}
```

`unsigned char` is essential — see `01` for why. With signed `char`, byte values 128–255 would compare negative, breaking the `b >= 0x20` test.

---

## Printing One Character

```c
if (is_printable(byte)) {
    printf("%c", byte);
} else {
    printf(".");
}
```

`%c` prints a single character given its byte value. For printable bytes, output is the character; for others, a period.

Equivalent shorter form:

```c
printf("%c", is_printable(byte) ? byte : '.');
```

The ternary chooses the byte or the period; `%c` prints whichever.

---

## Printing the ASCII Column

After printing the hex bytes, print the ASCII view:

```c
printf("|");
for (size_t i = 0; i < n; i++) {
    unsigned char byte = buffer[i];
    printf("%c", (byte >= 0x20 && byte <= 0x7E) ? byte : '.');
}
printf("|\n");
```

The `|...|` delimiters match `hexdump -C`'s style.

---

## A Concern: Special Characters in the Output

The byte `0x7C` is `|`. In our ASCII column, we'd print `|` — which conflicts with the delimiters:

```
|Hello | world|
```

Looks confusing, but it's what `hexdump -C` does too. The delimiters are not escaped or removed; if the data happens to contain `|`, it just appears. Visually distinguishable in practice; not a real bug.

Other concerns: terminal escape sequences. If a byte is `0x1B` (ESC), we print `.` (it's not printable). Good. But what if the hex column inadvertently contained ESC characters? It doesn't — we always print hex digits.

---

## Integrating: Both Columns

```c
#include <stdio.h>

int main(int argc, char **argv) {
    FILE *f = (argc > 1) ? fopen(argv[1], "rb") : stdin;
    if (f == NULL) { perror("fopen"); return 1; }

    unsigned char buffer[16];
    size_t n;
    while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
        // Hex column
        for (size_t i = 0; i < n; i++) {
            if (i == 8) printf(" ");
            printf("%02x ", buffer[i]);
        }
        // ASCII column
        printf("|");
        for (size_t i = 0; i < n; i++) {
            unsigned char byte = buffer[i];
            printf("%c", (byte >= 0x20 && byte <= 0x7E) ? byte : '.');
        }
        printf("|\n");
    }

    if (argc > 1) fclose(f);
    return 0;
}
```

Test:

```bash
$ ./hexview test.txt
48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a |Hello, world!.|
```

Two columns. Missing: the offset (column 1) and padding for partial rows.

Compare to `hexdump -C`:

```
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a        |Hello, world!.|
```

Three differences remain:

1. No offset column on the left.
2. Hex column not padded to 16 bytes when the row is partial. (Notice `hexdump -C` has trailing spaces filling out the column.)
3. (Cosmetic) Our hex column has a trailing space before the ASCII delimiter.

We'll address (1) in the next file (`04`), (2) and (3) in `05`.

---

## Edge Case: Empty File

If the file has 0 bytes, the `while` loop never executes, and no output is produced. This is correct: `hexdump -C` also produces no output for an empty file (well, it produces a single line "00000000" indicating "end of file at offset 0," but our simpler version omits this).

If you want to match `hexdump -C` exactly, you could print:

```
00000000
```

at the end. We'll skip this detail.

---

## Edge Case: Files With No Printable Characters

A binary file of all-`0xFF` bytes:

```
ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff |................|
```

Sixteen `.` characters. Valid.

Test by hand-crafting such a file:

```bash
$ python3 -c "import sys; sys.stdout.buffer.write(b'\xff' * 16)" > all_ff.bin
$ ./hexview all_ff.bin
ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff |................|
```



---

## A Note on `isprint`

The C standard library has `isprint(c)` from `<ctype.h>`:

```c
#include <ctype.h>
isprint(c);     // returns non-zero if c is printable in the current locale
```

This is *almost* what we want, but it's locale-dependent. In the default "C" locale, `isprint` returns true for `0x20`–`0x7E`. In other locales (UTF-8, Latin-1), it may return true for additional bytes.

For our purposes (matching `hexdump -C`, which uses ASCII), we want the byte-exact range. So we use our own `is_printable`, not `isprint`.

If you want to match `hexdump -C`'s behavior on extended ASCII, the simpler comparison is correct. If you want locale-aware printing (which most code does not), use `isprint` and accept the locale dependence.

---

## Exercises

**Exercise** — Compile and run the program above. Compare to `hexdump -C` on the same file. Identify the remaining differences.

**Exercise** — Write a file containing all 256 byte values (0x00 through 0xFF). Run your program. Which bytes appear as `.` in the ASCII column?

**Exercise** — Modify your `is_printable` to also accept extended Latin-1 characters (0xA0–0xFF). Compare against `hexdump -C`. Different in what way?

**Exercise** — Why does `hexdump -C` show non-printable bytes as `.` rather than skipping them or showing an escape sequence?

**Exercise** — What happens if the file contains the literal character `.`? Show what your output looks like and how the ambiguity might cause confusion.

---

Next: `04-the-offset-column.md` — the leftmost column with the file position.

# Project: Memory Inspector

## 04 — String Interpretation

Check if the bytes form a valid C string: scan for a null terminator within `len` bytes, verify that preceding bytes are printable, print as string if so.

---

## The Check

```c
bool is_valid_string(const unsigned char *bytes, size_t len, size_t *string_len) {
    for (size_t i = 0; i < len; i++) {
        if (bytes[i] == 0) {
            *string_len = i;
            return true;
        }
        // Allow printable ASCII; reject control characters except tab/newline maybe
        if (bytes[i] < 0x20 || bytes[i] > 0x7E) {
            return false;
        }
    }
    return false;     // no null terminator within len
}
```

We scan up to `len` bytes:
- If we find a `\0`, success: the string is `i` characters long.
- If we find a non-printable byte before any null, this isn't a string.
- If we reach `len` without a null, no string (could be truncated, could be binary).

Variant: also accept common whitespace (`\t`, `\n`, `\r`) as "printable" — most strings allow them.

---

## Adding to the Inspector

```c
size_t str_len;
if (is_valid_string(bytes, len, &str_len)) {
    printf("String:        \"%.*s\" (length %zu)\n", (int)str_len, bytes, str_len);
} else {
    printf("String:        (not a valid string)\n");
}
```

`%.*s` prints a substring of specified length — useful when there's no null in our buffer (e.g., if we want to print fewer chars than the buffer holds).

Output for `inspect("Hello", 6)`:

```
String:        "Hello" (length 5)
```

The 6th byte is the null terminator. The string is 5 characters.

Output for `inspect(&some_int, 4)`:

```
String:        (not a valid string)
```

Probably no null in the integer's bytes, or non-printable bytes.

---

## Edge Cases

### Empty String

```c
char s[] = "";
inspect(s, 1);
```

Bytes: `00`. The first byte is the null. String length 0.

```
String:        "" (length 0)
```

Valid.

### String Exactly Fills the Buffer

```c
char s[] = "Hi";
inspect(s, 2);     // doesn't include the null at s[2]
```

We scan bytes `48 69`. No null. The function returns false.

```
String:        (not a valid string)
```

Correct — there's no terminator in our 2-byte view.

### Embedded Null

```c
char s[] = {0x48, 0x69, 0x00, 0x21, 0x00};   // "Hi\0!\0"
inspect(s, 5);
```

The scan finds null at index 2. The string interpretation is "Hi" (length 2). The bytes after the null aren't part of the string.

```
String:        "Hi" (length 2)
```

This is the C convention: a string ends at the first null. The bytes after are ignored.

### Non-Printable in the Middle

```c
char s[] = {0x48, 0x69, 0x07, 0x00};   // "Hi\a\0"  (bell character)
inspect(s, 4);
```

The scan reaches `0x07` (bell, control char). Not printable. Return false.

```
String:        (not a valid string)
```

This is strict. You could relax to accept some control characters. Implementation choice.

---

## What We Have

The inspector now handles five interpretations:

1. Raw bytes (hex).
2. `uint8_t[]` (decimal).
3. `uint32_t` LE/BE.
4. `float` LE/BE with field decomposition.
5. String (if valid).

For `inspect("Hello", 6)`:

```
Address: 0x55fa12340000  Size: 6 bytes
Bytes:   48 65 6c 6c 6f 00
uint8_t: [72, 101, 108, 108, 111, 0]
uint32_t (LE): 0x6c6c6548
uint32_t (BE): 0x48656c6c
float (LE):    1.14542e+27
    sign=0, biased exp=216 (actual 89), mantissa=0x6c6548
float (BE):    232096.0625
    sign=0, biased exp=144 (actual 17), mantissa=0x656c6c
String:        "Hello" (length 5)
```

The string interpretation is meaningful. The float interpretations are nonsense (these bytes aren't a float). The `uint32_t` interpretations show the first 4 bytes as integers — also not very meaningful for ASCII data.

The user sees all options; their judgment picks the right one.

---

## Exercises

**Exercise** — Implement `is_valid_string`. Test on `"abc"`, `"abc\0extra"`, `""`, a buffer with a control character.

**Exercise** — Inspect the bytes of an `int` whose value happens to look like an ASCII string (e.g., `int x = 0x6F646C66;` — bytes `66 6c 64 6f` = "fldo"). What does each interpretation show?

**Exercise** — Why does the inspector reject a string with a control character in the middle? Construct a scenario where this rule is too strict.

**Exercise** — Modify `is_valid_string` to accept `\t`, `\n`, `\r` in addition to printable ASCII. Test with a multiline string.

**Exercise** — Print the first 32 bytes of an `argv[0]` (the program's name as the OS passed it). What does each interpretation show?

---

Next: `05-struct-introspection.md` — applying the inspector to structs to see padding and field layout.

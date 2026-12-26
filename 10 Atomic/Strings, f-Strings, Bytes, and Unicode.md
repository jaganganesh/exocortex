---
Date: "2026-12-26"
Tags:
  - python
  - strings
  - f-strings
  - unicode
  - foundations
Linking Notes:
  - "[[PY 01 - Foundations, Object Model & Built-in Types]]"
Reference:
  - "Fluent Python — Chapter 4: Unicode Text Versus Bytes"
---

## Idea

Python `str` is an **immutable sequence of Unicode code points**, while `bytes` is an immutable sequence of raw 8-bit integers (`0..255`). Always convert at system boundaries: **decode** incoming `bytes -> str` early, and **encode** outgoing `str -> bytes` late (the **Unicode Sandwich**).

### Syntax & Clean Example

```python
user = "Aarav"
score = 94.567

# 1. f-strings (fastest, cleanest) with formatting & debug `=` specifier
print(f"{user}: {score:.1f}%")       # "Aarav: 94.6%"
print(f"{score=:.2f}")               # "score=94.57" (great for quick debugging!)

# 2. Efficient string building: O(n) join() instead of O(n^2) += in a loop
parts = [f"item_{i}" for i in range(5)]
csv_line = ",".join(parts)

# 3. Clean prefix/suffix stripping (Python 3.9+ — safer than .lstrip()/.rstrip()!)
filename = "report_final.pdf"
stem = filename.removesuffix(".pdf")  # "report_final"

# 4. Explicit UTF-8 encoding/decoding
raw_bytes = "Hello 🚀".encode("utf-8")
decoded_text = raw_bytes.decode("utf-8")
```

### Common Pitfalls & Interview Traps

- **`.strip("abc")` strips ANY character in the set `{'a','b','c'}`, NOT the substring `"abc"`!** Use `.removeprefix()` / `.removesuffix()` for exact substrings.
- **Concatenating strings with `s += part` in a large loop** can degrade to $O(n^2)$ memory copies — collect into a list and call `"".join(parts)`.

### Interview Quick-Check

> **Q:** What is the bug in `"test_file.py".rstrip(".py")`?
> **A:** `rstrip()` strips every trailing character in `{'.', 'p', 'y'}`, so `"test_py.py".rstrip(".py")` wrongly returns `"test_"`! Use `"test_py.py".removesuffix(".py")` instead.

## Related Ideas

- [[Regular Expressions (re) and String Performance]] — Pattern matching and fast string processing
- [[Modern File IO with pathlib, JSON, and CSV]] — Always passing `encoding='utf-8'` when reading/writing files

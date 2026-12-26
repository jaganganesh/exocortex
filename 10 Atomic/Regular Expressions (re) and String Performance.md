---
Date: "2026-12-26"
Tags:
  - python
  - regex
  - strings
  - performance
Linking Notes:
  - "[[PY 09 - Internals, Memory Management & Performance]]"
Reference:
  - "Python Official Docs — re module"
---

## Idea

Always use **raw strings (`r"..."`)** for regex patterns, pre-compile hot patterns with **`re.compile()`**, use **named groups (`(?P<name>...)`)** for readability, and prefer simple `str` methods (`in`, `startswith`, `split`) when regex isn't needed.

### Syntax & Clean Example

```python
import re

# Pre-compiled pattern with named groups & verbose comments (re.VERBOSE)
LOG_RE = re.compile(
    r"^\[(?P<level>INFO|WARN|ERROR)\]\s+"
    r"(?P<date>\d{4}-\d{2}-\d{2}):\s+"
    r"(?P<msg>.+)$"
)

match = LOG_RE.search("[ERROR] 2026-12-26: Timeout")
if match:
    print(match.groupdict())  # {'level': 'ERROR', 'date': '2026-12-26', 'msg': 'Timeout'}

# Use re.finditer() for lazy O(1) memory iteration over huge texts!
tags = [m.group(1) for m in re.finditer(r"#(\w+)", "Learn #python and #typing")]
```

### Common Pitfalls & Interview Traps

- **`re.match()` vs `re.search()` vs `re.fullmatch()`:** `re.match()` ONLY checks the **start** of the string! Use `re.search()` to find anywhere, and `re.fullmatch()` to validate the entire string.
- **ReDoS (catastrophic backtracking):** Avoid nested quantifiers like `r"(a+)+$"` on untrusted input.

### Interview Quick-Check

> **Q:** What is the difference between `re.match()`, `re.search()`, and `re.fullmatch()`?
> **A:** `match()` anchors only at the beginning of the string; `search()` scans anywhere in the string; `fullmatch()` requires the entire string to match.

## Related Ideas

- [[Strings, f-Strings, Bytes, and Unicode]] — When plain string methods beat regex

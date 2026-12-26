---
Date: "2026-12-26"
Tags:
  - python
  - generators
  - yield
  - memory
Linking Notes:
  - "[[PY 02 - Control Flow, Iteration & Comprehensions]]"
Reference:
  - "Fluent Python — Chapter 17"
  - "Python Official Docs — Generators"
---

## Idea

A function containing **`yield`** is a **generator function**: calling it returns a lazy generator iterator whose execution state (local variables + instruction pointer) suspends on each `yield` and resumes on `next()`. **`yield from`** cleanly delegates iteration to a sub-generator or nested iterable.

### Syntax & Clean Example

```python
from collections.abc import Iterator
from pathlib import Path

# 1. Stream a 10 GB log file in O(1) RAM!
def error_lines(path: Path) -> Iterator[str]:
    with path.open(encoding="utf-8") as f:
        for line in f:
            if "ERROR" in line:
                yield line.strip()

# 2. `yield from` for clean recursive tree/nested-list flattening
def flatten(nested: list[object]) -> Iterator[object]:
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)
        else:
            yield item

print(list(flatten([1, [2, [3, 4]], 5])))  # [1, 2, 3, 4, 5]
```

### Interview Quick-Check

> **Q:** Why use `yield from sub_gen()` instead of `for x in sub_gen(): yield x`?
> **A:** `yield from` is faster, cleaner, and automatically forwards `.send()`, `.throw()`, `.close()`, and the sub-generator's `return` value directly to the caller.

## Related Ideas

- [[Iterables, Iterators, and the Iterator Protocol]] — Underlying iterator mechanics
- [[Comprehensions - List, Dict, Set, and Generator Expressions]] — One-line generator expressions

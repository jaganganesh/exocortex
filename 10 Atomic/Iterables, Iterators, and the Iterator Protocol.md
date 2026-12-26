---
Date: "2026-12-26"
Tags:
  - python
  - iterators
  - protocols
  - internals
Linking Notes:
  - "[[PY 02 - Control Flow, Iteration & Comprehensions]]"
Reference:
  - "Fluent Python — Chapter 17: Iterators, Generators, and Classic Coroutines"
---

## Idea

Understand the clean two-part protocol powering every `for` loop in Python:

- **Iterable:** Any object with `__iter__()` returning a fresh **Iterator** (e.g., `list`, `str`, `dict`, `range`). Can be iterated multiple times.
- **Iterator:** Any object with `__next__()` (returning the next item or raising `StopIteration`) AND `__iter__()` returning `self`. **Single-use / exhausted once consumed!**

### Syntax & Clean Example

```python
class Countdown:
    # Iterable that creates a fresh iterator on every `for` loop
    def __init__(self, start: int) -> None:
        self.start = start

    def __iter__(self):
        # Simplest Pythonic way to implement __iter__ is a generator!
        current = self.start
        while current > 0:
            yield current
            current -= 1

cd = Countdown(3)
print(list(cd))  # [3, 2, 1]
print(list(cd))  # [3, 2, 1] — reusable because __iter__ returns a new generator!
```

### Common Pitfalls & Interview Traps

- **Exhausted iterator bug:** Calling `list(gen)` twice returns `[1, 2, 3]` the first time and `[]` the second time!
- **Never make an Iterable its own Iterator** unless it's meant to be single-pass (like a file object or generator).

### Interview Quick-Check

> **Q:** What is the difference between an Iterable and an Iterator in Python?
> **A:** Every Iterator is an Iterable (`__iter__` returns `self` + `__next__` produces items once until `StopIteration`), but an Iterable (like `list`) is NOT an Iterator — calling `iter(lst)` returns a fresh Iterator each time.

## Related Ideas

- [[Generators, yield, and yield from]] — Generators automatically implement the Iterator Protocol
- [[Python Data Model - Dunder Methods (repr, eq, hash, len)]] — Special methods powering Python protocols

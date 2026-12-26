---
Date: "2026-12-26"
Tags:
  - python
  - functions
  - functools
  - fp
Linking Notes:
  - "[[PY 04 - Functions, Scope, Closures & Decorators]]"
Reference:
  - "Fluent Python — Chapter 7"
  - "Python Official Docs — functools"
---

## Idea

Functions are first-class objects in Python. Use **`lambda`** only for tiny one-expression key functions (never assign `f = lambda x: ...` — use `def`), and reach for **`functools`** (`partial`, `reduce`, `singledispatch`) and **`operator`** (`itemgetter`, `attrgetter`) for clean, fast functional code.

### Syntax & Clean Example

```python
from functools import partial
from operator import itemgetter

# 1. operator.itemgetter is faster & cleaner than lambda for sorting records
users = [{"name": "Zoe", "age": 30}, {"name": "Ali", "age": 25}]
by_age = sorted(users, key=itemgetter("age"))

# 2. functools.partial pre-fills arguments cleanly (and avoids closure late-binding!)
base2_int = partial(int, base=2)
print(base2_int("10110"))  # 22
```

### Interview Quick-Check

> **Q:** Why does PEP 8 discourage `square = lambda x: x * x`?
> **A:** A `def square(x):` gives the function a real `__name__` for readable tracebacks and debugging, whereas a lambda always appears as `<lambda>` in stack traces.

## Related Ideas

- [[Decorators - Writing Clean, Parameterized, and Class Decorators]] — Using `functools.wraps`
- [[Recursion, Memoization (lru_cache), and Stack Limits]] — Using `functools.cache` and `lru_cache`

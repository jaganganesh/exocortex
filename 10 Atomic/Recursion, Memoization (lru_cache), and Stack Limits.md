---
Date: "2026-12-26"
Tags:
  - python
  - recursion
  - memoization
  - lru-cache
  - interview-essential
Linking Notes:
  - "[[PY 04 - Functions, Scope, Closures & Decorators]]"
Reference:
  - "Python Official Docs — functools.lru_cache"
---

## Idea

Python has **no tail-call optimization** and a default recursion limit of **1,000 frames** (`sys.getrecursionlimit()`). For overlapping subproblems (DP), **`@functools.lru_cache`** (bounded) and **`@functools.cache`** (unbounded, Python 3.9+) turn exponential $O(2^n)$ recursion into $O(n)$ in one line!

### Syntax & Clean Example

```python
from functools import lru_cache

# Instant DP memoization (all arguments MUST be hashable!)
@lru_cache(maxsize=1024)
def fib(n: int) -> int:
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(50))           # 12586269025 (instant!)
print(fib.cache_info())  # CacheInfo(hits=48, misses=51, maxsize=1024, currsize=51)
```

### Common Pitfalls & Interview Traps

- **Using `@lru_cache` on an instance method (`def calc(self, x)`):** The cache holds a strong reference to `self`, preventing the entire instance from being garbage collected!
- **Unhashable args:** Passing a `list` or `dict` to an `@lru_cache` function raises `TypeError` — pass a `tuple` instead.

### Interview Quick-Check

> **Q:** Why can decorating an instance method with `@functools.lru_cache` cause a memory leak?
> **A:** Because `self` is included in the cache key tuple, so the function-level cache retains strong references to every instance ever passed to it, preventing garbage collection.

## Related Ideas

- [[Dynamic Programming and Backtracking Templates in Python]] — Top-down DP with `@cache` vs bottom-up DP
- [[Designing an LRU Cache and Rate Limiter in Python]] — Implementing an LRU Cache from scratch

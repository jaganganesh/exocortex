---
Date: "2026-12-26"
Tags:
  - python
  - performance
  - profiling
  - optimization
Linking Notes:
  - "[[PY 09 - Internals, Memory Management & Performance]]"
Reference:
  - "Python Official Docs — timeit, cProfile, tracemalloc"
---

## Idea

**Never guess where Python is slow — measure first!**

- **Micro-benchmarks:** `timeit` (disables GC noise, runs thousands of iterations).
- **CPU hot-spots:** `cProfile` + `pstats` (or `py-spy` in production).
- **Memory leaks:** `tracemalloc` (built-in exact line-by-line allocation snapshots!).

### Syntax & Clean Example

```python
import timeit
import tracemalloc

# 1. Compare two approaches objectively with timeit
t_comp = timeit.timeit("[i * 2 for i in range(1000)]", number=2000)
t_loop = timeit.timeit(
    "res = []; [res.append(i * 2) for i in range(1000)]",
    number=2000,
)

# 2. Track peak memory allocations cleanly with tracemalloc
tracemalloc.start()
data = [i for i in range(50_000)]
current_bytes, peak_bytes = tracemalloc.get_traced_memory()
tracemalloc.stop()
```

### High-ROI Python Optimization Rules

1. **Fix the algorithm / data structure first** (`set` vs `list` lookup = 1,000x faster!).
2. **Push loops into C:** Built-ins (`sum`, `min`, `max`, `"".join`, `itertools`, comprehensions, NumPy) run at C speed.
3. **Avoid global lookups in tight loops:** Local variables (`LOAD_FAST`) are noticeably faster than module globals (`LOAD_GLOBAL`).

### Interview Quick-Check

> **Q:** Which built-in Python module tracks exact memory allocation hotspots and memory leaks by file and line number?
> **A:** `tracemalloc` (using `tracemalloc.start()` and comparing `take_snapshot().compare_to(...)`).

## Related Ideas

- [[Big-O Complexity of Python Built-in Operations]] — Choosing $O(1)$ data structures first
- [[Properties, Descriptors, and __slots__]] — Memory optimization with `__slots__`

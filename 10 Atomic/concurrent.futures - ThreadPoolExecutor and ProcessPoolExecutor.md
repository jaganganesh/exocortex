---
Date: "2026-12-26"
Tags:
  - python
  - concurrency
  - threading
  - multiprocessing
Linking Notes:
  - "[[PY 08 - Concurrency, Asyncio & the GIL]]"
Reference:
  - "Python Official Docs — concurrent.futures"
---

## Idea

`concurrent.futures` provides one clean, unified **`Executor`** API for both threads (I/O-bound) and processes (CPU-bound) — always use it as a **`with` context manager** so workers shut down cleanly.

### Syntax & Clean Example

```python
from concurrent.futures import ThreadPoolExecutor, as_completed

def square(n: int) -> int:
    return n * n

# 1. executor.map() preserves input order cleanly
with ThreadPoolExecutor(max_workers=4) as pool:
    ordered_results = list(pool.map(square, [1, 2, 3, 4]))

# 2. submit() + as_completed() yields results as soon as each finishes!
with ThreadPoolExecutor(max_workers=4) as pool:
    futures = {pool.submit(square, n): n for n in [1, 2, 3, 4]}
    for future in as_completed(futures):
        num = futures[future]
        print(f"{num}^2 = {future.result()}")
```

### Common Pitfalls & Interview Traps

- **`ProcessPoolExecutor` requires `if __name__ == "__main__":`** on Windows/macOS (`spawn` start method) and all arguments/return values must be **picklable** (no local lambdas or closures!).

### Interview Quick-Check

> **Q:** When should you use `executor.map()` vs `submit()` + `as_completed()`?
> **A:** Use `map()` when you want simple results in **input order**; use `submit()` + `as_completed()` when you want to process results **as soon as each finishes** or handle per-task exceptions individually.

## Related Ideas

- [[The GIL, Threading vs Multiprocessing, and Free-Threaded Python]] — Choosing threads vs processes
- [[Modules, Packages, Imports, and __name__ == __main__]] — Why `spawn` requires the `__main__` guard

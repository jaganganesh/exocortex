---
Date: "2026-12-26"
Tags:
  - python
  - interviews
  - gotchas
  - interview-essential
Linking Notes:
  - "[[PY 10 - Technical Interview Patterns & Pythonic Idioms]]"
Reference:
  - "Fluent Python"
  - "Effective Python"
  - "Python Official FAQ"
---

## Idea

Rapid-fire checklist of the **10 classic Python interview gotchas**:

1. **Mutable default arguments:** `def f(x, acc=[]):` shares one list across all calls — use `acc: list[int] | None = None`.
2. **Late-binding closures in loops:** `[lambda: i for i in range(3)]` returns `[2, 2, 2]` — bind via `lambda i=i: i`.
3. **2D list multiplication:** `[[0] * 3] * 3` aliases all 3 rows — use `[[0] * 3 for _ in range(3)]`.
4. **`is` vs `==`:** `is` checks memory identity (`id()`), NOT value. Only use `is None` / `is not None`.
5. **`.rstrip(".py")` strips a character _set_, not a substring** — use `.removesuffix(".py")`.
6. **Mutating a list/dict while iterating over it** skips items or raises `RuntimeError` — iterate over a copy (`list(d.keys())`) or build a new list with a comprehension.
7. **`bool` is a subclass of `int`:** `{True: "a", 1: "b"}` has length **1** (`{True: "b"}`) because `True == 1` and `hash(True) == hash(1)`!
8. **GIL & concurrency:** Use `asyncio` for high-concurrency I/O, `ThreadPoolExecutor` for blocking I/O, and `ProcessPoolExecutor` for CPU-bound Python.
9. **Empty `{}` is a `dict`, not a `set`:** Always write `set()`.
10. **Bare `except:` catches `KeyboardInterrupt` & `SystemExit`:** Always catch specific exceptions or `Exception`.

### Quick Verification Snippet

```python
# Gotcha #7 in action: True == 1 and hash(True) == hash(1)
d = {True: "yes", 1: "one", 1.0: "float_one"}
print(len(d), d)  # 1 {True: 'float_one'}
```

## Related Ideas

- [[The Mutable Default Argument Trap and Sentinel Pattern]] — Gotcha #1 deep dive
- [[LEGB Scope Rule, Closures, global, and nonlocal]] — Gotcha #2 deep dive
- [[Shallow Copy vs Deep Copy in Python]] — Gotcha #3 deep dive
- [[The GIL, Threading vs Multiprocessing, and Free-Threaded Python]] — Gotcha #8 deep dive

---
Date: "2026-12-26"
Tags:
  - python
  - context-managers
  - with
  - contextlib
  - interview-essential
Linking Notes:
  - "[[PY 06 - Error Handling, Context Managers & File IO]]"
Reference:
  - "Python Official Docs — contextlib"
  - "Fluent Python — Chapter 18"
---

## Idea

Context managers guarantee deterministic resource acquisition and cleanup (files, locks, DB transactions, timers) via `__enter__` / `__exit__`, even when exceptions occur. For most custom cases, **`@contextlib.contextmanager`** is far cleaner than writing a class!

### Syntax & Clean Example

```python
from collections.abc import Iterator
from contextlib import contextmanager, ExitStack
import time

# 1. Clean generator-based context manager (always wrap `yield` in try/finally!)
@contextmanager
def timer(label: str) -> Iterator[None]:
    start = time.perf_counter()
    try:
        yield
    finally:
        elapsed = (time.perf_counter() - start) * 1000
        print(f"{label}: {elapsed:.2f}ms")

with timer("sum"):
    total = sum(range(100_000))

# 2. ExitStack: cleanly manage a dynamic number of context managers!
def process_many(paths: list[str]) -> None:
    with ExitStack() as stack:
        _ = stack  # e.g., files = [stack.enter_context(open(p)) for p in paths]
```

### Under the Hood / How It Works

- **`__exit__(self, exc_type, exc_val, exc_tb)`:** Returning a truthy value (`True`) **suppresses** the exception; returning `False` or `None` lets it propagate normally.
- **Built-in gems in `contextlib`:** `suppress(FileNotFoundError)` (cleaner than `try/except: pass`), `redirect_stdout`, and `AsyncExitStack`.

### Interview Quick-Check

> **Q:** Why must `yield` inside `@contextlib.contextmanager` be wrapped in `try / finally`?
> **A:** If the `with` block raises an exception, Python throws it _at the `yield` line_. Without `try / finally`, your cleanup code after `yield` will be skipped!

## Related Ideas

- [[Modern File IO with pathlib, JSON, and CSV]] — Using `with` for file handling
- [[Async Generators, Async Context Managers, and Blocking Traps]] — `async with` and `@asynccontextmanager`

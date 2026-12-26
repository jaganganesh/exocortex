---
Date: "2026-12-26"
Tags:
  - python
  - decorators
  - functools
  - interview-essential
Linking Notes:
  - "[[PY 04 - Functions, Scope, Closures & Decorators]]"
Reference:
  - "Fluent Python — Chapter 9"
  - "Effective Python — Item 26"
---

## Idea

A **decorator** is a callable that wraps another function or class to add cross-cutting behavior (logging, timing, retries, auth, caching) without modifying the wrapped code. **ALWAYS use `@functools.wraps(fn)`** so the wrapper preserves `__name__`, `__doc__`, type annotations, and `inspect.signature()`!

### Syntax & Clean Example

```python
from collections.abc import Callable
from functools import wraps
import time
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

# 1. Clean, typed decorator preserving metadata with @wraps
def timed(fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            elapsed_ms = (time.perf_counter() - start) * 1000
            print(f"{fn.__name__} took {elapsed_ms:.2f}ms")
    return wrapper

# 2. Parameterized decorator (decorator factory -> 3 levels)
def retry(max_attempts: int = 3) -> Callable[[Callable[P, R]], Callable[P, R]]:
    def decorator(fn: Callable[P, R]) -> Callable[P, R]:
        @wraps(fn)
        def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            for attempt in range(1, max_attempts + 1):
                try:
                    return fn(*args, **kwargs)
                except RuntimeError:
                    if attempt == max_attempts:
                        raise
            raise AssertionError("Unreachable")
        return wrapper
    return decorator

@timed
@retry(max_attempts=2)
def compute(n: int) -> int:
    return sum(range(n))
```

### Under the Hood / How It Works

- **Stacking order:** `@A` above `@B` above `def f()` equals `f = A(B(f))` — `B` wraps `f` first, then `A` wraps the result; at call time `A`'s wrapper executes first!

### Interview Quick-Check

> **Q:** What breaks if you forget `@functools.wraps(fn)` inside a decorator?
> **A:** The decorated function loses its `__name__`, `__doc__`, `__wrapped__`, and signature metadata (becoming `"wrapper"`), breaking debuggers, `help()`, `pytest`, and pickling.

## Related Ideas

- [[LEGB Scope Rule, Closures, global, and nonlocal]] — How wrappers capture `fn` via closures
- [[Advanced Typing - Protocol, TypeGuard, ParamSpec, and Literal]] — Typing decorators cleanly with `ParamSpec`

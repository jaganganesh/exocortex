---
Date: "2026-12-26"
Tags:
  - python
  - scope
  - closures
  - legb
  - interview-essential
Linking Notes:
  - "[[PY 04 - Functions, Scope, Closures & Decorators]]"
Reference:
  - "Fluent Python — Chapter 9: Decorators and Closures"
---

## Idea

Python resolves variable names in **LEGB** order: **L**ocal -> **E**nclosing (closures) -> **G**lobal (module) -> **B**uilt-in (`len`, `print`).

- Assigning to a variable inside a function makes it **Local** for the entire function body (causing `UnboundLocalError` if read before assignment!).
- Use **`nonlocal`** to rebind an enclosing closure variable; avoid **`global`** whenever possible.

### Syntax & Clean Example

```python
from collections.abc import Callable

def make_counter(start: int = 0) -> Callable[[], int]:
    count = start

    def increment() -> int:
        nonlocal count  # Required to rebind immutable `count` in enclosing scope!
        count += 1
        return count

    return increment

c = make_counter(10)
print(c(), c())  # 11 12

# CLASSIC LATE-BINDING CLOSURE TRAP IN LOOPS:
# BAD:  funcs = [lambda: i for i in range(3)]  -> ALL return 2!
# GOOD: bind `i` as a default argument to capture its current value immediately!
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])  # [0, 1, 2]
```

### Interview Quick-Check

> **Q:** Why does `[lambda: i for i in range(3)]` return `[2, 2, 2]` when called?
> **A:** Python closures are **late-binding** — the variable `i` is looked up when each lambda is _called_ (after the loop ends at `i = 2`), not when created. Capture with `lambda i=i: i` or `functools.partial`.

## Related Ideas

- [[Decorators - Writing Clean, Parameterized, and Class Decorators]] — Decorators rely on closures
- [[First-Class Functions, Lambdas, and functools]] — Using `functools.partial` to avoid late-binding traps

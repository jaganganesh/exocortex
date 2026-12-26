---
Date: "2026-12-26"
Tags:
  - python
  - truthiness
  - operators
  - walrus
Linking Notes:
  - "[[PY 01 - Foundations, Object Model & Built-in Types]]"
Reference:
  - "Python Official Docs — Truth Value Testing"
  - "PEP 572 — Assignment Expressions"
---

## Idea

Python evaluates any object in a boolean context via `__bool__()` (or `__len__() != 0`).
**Falsy values:** `False`, `None`, numeric zeros (`0`, `0.0`, `0j`, `Decimal(0)`), and empty containers (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`). Everything else is truthy!

The **Walrus Operator (`:=`, Python 3.8+)** assigns and returns a value inside an expression, eliminating duplicate function calls in `if` and `while` conditions.

### Syntax & Clean Example

```python
# 1. Pythonic emptiness check (prefer `if not items:` over `if len(items) == 0:`)
items: list[str] = []
if not items:
    print("Queue is empty")

# 2. Guard against 0 when checking optional numeric values!
def format_timeout(timeout: int | None) -> str:
    # BAD: `timeout or 30` turns 0 into 30!
    return "no limit" if timeout is None else f"{timeout}s"

# 3. Walrus operator (`:=`) avoids computing or calling twice
lines = ["  hello  ", "   ", "  world  "]
cleaned = [stripped for line in lines if (stripped := line.strip())]
print(cleaned)  # ['hello', 'world']
```

### Common Pitfalls & Interview Traps

- **`and` / `or` return one of their actual operands, NOT always a `bool`:** `"" or "default"` returns `"default"`, and `0 or 10` returns `10` (careful if `0` is valid!).
- **Chained comparisons:** Python natively supports `0 <= score <= 100` (evaluates `score` only once and reads like math!).

### Interview Quick-Check

> **Q:** What does `[] or "fallback"` evaluate to, and why shouldn't you use `count or 10` for default values?
> **A:** `[] or "fallback"` returns `"fallback"` because `[]` is falsy. Using `count or 10` breaks when `count` is legitimately `0` — use `10 if count is None else count`.

## Related Ideas

- [[Comprehensions - List, Dict, Set, and Generator Expressions]] — Using `:=` cleanly inside comprehensions
- [[Numbers, Booleans, None, and Identity (is vs ==)]] — Checking `is None` explicitly

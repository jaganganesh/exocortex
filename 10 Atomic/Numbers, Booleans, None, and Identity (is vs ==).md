---
Date: "2026-12-26"
Tags:
  - python
  - numbers
  - identity
  - foundations
Linking Notes:
  - "[[PY 01 - Foundations, Object Model & Built-in Types]]"
Reference:
  - "Python Official Docs — Built-in Types"
  - "Effective Python"
---

## Idea

Python integers have **arbitrary precision** (never overflow!), `float` is 64-bit IEEE 754, `bool` is a subclass of `int` (`True == 1`, `False == 0`), and `None` is a singleton.

**Critical Rule:** Use **`==`** for **value equality**, and **`is` / `is not`** ONLY for **identity checks** (almost exclusively `is None` / `is not None` or sentinel objects!).

### Syntax & Clean Example

```python
from decimal import Decimal
import math

# 1. Exact money math: use Decimal (from strings!) instead of float
price = Decimal("19.99")
tax = Decimal("1.60")
total = price + tax  # Decimal('21.59') — exact!

# 2. Safe float comparison
print(math.isclose(0.1 + 0.2, 0.3))  # True

# 3. Always use `is None` / `is not None`, NEVER `== None`
result = None
if result is None:
    print("No result yet")

# 4. `is` vs `==` on objects
a = [1, 2]
b = [1, 2]
print(a == b)  # True (same value)
print(a is b)  # False (different objects in memory)
```

### Common Pitfalls & Interview Traps

- **Never use `is` for numbers or strings!** `a = 256; b = 256; a is b` is `True` only due to CPython's small-int cache (`-5..256`), while `a = 1000; b = 1000; a is b` can be `False`! Always use `==`.
- **Floor division (`//`) rounds toward $-\infty$:** `-7 // 2 == -4` (not `-3`).

### Interview Quick-Check

> **Q:** Why does `isinstance(True, int)` return `True`, and why should you write `if x is None` instead of `if x == None`?
> **A:** `bool` inherits from `int` (`True == 1`). `is None` checks singleton identity in $O(1)$ and cannot be overridden by a buggy custom `__eq__` method.

## Related Ideas

- [[Weak References, Interning, and Small Integer Caching]] — Why `-5..256` behave specially with `is`
- [[Python Data Model - Dunder Methods (repr, eq, hash, len)]] — How custom `__eq__` interacts with `==`

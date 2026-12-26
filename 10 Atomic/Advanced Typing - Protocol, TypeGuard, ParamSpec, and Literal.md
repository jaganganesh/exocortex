---
Date: "2026-12-26"
Tags:
  - python
  - typing
  - protocol
  - paramspec
  - advanced
Linking Notes:
  - "[[PY 07 - Modules, Packaging & Type Hinting]]"
Reference:
  - "PEP 544"
  - "PEP 612"
  - "PEP 647"
  - "PEP 742"
---

## Idea

Four advanced typing tools that make complex Python libraries 100% type-safe without falling back to `Any`:

- **`Literal["r", "w"]`:** Constrains a value to exact literal constants.
- **`Final`:** Prevents constant reassignment or method overriding.
- **`ParamSpec`:** Preserves full parameter signatures through decorators.
- **`TypeIs` (Python 3.13+) / `TypeGuard`:** Custom type narrowing functions.

### Syntax & Clean Example

```python
from typing import Final, Literal, TypeGuard

MAX_RETRIES: Final = 3
Mode = Literal["read", "write", "append"]

def open_mode(mode: Mode) -> str:
    return f"Opening in {mode} mode"

def is_str_list(val: list[object]) -> TypeGuard[list[str]]:
    return all(isinstance(x, str) for x in val)

def process(items: list[object]) -> None:
    if is_str_list(items):
        # Static type checker now knows `items` is `list[str]`!
        print(", ".join(items))
```

### Interview Quick-Check

> **Q:** What is the difference between `Any` and `object` in Python type hints?
> **A:** `Any` disables static type checking (both top and bottom type). `object` is the safe top type (like TypeScript's `unknown`) — you can pass any value, but must narrow with `isinstance()` before calling specific methods.

## Related Ideas

- [[Type Hints - Basics, Unions, Generics, and Optional]] — Foundational type hints
- [[Abstract Base Classes (ABC), Protocols, and Duck Typing]] — Using `Protocol` for structural typing

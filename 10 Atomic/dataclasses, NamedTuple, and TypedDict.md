---
Date: "2026-12-26"
Tags:
  - python
  - dataclasses
  - typing
  - clean-code
Linking Notes:
  - "[[PY 05 - OOP, Data Model & Modern Classes]]"
Reference:
  - "Python Official Docs — dataclasses & typing"
---

## Idea

Pick the exact right data container in modern Python:

- **`@dataclass(frozen=True, slots=True)`:** Best default for domain models — auto-generates `__init__`, `__repr__`, `__eq__`, `__hash__` (when frozen), and low memory with `slots=True`.
- **`NamedTuple`:** Immutable, lightweight, supports tuple unpacking & indexing (great for coordinates/pairs).
- **`TypedDict`:** Static type-checking for plain JSON dictionaries (zero runtime wrapper!).

### Syntax & Clean Example

```python
from dataclasses import dataclass, field
from typing import NamedTuple, TypedDict

@dataclass(frozen=True, slots=True)
class Order:
    order_id: str
    amount_cents: int
    tags: tuple[str, ...] = ()

@dataclass(slots=True)
class Cart:
    items: list[str] = field(default_factory=list)

class Point(NamedTuple):
    x: float
    y: float

class ApiUserPayload(TypedDict):
    id: str
    email: str
```

### Interview Quick-Check

> **Q:** Why does `@dataclass` raise a `ValueError` if you write `items: list[str] = []`?
> **A:** To protect you from the mutable default bug where all instances would share the same list. Use `items: list[str] = field(default_factory=list)`.

## Related Ideas

- [[The Mutable Default Argument Trap and Sentinel Pattern]] — Why `default_factory` is required
- [[Properties, Descriptors, and __slots__]] — How `slots=True` saves memory

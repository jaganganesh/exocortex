---
Date: "2026-12-26"
Tags:
  - python
  - properties
  - descriptors
  - slots
  - memory
Linking Notes:
  - "[[PY 05 - OOP, Data Model & Modern Classes]]"
Reference:
  - "Fluent Python — Chapter 11 & 23"
  - "Python Descriptor HowTo"
---

## Idea

- **`@property`:** Exposes computed or validated attributes with plain dot syntax (Pythonic alternative to Java-style `get_x()`/`set_x()`).
- **Descriptors (`__get__`, `__set__`, `__set_name__`):** The underlying protocol powering `@property`, `@classmethod`, `@staticmethod`, and ORM fields.
- **`__slots__`:** Replaces per-instance `__dict__` with a compact C struct — cutting RAM usage by **40–60%** when creating millions of small objects!

### Syntax & Clean Example

```python
class Point:
    __slots__ = ("_x", "_y")  # Fixed attributes -> huge memory savings & faster access

    def __init__(self, x: float, y: float) -> None:
        self._x = x
        self._y = y

    @property
    def x(self) -> float:
        return self._x

    @x.setter
    def x(self, value: float) -> None:
        if value < 0:
            raise ValueError("x must be non-negative")
        self._x = value
```

### Interview Quick-Check

> **Q:** What does `__slots__` do, and what trade-off does it introduce?
> **A:** `__slots__` eliminates the per-instance `__dict__`, drastically reducing memory footprint for large numbers of instances. Trade-off: you cannot dynamically attach arbitrary new attributes at runtime (and subclasses must also define `__slots__`).

## Related Ideas

- [[dataclasses, NamedTuple, and TypedDict]] — `@dataclass(slots=True)` in Python 3.10+
- [[CPython Memory Management - Reference Counting and Cyclic GC]] — Memory optimization in CPython

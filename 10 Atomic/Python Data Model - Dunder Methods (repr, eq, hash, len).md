---
Date: "2026-12-26"
Tags:
  - python
  - data-model
  - dunder-methods
  - oop
  - interview-essential
Linking Notes:
  - "[[PY 05 - OOP, Data Model & Modern Classes]]"
Reference:
  - "Fluent Python — Chapter 1: The Python Data Model"
---

## Idea

Special ("dunder") methods let your custom classes integrate seamlessly with Python's built-ins (`len()`, `in`, `==`, `for`, `with`, `+`, `print()`).

### Syntax & Clean Example

```python
class Vector:
    __slots__ = ("_x", "_y")

    def __init__(self, x: float, y: float) -> None:
        object.__setattr__(self, "_x", x)
        object.__setattr__(self, "_y", y)

    def __setattr__(self, name: str, value: object) -> None:
        raise AttributeError("Vector is immutable")

    @property
    def x(self) -> float:
        return self._x

    @property
    def y(self) -> float:
        return self._y

    # __repr__: unambiguous developer representation (fallback for __str__!)
    def __repr__(self) -> str:
        return f"Vector({self.x!r}, {self.y!r})"

    # Return NotImplemented (NEVER False!) for unknown types so Python can try right-hand __eq__
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Vector):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)

    # Defining __eq__ sets __hash__ = None automatically; define __hash__ ONLY if immutable!
    def __hash__(self) -> int:
        return hash((self.x, self.y))

    def __add__(self, other: "Vector") -> "Vector":
        if not isinstance(other, Vector):
            return NotImplemented
        return Vector(self.x + other.x, self.y + other.y)
```

### Interview Quick-Check

> **Q:** Why should `__eq__` and `__add__` return `NotImplemented` instead of raising `TypeError` or returning `False` for unsupported types?
> **A:** Returning `NotImplemented` signals Python to give the right-hand operand a chance via its reflected method (`__radd__` / `__eq__`) before falling back to `False` or `TypeError`.

## Related Ideas

- [[dataclasses, NamedTuple, and TypedDict]] — Auto-generating `__repr__`, `__eq__`, and `__hash__`
- [[Context Managers - with Statement and contextlib]] — `__enter__` and `__exit__` dunder methods

---
Date: "2026-12-26"
Tags:
  - python
  - oop
  - classes
  - mro
Linking Notes:
  - "[[PY 05 - OOP, Data Model & Modern Classes]]"
Reference:
  - "Fluent Python — Chapter 14: Inheritance"
  - "Python Official Docs — Classes"
---

## Idea

Know the difference between **class attributes** (shared by all instances) and **instance attributes** (stored per instance in `self.__dict__`), and how Python resolves multiple inheritance cleanly via **C3 Linearization (`Class.__mro__`)** and cooperative **`super()`**.

### Syntax & Clean Example

```python
class User:
    # Class attribute (immutable — safe to share!)
    default_role = "member"

    def __init__(self, name: str) -> None:
        # Instance attributes (unique per object — NEVER put mutable [] at class level!)
        self.name = name
        self.tags: list[str] = []

    @classmethod
    def from_email(cls, email: str) -> "User":
        # Uses `cls`, so subclasses get an instance of the subclass!
        return cls(email.split("@")[0])

    @staticmethod
    def is_valid_email(email: str) -> bool:
        return "@" in email and "." in email.split("@")[-1]
```

### Common Pitfalls & Interview Traps

- **Mutable class attribute bug:** Putting `tags = []` on the class body instead of inside `__init__` causes **every instance** to append to the exact same shared list!
- **`super()` means "next in MRO", NOT strictly "parent class"** — which is why diamond inheritance works cleanly without calling a base class twice.

### Interview Quick-Check

> **Q:** What is the difference between `@classmethod` and `@staticmethod`?
> **A:** `@classmethod` receives the class `cls` as its first argument (ideal for alternative constructors that respect inheritance); `@staticmethod` receives neither `self` nor `cls` and is just a utility namespaced inside the class.

## Related Ideas

- [[dataclasses, NamedTuple, and TypedDict]] — Eliminating `__init__` boilerplate cleanly
- [[Composition, Mixins, and SOLID in Python]] — Using MRO cleanly with mixins

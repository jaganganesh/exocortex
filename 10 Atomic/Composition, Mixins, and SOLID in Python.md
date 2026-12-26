---
Date: "2026-12-26"
Tags:
  - python
  - architecture
  - oop
  - clean-code
Linking Notes:
  - "[[PY 05 - OOP, Data Model & Modern Classes]]"
Reference:
  - "Fluent Python — Chapter 14"
  - "Effective Python"
---

## Idea

**Favor composition over deep inheritance.** Inject small collaborating dependencies (typed via `Protocol`) into `__init__` instead of building fragile 5-level class hierarchies.

### Syntax & Clean Example

```python
from typing import Protocol

class Storage(Protocol):
    def save(self, key: str, value: str) -> None: ...

class MemoryStorage:
    def __init__(self) -> None:
        self._data: dict[str, str] = {}

    def save(self, key: str, value: str) -> None:
        self._data[key] = value

# Dependency Injection via composition — trivial to swap DB/S3/mock in tests!
class UserService:
    def __init__(self, storage: Storage) -> None:
        self._storage = storage

    def register(self, user_id: str, name: str) -> None:
        self._storage.save(user_id, name)
```

### Interview Quick-Check

> **Q:** Why is composition with dependency injection easier to test than inheritance?
> **A:** You can pass a lightweight in-memory fake/stub matching the `Protocol` directly into `__init__` without patching methods or triggering parent constructors.

## Related Ideas

- [[Abstract Base Classes (ABC), Protocols, and Duck Typing]] — Defining injected interfaces with `Protocol`
- [[Testing with pytest - Fixtures, Parametrize, and Mocking]] — Testing composed services cleanly

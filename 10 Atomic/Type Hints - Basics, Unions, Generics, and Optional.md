---
Date: "2026-12-26"
Tags:
  - python
  - typing
  - type-hints
  - modern-python
Linking Notes:
  - "[[PY 07 - Modules, Packaging & Type Hinting]]"
Reference:
  - "PEP 604"
  - "PEP 695"
  - "Python Official Docs — typing"
---

## Idea

Python type hints are **checked statically** by `mypy` or `pyright` and **not enforced at runtime** (unless you use a runtime validator like Pydantic). Use modern **Python 3.10–3.12+** syntax — never import legacy `List`, `Dict`, `Optional`, or `Union`!

### Syntax & Clean Example

```python
from collections.abc import Iterable, Mapping, Sequence

# Modern PEP 604 unions (`|`) + built-in generics (`list[str]`, `dict[str, int]`)
def find_user(users: Mapping[str, str], user_id: str) -> str | None:
    return users.get(user_id)

# Accept abstract collections (Sequence/Iterable) in params, return concrete (list/dict)!
def normalize_names(names: Iterable[str]) -> list[str]:
    return [name.strip().title() for name in names]

# Modern PEP 695 generic syntax (Python 3.12+ — no manual TypeVar boilerplate!)
def first_item[T](items: Sequence[T]) -> T | None:
    return items[0] if items else None
```

### Under the Hood / How It Works

- **Accept abstract, return concrete:** Typing a parameter as `Sequence[int]` (instead of `list[int]`) lets callers pass `list`, `tuple`, or `range` cleanly while preventing accidental mutation (`list` is invariant!).

### Interview Quick-Check

> **Q:** Does Python raise a `TypeError` at runtime if you pass a `str` to `def add(a: int, b: int) -> int`?
> **A:** No — type hints are metadata only. Static checkers (`mypy`/`pyright`) catch mismatches before runtime, while libraries like Pydantic validate at runtime.

## Related Ideas

- [[Advanced Typing - Protocol, TypeGuard, ParamSpec, and Literal]] — Advanced static typing tools
- [[dataclasses, NamedTuple, and TypedDict]] — Structured typed data models

---
Date: "2026-12-26"
Tags:
  - python
  - functions
  - gotchas
  - interview-essential
Linking Notes:
  - "[[PY 04 - Functions, Scope, Closures & Decorators]]"
Reference:
  - "Effective Python — Item 24"
  - "Python Official FAQ"
---

## Idea

**#1 Python Beginner & Interview Trap:** Default argument expressions are evaluated **ONCE when `def` executes** (at function definition time), NOT on every function call! Using a mutable default (`items=[]`, `cache={}`) shares the **same mutated object** across all future calls!

### Syntax & Clean Example

```python
# BAD (NEVER DO THIS!):
# def add_tag(tag: str, tags: list[str] = []) -> list[str]:
#     tags.append(tag)
#     return tags

# GOOD: Use `None` default and allocate inside the function body
def add_tag(tag: str, tags: list[str] | None = None) -> list[str]:
    result = [] if tags is None else list(tags)
    result.append(tag)
    return result

print(add_tag("python"))  # ['python']
print(add_tag("typing"))  # ['typing'] (fresh list every call!)

# When `None` itself is a valid argument, use a unique Sentinel object!
_MISSING = object()

def get_setting(key: str, default: object = _MISSING) -> object:
    store = {"debug": None}
    if key in store:
        return store[key]
    if default is _MISSING:
        raise KeyError(key)
    return default
```

### Interview Quick-Check

> **Q:** Why does `def f(x, acc=[]): acc.append(x); return acc` return `[1, 2]` on the second call `f(2)`?
> **A:** Because default argument values are evaluated once at function definition time and stored on `f.__defaults__`, so every call without `acc` mutates the same list.

## Related Ideas

- [[Python Object Model - Names, References, and Mutability]] — Why shared mutable objects persist
- [[dataclasses, NamedTuple, and TypedDict]] — Using `field(default_factory=list)` in dataclasses

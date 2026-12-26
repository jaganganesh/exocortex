---
Date: "2026-12-26"
Tags:
  - python
  - object-model
  - mutability
  - foundations
Linking Notes:
  - "[[PY 01 - Foundations, Object Model & Built-in Types]]"
Reference:
  - "Fluent Python — Chapter 6: Object References, Mutability, and Recycling"
---

## Idea

In Python, **everything is an object** with an identity (`id()`), a type (`type()`), and a value. Variables are **not boxes** — they are **labels (references)** bound to objects in memory.

- **Immutable types:** `int`, `float`, `bool`, `str`, `bytes`, `tuple`, `frozenset`, `None`.
- **Mutable types:** `list`, `dict`, `set`, `bytearray`, most custom class instances.

### Syntax & Clean Example

```python
# Two names pointing to the SAME list object (aliasing)
original = [1, 2, 3]
alias = original
alias.append(4)
print(original)  # [1, 2, 3, 4] — both labels see the mutation!

# Rebinding creates a new reference without mutating the old object
x = 10
y = x
y += 5  # Rebinds y to a new int object 15; x is still 10
print(x, y)  # 10 15

# Safe non-mutating copy for flat lists
safe_copy = original.copy()
safe_copy.append(99)
print(original, safe_copy)  # [1, 2, 3, 4] [1, 2, 3, 4, 99]
```

### Under the Hood / How It Works

- **Pass-by-object-reference (call by sharing):** Passing an argument binds the parameter name to the _exact same object_. Mutating a mutable parameter (`lst.append(1)`) affects the caller; rebinding (`lst = []`) does not.
- **Tuple immutability nuance:** A tuple's _references_ cannot change, but if it holds a mutable `list` (`t = ([1, 2], "a")`), `t[0].append(3)` still mutates that inner list!

### Interview Quick-Check

> **Q:** Is Python pass-by-value or pass-by-reference?
> **A:** Neither in the C++ sense — Python uses **pass-by-object-reference (call by sharing)**. Function parameters become new names bound to the caller's existing objects.

## Related Ideas

- [[Shallow Copy vs Deep Copy in Python]] — Avoiding shared mutation across nested structures
- [[The Mutable Default Argument Trap and Sentinel Pattern]] — Classic bug caused by mutable objects
- [[Numbers, Booleans, None, and Identity (is vs ==)]] — Checking object identity vs value equality

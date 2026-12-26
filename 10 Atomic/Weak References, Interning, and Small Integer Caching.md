---
Date: "2026-12-26"
Tags:
  - python
  - weakref
  - interning
  - cpython
  - internals
Linking Notes:
  - "[[PY 09 - Internals, Memory Management & Performance]]"
Reference:
  - "Python Official Docs — weakref"
  - "Fluent Python — Chapter 6"
---

## Idea

- **Weak References (`weakref`):** Reference an object **without incrementing its reference count** — ideal for caches (`WeakValueDictionary`, `WeakKeyDictionary`) and parent pointers in trees (avoiding cycles!).
- **Small Integer Caching:** CPython pre-allocates integers **`-5` through `256`** as singletons at startup.
- **String Interning:** CPython automatically interns identifier-like strings (e.g., `"hello_world"`) so dict key lookups can compare pointers in $O(1)$ (`sys.intern()` does it explicitly).

### Syntax & Clean Example

```python
import weakref

class ExpensiveModel:
    def __init__(self, name: str) -> None:
        self.name = name

# Cache auto-evicts entries once no strong reference exists elsewhere!
cache: weakref.WeakValueDictionary[str, ExpensiveModel] = weakref.WeakValueDictionary()

model = ExpensiveModel("v1")
cache["v1"] = model
print("v1" in cache)  # True

del model             # Refcount drops to 0 -> automatically removed from cache!
print("v1" in cache)  # False
```

### Interview Quick-Check

> **Q:** What happens to an entry in `weakref.WeakValueDictionary` when the last strong reference to its value is deleted?
> **A:** The object is garbage-collected immediately and its entry automatically disappears from the dictionary, preventing cache memory leaks.

## Related Ideas

- [[CPython Memory Management - Reference Counting and Cyclic GC]] — How refcounts interact with weakrefs
- [[Numbers, Booleans, None, and Identity (is vs ==)]] — Why `-5..256` caching makes `is` on ints a trap

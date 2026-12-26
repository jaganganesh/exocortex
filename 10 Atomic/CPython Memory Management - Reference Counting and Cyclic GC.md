---
Date: "2026-12-26"
Tags:
  - python
  - memory
  - gc
  - cpython
  - internals
  - interview-essential
Linking Notes:
  - "[[PY 09 - Internals, Memory Management & Performance]]"
Reference:
  - "Python Official Docs — gc module"
  - "CPython Internals"
---

## Idea

CPython manages memory with a **two-layer system**:

1. **Reference Counting (Primary, Immediate):** Every `PyObject` has an `ob_refcnt`. When it drops to `0`, the object is freed **immediately** (deterministic cleanup!).
2. **Generational Cyclic Garbage Collector (`gc` module):** Periodically detects and frees **reference cycles** (`a.ref = b; b.ref = a`) that reference counting alone can never drop to `0`.

### Syntax & Clean Example

```python
import gc
import sys

a = [1, 2, 3]
# getrefcount adds +1 temporarily for its own argument!
print("Refcount:", sys.getrefcount(a))  # 2

# Reference cycle: refcounts stay >= 1 even after deleting local names,
# so CPython's cyclic GC reclaims them!
node1: dict[str, object] = {}
node2: dict[str, object] = {"peer": node1}
node1["peer"] = node2
del node1, node2
collected = gc.collect()  # Manually runs cyclic GC (normally automatic)
```

### Under the Hood / How It Works

- **3 Generations (0, 1, 2):** New container objects start in Gen 0; survivors promote to Gen 1, then Gen 2. Most objects die young, so frequent Gen-0 sweeps stay fast.
- **Pymalloc:** CPython manages small objects ($\le 512$ bytes) in custom memory pools/arenas to minimize OS `malloc`/`free` calls.

### Interview Quick-Check

> **Q:** Why does CPython need a cyclic garbage collector if it already has reference counting?
> **A:** Reference counting immediately frees normal objects, but objects referencing each other in a cycle (`a -> b -> a`) keep `ob_refcnt >= 1` forever even when unreachable. The generational cyclic GC breaks and reclaims those cycles.

## Related Ideas

- [[Weak References, Interning, and Small Integer Caching]] — Breaking cycles with `weakref`
- [[Properties, Descriptors, and __slots__]] — Cutting per-object memory overhead

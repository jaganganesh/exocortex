---
Date: "2026-12-26"
Tags:
  - python
  - lists
  - tuples
  - unpacking
  - data-structures
Linking Notes:
  - "[[PY 03 - Data Structures & collections Mastery]]"
Reference:
  - "Fluent Python — Chapter 2: An Array of Sequences"
---

## Idea

Think of a **`list`** as a **mutable homogeneous collection** (items of the same kind, dynamic length) and a **`tuple`** as an **immutable heterogeneous record** (fixed fields where position has meaning — also hashable if its elements are hashable!).

### Syntax & Clean Example

```python
# 1. Extended iterable unpacking (`*rest`) — super clean & readable!
first, *middle, last = [10, 20, 30, 40, 50]
print(first, middle, last)  # 10 [20, 30, 40] 50

# 2. Clean swap without a temp variable
a, b = 1, 2
a, b = b, a

# 3. Single-element tuple MUST have a trailing comma!
single = (42,)      # tuple[int]
not_a_tuple = (42)  # int!

# 4. Slicing creates a shallow copy; negative step reverses cleanly
nums = [1, 2, 3, 4, 5]
rev = nums[::-1]
```

### Under the Hood / How It Works

- **Tuples use less memory and build faster than lists:** CPython allocates exact-sized tuple arrays (no over-allocation growth buffer like `list`) and caches small tuples.

### Interview Quick-Check

> **Q:** Can a `tuple` always be used as a `dict` key?
> **A:** Only if **every element inside the tuple is hashable**. `(1, "a")` is hashable, but `(1, [2, 3])` raises `TypeError: unhashable type: 'list'`.

## Related Ideas

- [[Big-O Complexity of Python Built-in Operations]] — Why `list.pop(0)` is $O(n)$ while `list.pop()` is $O(1)$
- [[collections - deque, Counter, defaultdict, and namedtuple]] — Named tuples & $O(1)$ double-ended queues

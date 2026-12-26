---
Date: "2026-12-26"
Tags:
  - python
  - set
  - frozenset
  - data-structures
Linking Notes:
  - "[[PY 03 - Data Structures & collections Mastery]]"
Reference:
  - "Python Official Docs — Set Types"
---

## Idea

`set` is an unordered hash table of unique hashable elements with **$O(1)$ membership testing (`x in s`)** and expressive math operators (`|`, `&`, `-`, `^`). **`frozenset`** is its immutable, hashable cousin (can be used as a `dict` key or inside another `set`).

### Syntax & Clean Example

```python
# Empty set MUST use set(), NEVER {} (which is an empty dict!)
seen: set[str] = set()

backend = {"python", "sql", "redis"}
frontend = {"typescript", "css", "python"}

both = backend & frontend         # {'python'}  (intersection)
all_skills = backend | frontend   # union
only_backend = backend - frontend # {'sql', 'redis'} (difference)
exclusive = backend ^ frontend    # symmetric difference

# Order-preserving deduplication in O(n) using dict.fromkeys()!
raw = ["b", "a", "b", "c", "a"]
unique_ordered = list(dict.fromkeys(raw))  # ['b', 'a', 'c']
```

### Interview Quick-Check

> **Q:** How do you deduplicate a Python list in $O(n)$ time while **preserving original order**?
> **A:** `list(dict.fromkeys(items))` — leverages Python 3.7+ dict insertion-order guarantee in $O(n)$ time.

## Related Ideas

- [[Big-O Complexity of Python Built-in Operations]] — Why `x in set` is $O(1)$ vs `x in list` $O(n)$
- [[Dictionaries - Internals, Insertion Order, and Merging]] — How dict keys act like sets

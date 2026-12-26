---
Date: "2026-12-26"
Tags:
  - python
  - dict
  - hash-table
  - data-structures
Linking Notes:
  - "[[PY 03 - Data Structures & collections Mastery]]"
Reference:
  - "Fluent Python — Chapter 3: Dictionaries and Sets"
---

## Idea

Python `dict` is a highly optimized **compact hash table** ($O(1)$ average lookup/insert/delete) that **guarantees insertion order** (official language spec since Python 3.7!).

### Syntax & Clean Example

```python
defaults = {"theme": "light", "timeout": 30}
overrides = {"theme": "dark", "retries": 3}

# 1. Modern dict merge operator `|` (Python 3.9+, non-mutating — right side wins!)
config = defaults | overrides  # {'theme': 'dark', 'timeout': 30, 'retries': 3}

# 2. Safe lookup with .get() (never triggers KeyError)
timeout = config.get("timeout", 10)

# 3. Dict key views support set operations!
shared_keys = defaults.keys() & overrides.keys()  # {'theme'}

# 4. Sorting a dict by value cleanly
scores = {"alice": 88, "bob": 95, "cara": 91}
leaderboard = sorted(scores.items(), key=lambda kv: kv[1], reverse=True)
```

### Under the Hood / How It Works

- **Hashable key requirement:** Keys must implement consistent `__hash__` and `__eq__` (if `a == b`, then `hash(a) == hash(b)` MUST hold!).
- **Compact dict layout:** Uses two arrays (a sparse index table + a dense entries table), cutting RAM usage by ~20–25% while keeping insertion order for free.
- **Dict views:** `dict_keys` supports set operations. `dict_items` also supports set operations when every `(key, value)` pair is hashable.

### Interview Quick-Check

> **Q:** Why can't a `list` be a dictionary key, and what happens if you mutate a custom object's fields used in `__hash__` after inserting it into a `dict`?
> **A:** Lists are unhashable (`__hash__ = None`) because mutating them would change their hash bucket. Mutating a hashed key breaks dictionary lookup — the entry becomes unreachable in the wrong hash slot!

## Related Ideas

- [[collections - deque, Counter, defaultdict, and namedtuple]] — Using `defaultdict` and `Counter` cleanly
- [[Python Data Model - Dunder Methods (repr, eq, hash, len)]] — Implementing `__eq__` and `__hash__` properly

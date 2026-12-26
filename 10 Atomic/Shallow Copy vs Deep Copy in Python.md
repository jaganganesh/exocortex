---
Date: "2026-12-26"
Tags:
  - python
  - copy
  - memory
  - foundations
Linking Notes:
  - "[[PY 01 - Foundations, Object Model & Built-in Types]]"
Reference:
  - "Python Official Docs — copy module"
  - "Fluent Python — Chapter 6"
---

## Idea

A **shallow copy** (`list.copy()`, `lst[:]`, `copy.copy(obj)`) creates a new outer container but fills it with **references to the same inner objects**. **`copy.deepcopy(obj)`** recursively duplicates every nested level and automatically handles circular references via a `memo` dict.

### Syntax & Clean Example

```python
import copy

# CLASSIC INTERVIEW BUG: `[[0] * 3] * 3` creates 3 references to the SAME inner list!
# BAD:  grid = [[0] * 3] * 3; grid[0][0] = 1  -> mutates ALL 3 rows!
# GOOD: list comprehension creates 3 independent inner lists
grid = [[0] * 3 for _ in range(3)]
grid[0][0] = 1
print(grid)  # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]

# Shallow vs Deep copy on nested structures
config = {"db": {"host": "localhost", "ports": [5432]}}
shallow = config.copy()
deep = copy.deepcopy(config)

deep["db"]["ports"].append(5433)
print(config["db"]["ports"])  # [5432] (untouched!)
```

### Interview Quick-Check

> **Q:** Why does `matrix = [[0] * 3] * 3; matrix[0][0] = 9` change all three rows?
> **A:** Multiplying a list of mutable lists repeats the **same inner list reference** 3 times. Always initialize 2D grids with `[[0] * cols for _ in range(rows)]`.

## Related Ideas

- [[Python Object Model - Names, References, and Mutability]] — Why aliasing happens in nested structures
- [[Comprehensions - List, Dict, Set, and Generator Expressions]] — Safe 2D grid creation

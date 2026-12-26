---
Date: "2026-12-26"
Tags:
  - python
  - itertools
  - iteration
  - interview-essential
Linking Notes:
  - "[[PY 02 - Control Flow, Iteration & Comprehensions]]"
Reference:
  - "Python Official Docs — itertools"
---

## Idea

Prefer Python's C-speed built-ins (`enumerate`, `zip(..., strict=True)`, `reversed`, `any`, `all`) and **`itertools`** over manual index loops.

### Syntax & Clean Example

```python
import itertools

# 1. enumerate(iterable, start=1) — never write `for i in range(len(items)):`!
tasks = ["lint", "test", "build"]
for idx, task in enumerate(tasks, start=1):
    print(f"{idx}. {task}")

# 2. zip(..., strict=True) (Python 3.10+) catches mismatched lengths immediately!
names = ["Ana", "Bo"]
scores = [95, 88]
for name, score in zip(names, scores, strict=True):
    print(f"{name}: {score}")

# 3. High-ROI itertools helpers for daily code & interviews
batched = list(itertools.batched(range(7), 3))       # [(0,1,2), (3,4,5), (6,)] (Py 3.12+)
chained = list(itertools.chain([1, 2], [3, 4]))      # [1, 2, 3, 4] (zero intermediate copies!)
prefix_sums = list(itertools.accumulate([2, 4, 6]))  # [2, 6, 12]
pairs = list(itertools.combinations(["A", "B", "C"], 2))  # [('A','B'), ('A','C'), ('B','C')]
```

### Common Pitfalls & Interview Traps

- **`itertools.groupby()` ONLY groups _consecutive_ equal elements!** Sort the input by the same key first if you want global grouping (or use `collections.defaultdict(list)` for $O(n)$ unsorted grouping!).

### Interview Quick-Check

> **Q:** Why does `itertools.groupby("AABAA")` produce 3 groups instead of 2?
> **A:** `groupby()` streams lazily and starts a new group every time the key changes (`A`, `B`, `A`). Sort first or use `defaultdict(list)`.

## Related Ideas

- [[Sliding Window, Two Pointers, and Prefix Sums in Python]] — Using `itertools.accumulate` for prefix sums
- [[collections - deque, Counter, defaultdict, and namedtuple]] — Grouping unsorted data in $O(n)$ with `defaultdict`

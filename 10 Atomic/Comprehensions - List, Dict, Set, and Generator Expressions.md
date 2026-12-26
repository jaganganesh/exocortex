---
Date: "2026-12-26"
Tags:
  - python
  - comprehensions
  - generators
  - pythonic
Linking Notes:
  - "[[PY 02 - Control Flow, Iteration & Comprehensions]]"
Reference:
  - "Fluent Python — Chapter 2"
  - "Effective Python — Item 27"
---

## Idea

Comprehensions are faster and more readable than manual `append()` loops or `map()`/`filter()` with lambdas. Use **generator expressions (`(...)`)** instead of list comprehensions when you only need to iterate once (e.g., inside `sum()`, `any()`, `all()`, `max()`) to keep memory **$O(1)$**!

### Syntax & Clean Example

```python
nums = [1, 2, 3, 4, 5, 6]

# 1. List comprehension with filter
even_squares = [n * n for n in nums if n % 2 == 0]  # [4, 16, 36]

# 2. Dict comprehension (inverting/filtering a mapping)
prices = {"apple": 2, "banana": 1, "cherry": 5}
expensive = {k: v for k, v in prices.items() if v >= 2}

# 3. Set comprehension (unique normalized tags)
raw_tags = [" Python ", "python", "TYPING"]
clean_tags = {t.strip().lower() for t in raw_tags}

# 4. Generator expression: O(1) memory, short-circuits on any()/all()!
total_even_sq = sum(n * n for n in nums if n % 2 == 0)
has_large = any(n > 100 for n in range(1_000_000))  # Stops immediately at 101!
```

### Common Pitfalls & Interview Traps

- **Readability limit:** Never nest more than **2 `for` clauses** in a comprehension — if it takes two lines to mentally parse, write a clean `for` loop or helper function!
- **Never use a list comprehension purely for side effects** (`[print(x) for x in items]` builds a useless list of `None`s!).

### Interview Quick-Check

> **Q:** Why is `sum(x * x for x in range(10_000_000))` better than `sum([x * x for x in range(10_000_000)])`?
> **A:** The generator expression computes values lazily in **$O(1)$ memory**, whereas the list comprehension allocates a 10-million-element list in RAM first.

## Related Ideas

- [[Generators, yield, and yield from]] — Writing custom lazy generators
- [[itertools and Built-in Iteration Utilities]] — Pairing `any`, `all`, `zip`, `enumerate` with generators

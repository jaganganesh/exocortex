---
Date: "2026-12-26"
Tags:
  - python
  - big-o
  - algorithms
  - performance
  - interview-essential
Linking Notes:
  - "[[PY 03 - Data Structures & collections Mastery]]"
Reference:
  - "Python Wiki — TimeComplexity"
---

## Idea

| Container          | Operation                                        |   Average Time    | Notes                                     |
| :----------------- | :----------------------------------------------- | :---------------: | :---------------------------------------- |
| **`list`**         | `lst[i]`, `append()`, `pop()`                    |    **$O(1)$**     | End-only amortized                        |
| **`list`**         | `pop(0)`, `insert(0, x)`, `x in lst`             |    **$O(n)$**     | Shifts elements / linear scan!            |
| **`list`**         | `sort()` / `sorted()`                            | **$O(n \log n)$** | Stable Timsort ($O(n)$ on nearly sorted!) |
| **`list`**         | `lst[a:b]` (slice)                               |    **$O(k)$**     | Copies $k = b - a$ references             |
| **`deque`**        | `append()`, `appendleft()`, `pop()`, `popleft()` |    **$O(1)$**     | Ideal for queues & sliding windows        |
| **`deque`**        | Random index `d[i]` (middle)                     |    **$O(n)$**     | Doubly linked blocks                      |
| **`dict` / `set`** | `get`, `set`, `del`, `x in d`                    |    **$O(1)$**     | Hash table ($O(n)$ worst-case collisions) |
| **`str`**          | `"".join(parts)`                                 |    **$O(n)$**     | Total character length                    |

### Interview Quick-Check

> **Q:** What hidden complexity bug occurs if you do `if item in seen_list:` inside a loop of $n$ items?
> **A:** `in` on a `list` is $O(n)$, turning the loop into $O(n^2)$. Switching `seen` to a `set` reduces total time to $O(n)$.

## Related Ideas

- [[collections - deque, Counter, defaultdict, and namedtuple]] — Replacing $O(n)$ list operations with `deque` and `set`
- [[Profiling, Benchmarking, and Optimization Patterns]] — Measuring real bottlenecks

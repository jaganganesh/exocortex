---
Date: "2026-12-26"
Tags:
  - python
  - heapq
  - bisect
  - algorithms
  - interview-essential
Linking Notes:
  - "[[PY 03 - Data Structures & collections Mastery]]"
Reference:
  - "Python Official Docs — heapq & bisect"
---

## Idea

- **`heapq`:** Implements a **min-heap** on top of a regular Python `list` ($O(\log n)$ push/pop, $O(n)$ `heapify`). For a **max-heap**, negate numeric priorities (`-val`)!
- **`bisect`:** C-speed **binary search** on sorted lists ($O(\log n)$ `bisect_left` / `bisect_right`).

### Syntax & Clean Example

```python
import bisect
import heapq

# 1. Min-heap & O(n) heapify
nums = [5, 1, 9, 3, 7]
heapq.heapify(nums)             # O(n) in-place!
smallest = heapq.heappop(nums)  # 1

# 2. Max-heap pattern (negate priorities) + tie-breaker counter for non-comparable payloads!
max_heap: list[tuple[int, int, str]] = []
for idx, (prio, task) in enumerate([(2, "email"), (5, "deploy"), (5, "alert")]):
    heapq.heappush(max_heap, (-prio, idx, task))
_, _, top_task = heapq.heappop(max_heap)  # "deploy"

# 3. Binary search on a sorted list
sorted_scores = [10, 20, 20, 30, 50]
left_idx = bisect.bisect_left(sorted_scores, 20)    # 1 (first 20)
right_idx = bisect.bisect_right(sorted_scores, 20)  # 3 (after last 20)
```

### Common Pitfalls & Interview Traps

- **Tuple comparison crash in `heapq`:** Pushing `(priority, node_obj)` crashes with `TypeError: '<' not supported between instances` whenever two items tie on `priority`! Always insert a unique tie-breaker `(priority, counter, node_obj)`.

### Interview Quick-Check

> **Q:** How do you implement a max-heap in Python using `heapq`, and what is the time complexity of `heapq.heapify(arr)`?
> **A:** Negate numeric priorities when pushing and negate again when popping. `heapq.heapify(arr)` runs in **$O(n)$** time (faster than pushing $n$ items in $O(n \log n)$).

## Related Ideas

- [[Big-O Complexity of Python Built-in Operations]] — Heap and binary search complexities
- [[Graph Traversal (BFS, DFS, Topological Sort) in Python]] — Using `heapq` for Dijkstra's shortest path

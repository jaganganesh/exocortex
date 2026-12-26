---
Date: "2026-12-26"
Tags:
  - python
  - collections
  - deque
  - counter
  - interview-essential
Linking Notes:
  - "[[PY 03 - Data Structures & collections Mastery]]"
Reference:
  - "Python Official Docs — collections"
---

## Idea

The `collections` standard library module turns clunky interview boilerplate into crisp, bug-free $O(1)$ / $O(n)$ Python:

### Syntax & Clean Example

```python
from collections import Counter, defaultdict, deque

# 1. deque: O(1) append/pop on BOTH ends (ALWAYS use for BFS queues & sliding windows!)
queue = deque(["task1", "task2"])
queue.append("task3")
first = queue.popleft()  # O(1)! (list.pop(0) is O(n)!)

# Bounded ring buffer (keeps last N items automatically!)
recent_logs: deque[str] = deque(maxlen=3)
for i in range(5):
    recent_logs.append(f"log_{i}")  # deque(['log_2', 'log_3', 'log_4'])

# 2. Counter: instant frequency maps, anagram checks, and top-K elements
freq = Counter("abracadabra")
top_two = freq.most_common(2)  # [('a', 5), ('b', 2)]

# 3. defaultdict: clean grouping without `if key not in d:` boilerplate
groups: defaultdict[int, list[str]] = defaultdict(list)
for word in ["cat", "dog", "bird", "ant"]:
    groups[len(word)].append(word)
```

### Common Pitfalls & Interview Traps

- **Reading a missing key from `defaultdict` inserts a default entry!** Use `.get(key)` when you only want to check/read without mutating the dict.

### Interview Quick-Check

> **Q:** Why must you use `collections.deque.popleft()` instead of `list.pop(0)` for BFS queues in interviews?
> **A:** `list.pop(0)` shifts every remaining element ($O(n)$ per pop, making BFS $O(V^2)$). `deque.popleft()` is strictly $O(1)$.

## Related Ideas

- [[Graph Traversal (BFS, DFS, Topological Sort) in Python]] — Using `deque` for $O(V + E)$ BFS
- [[heapq, bisect, and Priority Queues for Interviews]] — Heaps and binary search utilities

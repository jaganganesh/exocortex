---
Date: "2026-12-26"
Tags:
  - python
  - algorithms
  - graphs
  - bfs
  - dfs
  - interview-essential
Linking Notes:
  - "[[PY 10 - Technical Interview Patterns & Pythonic Idioms]]"
Reference:
  - "NeetCode Graph Patterns"
  - "CLRS Algorithms"
---

## Idea

Clean, bug-free $O(V + E)$ graph templates ready for whiteboards:

### Syntax & Clean Example

```python
from collections import defaultdict, deque

# 1. BFS Shortest Path in an Unweighted Graph — O(V + E)
def bfs_shortest_distance(graph: dict[str, list[str]], start: str, target: str) -> int:
    if start == target:
        return 0
    visited = {start}  # ALWAYS mark visited on ENQUEUE (not dequeue!) to prevent duplicates!
    queue = deque([(start, 0)])
    while queue:
        node, dist = queue.popleft()
        for neighbor in graph.get(node, ()):
            if neighbor == target:
                return dist + 1
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))
    return -1

# 2. Kahn's Algorithm (Topological Sort + Cycle Detection) — O(V + E)
def topological_sort(num_nodes: int, edges: list[tuple[int, int]]) -> list[int]:
    adj: defaultdict[int, list[int]] = defaultdict(list)
    indegree = [0] * num_nodes
    for src, dst in edges:
        adj[src].append(dst)
        indegree[dst] += 1

    queue = deque(i for i in range(num_nodes) if indegree[i] == 0)
    order: list[int] = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for nxt in adj[node]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                queue.append(nxt)
    return order if len(order) == num_nodes else []  # Empty => cycle detected!
```

### Interview Quick-Check

> **Q:** Why must you add nodes to `visited` when **enqueuing** in BFS rather than when **dequeuing**?
> **A:** Marking on dequeue allows the same node to be pushed into the queue multiple times before it's popped, blowing up memory and time on dense graphs.

## Related Ideas

- [[collections - deque, Counter, defaultdict, and namedtuple]] — Why `deque.popleft()` is essential for BFS
- [[heapq, bisect, and Priority Queues for Interviews]] — Swapping `deque` for `heapq` gives Dijkstra's algorithm

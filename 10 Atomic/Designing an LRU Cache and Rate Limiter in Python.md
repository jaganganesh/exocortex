---
Date: "2026-12-26"
Tags:
  - python
  - system-design
  - lru-cache
  - interviews
  - interview-essential
Linking Notes:
  - "[[PY 10 - Technical Interview Patterns & Pythonic Idioms]]"
Reference:
  - "LeetCode 146 — LRU Cache"
  - "System Design Interview"
---

## Idea

Two of the most frequently asked practical OOP/system-design coding challenges in Python interviews:

### Syntax & Clean Example

```python
from collections import OrderedDict, deque
import time

# 1. O(1) LRU Cache using collections.OrderedDict (clean & production-ready!)
class LRUCache:
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("Capacity must be positive")
        self._capacity = capacity
        self._store: OrderedDict[str, object] = OrderedDict()

    def get(self, key: str) -> object | None:
        if key not in self._store:
            return None
        self._store.move_to_end(key)  # Mark most recently used in O(1)
        return self._store[key]

    def put(self, key: str, value: object) -> None:
        if key in self._store:
            self._store.move_to_end(key)
        self._store[key] = value
        if len(self._store) > self._capacity:
            self._store.popitem(last=False)  # Evict least recently used in O(1)

# 2. Sliding-Window Rate Limiter — O(1) amortized per request
class RateLimiter:
    def __init__(self, max_requests: int, window_seconds: float) -> None:
        self._max = max_requests
        self._window = window_seconds
        self._hits: dict[str, deque[float]] = {}

    def allow(self, client_id: str) -> bool:
        now = time.monotonic()  # Always use monotonic() for elapsed durations!
        q = self._hits.setdefault(client_id, deque())
        while q and now - q[0] >= self._window:
            q.popleft()
        if len(q) >= self._max:
            return False
        q.append(now)
        return True
```

### Interview Quick-Check

> **Q:** Why use `time.monotonic()` instead of `time.time()` in a rate limiter or timeout?
> **A:** `time.time()` can jump backward or forward during NTP clock syncs or DST adjustments, breaking duration math. `time.monotonic()` only ever moves forward.

## Related Ideas

- [[collections - deque, Counter, defaultdict, and namedtuple]] — Using `deque` for sliding-window timestamps
- [[Recursion, Memoization (lru_cache), and Stack Limits]] — Built-in `@lru_cache` vs custom `LRUCache`

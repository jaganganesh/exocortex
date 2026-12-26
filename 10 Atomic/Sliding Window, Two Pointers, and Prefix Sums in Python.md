---
Date: "2026-12-26"
Tags:
  - python
  - algorithms
  - interviews
  - sliding-window
Linking Notes:
  - "[[PY 10 - Technical Interview Patterns & Pythonic Idioms]]"
Reference:
  - "NeetCode / Blind 75 Patterns"
  - "Python Interview Handbook"
---

## Idea

Three $O(n)$ array/string templates that solve ~35% of coding interview problems cleanly:

### Syntax & Clean Example

```python
from collections import defaultdict

# 1. Variable-Size Sliding Window: Longest substring without repeating characters — O(n)
def longest_unique_substring(s: str) -> int:
    last_seen: dict[str, int] = {}
    left = 0
    best = 0
    for right, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1
        last_seen[ch] = right
        best = max(best, right - left + 1)
    return best

# 2. Prefix Sum + Hash Map: Count subarrays summing to k — O(n)
def count_subarrays_with_sum(nums: list[int], k: int) -> int:
    prefix_counts: defaultdict[int, int] = defaultdict(int, {0: 1})
    running_sum = 0
    total = 0
    for num in nums:
        running_sum += num
        total += prefix_counts[running_sum - k]
        prefix_counts[running_sum] += 1
    return total

# 3. Two Pointers (sorted array): Pair summing to target — O(n)
def two_sum_sorted(nums: list[int], target: int) -> tuple[int, int] | None:
    left, right = 0, len(nums) - 1
    while left < right:
        cur = nums[left] + nums[right]
        if cur == target:
            return (left, right)
        if cur < target:
            left += 1
        else:
            right -= 1
    return None
```

### Interview Quick-Check

> **Q:** Why must `prefix_counts` start with `{0: 1}` in `count_subarrays_with_sum`?
> **A:** So that any valid subarray starting at index `0` (where `running_sum == k`, meaning `running_sum - k == 0`) is counted properly.

## Related Ideas

- [[Big-O Complexity of Python Built-in Operations]] — Why these templates run in $O(n)$
- [[collections - deque, Counter, defaultdict, and namedtuple]] — Using `defaultdict` and `Counter` in sliding windows

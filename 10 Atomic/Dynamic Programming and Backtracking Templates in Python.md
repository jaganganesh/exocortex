---
Date: "2026-12-26"
Tags:
  - python
  - algorithms
  - dp
  - backtracking
  - interview-essential
Linking Notes:
  - "[[PY 10 - Technical Interview Patterns & Pythonic Idioms]]"
Reference:
  - "NeetCode DP & Backtracking Patterns"
---

## Idea

Two crisp interview templates: **Top-Down Memoized DP (`@cache`) + Bottom-Up Tabulation**, and **Backtracking (choose -> explore -> unchoose)**.

### Syntax & Clean Example

```python
from functools import cache

# 1. Coin Change (Min coins to make amount) — Bottom-Up DP: O(amount * len(coins)) time
def min_coins(coins: list[int], amount: int) -> int:
    dp = [amount + 1] * (amount + 1)
    dp[0] = 0
    for cur in range(1, amount + 1):
        for coin in coins:
            if coin <= cur:
                dp[cur] = min(dp[cur], dp[cur - coin] + 1)
    return dp[amount] if dp[amount] <= amount else -1

# 2. Top-Down DP with @cache (remember to clear cache if inside a loop!)
def climb_stairs(n: int) -> int:
    @cache
    def ways(step: int) -> int:
        if step <= 2:
            return step
        return ways(step - 1) + ways(step - 2)
    return ways(n)

# 3. Backtracking Template: All Subsets — O(n * 2^n)
def subsets(nums: list[int]) -> list[list[int]]:
    result: list[list[int]] = []
    path: list[int] = []

    def backtrack(start: int) -> None:
        result.append(path.copy())  # ALWAYS copy mutable `path`!
        for i in range(start, len(nums)):
            path.append(nums[i])    # Choose
            backtrack(i + 1)        # Explore
            path.pop()              # Unchoose (backtrack)

    backtrack(0)
    return result
```

### Interview Quick-Check

> **Q:** Why must you call `result.append(path.copy())` instead of `result.append(path)` in backtracking?
> **A:** `path` is mutated in-place throughout recursion — appending `path` directly stores references to the exact same list, which ends up empty (`[]`) at the end!

## Related Ideas

- [[Recursion, Memoization (lru_cache), and Stack Limits]] — Using `@cache` and recursion limits
- [[Shallow Copy vs Deep Copy in Python]] — Why `path.copy()` is required

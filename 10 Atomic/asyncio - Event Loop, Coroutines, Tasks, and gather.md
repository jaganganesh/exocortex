---
Date: "2026-12-26"
Tags:
  - python
  - asyncio
  - concurrency
  - async-await
  - interview-essential
Linking Notes:
  - "[[PY 08 - Concurrency, Asyncio & the GIL]]"
Reference:
  - "Python Official Docs — asyncio"
  - "Fluent Python — Chapter 21"
---

## Idea

`asyncio` achieves high-concurrency I/O on a **single thread** via cooperative multitasking: coroutines (`async def`) explicitly yield control at **`await`** points so the Event Loop can drive thousands of other I/O operations concurrently.

### Syntax & Clean Example

```python
import asyncio

async def fetch_item(item_id: int, delay: float) -> str:
    await asyncio.sleep(delay)  # Non-blocking! Yields to Event Loop
    return f"item-{item_id}"

async def main() -> list[str]:
    # BAD (sequential — takes 0.2 + 0.2 = 0.4s):
    # a = await fetch_item(1, 0.2)
    # b = await fetch_item(2, 0.2)

    # GOOD (concurrent — takes max(0.2, 0.2) = 0.2s, preserves order!):
    results = await asyncio.gather(
        fetch_item(1, 0.2),
        fetch_item(2, 0.2),
    )
    return results
```

### Common Pitfalls & Interview Traps

- **Calling `fetch_item(1, 0.2)` WITHOUT `await` or `create_task()` does NOT start it!** It merely creates an un-awaited coroutine object and triggers a `RuntimeWarning`.
- **Fire-and-forget `asyncio.create_task()` trap:** The Event Loop holds only a **weak reference** to tasks — always store strong references to background tasks in a `set` until they finish, or they can be garbage-collected mid-execution!

### Interview Quick-Check

> **Q:** What happens if you call `time.sleep(5)` inside an `async def` coroutine?
> **A:** It **blocks the entire Event Loop thread** for 5 seconds, freezing every other concurrent coroutine! Always use `await asyncio.sleep(5)` (or `await asyncio.to_thread(blocking_fn)` for legacy sync code).

## Related Ideas

- [[Asyncio Concurrency Control - TaskGroup, Semaphores, and Timeouts]] — Structured concurrency in Python 3.11+
- [[Async Generators, Async Context Managers, and Blocking Traps]] — Offloading blocking code with `asyncio.to_thread`

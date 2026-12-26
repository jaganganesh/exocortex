---
Date: "2026-12-26"
Tags:
  - python
  - asyncio
  - taskgroup
  - python311
  - concurrency
Linking Notes:
  - "[[PY 08 - Concurrency, Asyncio & the GIL]]"
Reference:
  - "Python 3.11+ Official Docs — asyncio.TaskGroup & asyncio.timeout"
---

## Idea

Modern Python 3.11+ introduces **Structured Concurrency** with **`asyncio.TaskGroup`** (safer than `asyncio.gather`) and **`asyncio.timeout()`**, plus **`asyncio.Semaphore`** to cap concurrent requests so you don't overwhelm downstream APIs.

### Syntax & Clean Example

```python
import asyncio

async def fetch_limited(sem: asyncio.Semaphore, url: str) -> str:
    async with sem:  # At most N coroutines enter this block simultaneously!
        await asyncio.sleep(0.05)
        return f"OK:{url}"

async def fetch_all(urls: list[str], max_concurrent: int = 5) -> list[str]:
    sem = asyncio.Semaphore(max_concurrent)
    tasks: list[asyncio.Task[str]] = []

    # Timeout + TaskGroup: if ANY task fails or timeout expires, ALL sibling tasks cancel cleanly!
    async with asyncio.timeout(10.0):
        async with asyncio.TaskGroup() as tg:
            for url in urls:
                tasks.append(tg.create_task(fetch_limited(sem, url)))

    return [t.result() for t in tasks]
```

### Interview Quick-Check

> **Q:** Why is `asyncio.TaskGroup` generally safer than `asyncio.gather()`?
> **A:** If one task fails inside a `TaskGroup`, it automatically **cancels all sibling tasks**, waits for them to clean up, and surfaces all errors in an `ExceptionGroup` — preventing leaked orphan tasks.

## Related Ideas

- [[asyncio - Event Loop, Coroutines, Tasks, and gather]] — Core `asyncio` mechanics
- [[Custom Exceptions and Exception Groups (except-star)]] — Handling `ExceptionGroup` from `TaskGroup`

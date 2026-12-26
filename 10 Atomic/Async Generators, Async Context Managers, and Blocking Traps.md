---
Date: "2026-12-26"
Tags:
  - python
  - asyncio
  - async-generators
  - concurrency
Linking Notes:
  - "[[PY 08 - Concurrency, Asyncio & the GIL]]"
Reference:
  - "Python Official Docs — asyncio.to_thread & contextlib.asynccontextmanager"
---

## Idea

Use `async with` for async resources (DB pools, HTTP sessions), `async for` for streaming async generators, and **`asyncio.to_thread()`** whenever you must call a blocking sync library (`requests`, `sqlite3`, file hashing) inside an `async` app.

### Syntax & Clean Example

```python
import asyncio
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

@asynccontextmanager
async def managed_session(name: str) -> AsyncIterator[str]:
    await asyncio.sleep(0)  # async setup
    try:
        yield f"session:{name}"
    finally:
        await asyncio.sleep(0)  # guaranteed async teardown

async def stream_pages(total: int) -> AsyncIterator[int]:
    for page in range(1, total + 1):
        await asyncio.sleep(0)
        yield page

# Offloading a blocking sync function without freezing the Event Loop
def blocking_hash(data: bytes) -> int:
    return sum(data)

async def run_safe() -> int:
    return await asyncio.to_thread(blocking_hash, b"payload")
```

### Interview Quick-Check

> **Q:** How do you safely call a legacy synchronous library (like `requests.get`) inside an `asyncio` FastAPI endpoint?
> **A:** Wrap it with `await asyncio.to_thread(requests.get, url)` (or better, switch to an async client like `httpx.AsyncClient`).

## Related Ideas

- [[Context Managers - with Statement and contextlib]] — Synchronous context managers
- [[asyncio - Event Loop, Coroutines, Tasks, and gather]] — Why blocking calls freeze the Event Loop

---
Date: "2026-12-26"
Tags:
  - python
  - exceptions
  - python311
  - concurrency
Linking Notes:
  - "[[PY 06 - Error Handling, Context Managers & File IO]]"
Reference:
  - "PEP 654 — Exception Groups and except*"
---

## Idea

Define a single base domain exception (`class AppError(Exception)`) for your package so callers can catch either broad app errors or specific subclasses. In Python 3.11+, **`ExceptionGroup`** and **`except*`** handle multiple simultaneous errors cleanly (essential for `asyncio.TaskGroup`).

### Syntax & Clean Example

```python
class AppError(Exception):
    pass

class ValidationError(AppError):
    def __init__(self, field: str, message: str) -> None:
        super().__init__(f"{field}: {message}")
        self.field = field

# Python 3.11+ ExceptionGroup + except* (handles multiple concurrent failures!)
def handle_batch() -> None:
    try:
        raise ExceptionGroup("batch failed", [
            ValueError("bad age"),
            KeyError("missing_id"),
        ])
    except* ValueError as eg:
        print("Value errors:", eg.exceptions)
    except* KeyError as eg:
        print("Key errors:", eg.exceptions)
```

### Interview Quick-Check

> **Q:** Should custom exceptions inherit from `BaseException` or `Exception`?
> **A:** Always inherit from **`Exception`**. `BaseException` is reserved for interpreter-exit signals (`KeyboardInterrupt`, `SystemExit`, `GeneratorExit`).

## Related Ideas

- [[Exception Handling - try, except, else, finally, and Chaining]] — Core exception mechanics
- [[Asyncio Concurrency Control - TaskGroup, Semaphores, and Timeouts]] — `TaskGroup` raises `ExceptionGroup` on failures

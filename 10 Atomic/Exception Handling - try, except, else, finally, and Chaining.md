---
Date: "2026-12-26"
Tags:
  - python
  - exceptions
  - errors
  - clean-code
Linking Notes:
  - "[[PY 06 - Error Handling, Context Managers & File IO]]"
Reference:
  - "Python Official Docs — Errors and Exceptions"
  - "Effective Python"
---

## Idea

Keep `try:` blocks as **small as possible** so you only catch the exact operation that can fail. Put code that should run **only when `try` succeeds** in **`else:`**, and guaranteed cleanup in **`finally:`**.

### Syntax & Clean Example

```python
def parse_port(raw: str) -> int:
    try:
        port = int(raw)
    except ValueError as err:
        # Preserve original traceback cleanly with `raise ... from err`!
        raise ValueError(f"Invalid port value: {raw!r}") from err
    else:
        if not (1 <= port <= 65535):
            raise ValueError(f"Port out of range: {port}")
        return port
    finally:
        # Always executes (even on return or exception) — NEVER put `return` here!
        pass
```

### Common Pitfalls & Interview Traps

- **NEVER write bare `except:`!** It catches `KeyboardInterrupt` (Ctrl+C) and `SystemExit`, making programs impossible to kill! Always catch specific exceptions (or at broadest `except Exception as err:`).
- **EAFP vs LBYL:** Python prefers **EAFP** ("Easier to Ask Forgiveness than Permission" — `try: val = d[k] except KeyError:`) over **LBYL** ("Look Before You Leap") because it avoids race conditions on files/keys and is faster on the happy path.

### Interview Quick-Check

> **Q:** Why is `try / except / else` better than putting all success logic inside the `try` block?
> **A:** Keeping `try` minimal ensures you don't accidentally catch unrelated exceptions raised by subsequent success-path code.

## Related Ideas

- [[Custom Exceptions and Exception Groups (except-star)]] — Domain exception hierarchies and Python 3.11 `except*`
- [[Context Managers - with Statement and contextlib]] — Replacing manual `try/finally` cleanup with `with`

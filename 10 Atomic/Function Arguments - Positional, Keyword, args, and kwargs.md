---
Date: "2026-12-26"
Tags:
  - python
  - functions
  - arguments
  - clean-code
Linking Notes:
  - "[[PY 04 - Functions, Scope, Closures & Decorators]]"
Reference:
  - "PEP 570 — Positional-Only Parameters"
  - "Effective Python — Item 25"
---

## Idea

Python lets you enforce ultra-clear function APIs using **`/` (positional-only)** and **`*` (keyword-only)** markers alongside `*args` and `**kwargs`.

### Syntax & Clean Example

```python
# Parameters BEFORE `/` are positional-only; AFTER `*` are keyword-only!
def fetch_page(
    url: str,
    /,
    *,
    timeout: float = 5.0,
    retries: int = 2,
) -> dict[str, object]:
    return {"url": url, "timeout": timeout, "retries": retries}

# Clean, self-documenting call site — impossible to mix up booleans/numbers!
req = fetch_page("https://example.com", timeout=3.0, retries=1)

# Forwarding arbitrary args cleanly in wrappers/decorators
def log_call(fn, *args, **kwargs):
    print(f"Calling {fn.__name__}")
    return fn(*args, **kwargs)
```

### Under the Hood / How It Works

- **Why keyword-only (`*`) is a superpower:** Calling `connect("localhost", 5432, True, False)` is unreadable and error-prone. Putting `*` before optional flags forces `connect("localhost", 5432, use_ssl=True, readonly=False)`.

### Interview Quick-Check

> **Q:** In `def fn(a, /, b, *, c):`, how can `a`, `b`, and `c` be passed?
> **A:** `a` must be positional-only, `b` can be positional or keyword, and `c` must be keyword-only.

## Related Ideas

- [[The Mutable Default Argument Trap and Sentinel Pattern]] — Default argument safety
- [[Decorators - Writing Clean, Parameterized, and Class Decorators]] — Using `*args, **kwargs` in decorators

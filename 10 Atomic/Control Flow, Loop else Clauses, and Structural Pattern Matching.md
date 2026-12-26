---
Date: "2026-12-26"
Tags:
  - python
  - control-flow
  - match-case
  - loops
Linking Notes:
  - "[[PY 02 - Control Flow, Iteration & Comprehensions]]"
Reference:
  - "PEP 634 — Structural Pattern Matching"
  - "Effective Python"
---

## Idea

Python's `for`/`while` loops support an **`else:` clause** that runs **ONLY if the loop completed normally without hitting `break`** (think of it as `no_break:`). Python 3.10+ also introduces **Structural Pattern Matching (`match`/`case`)** for destructuring sequences, mappings, and objects cleanly.

### Syntax & Clean Example

```python
# 1. Loop `else`: clean search without a messy `found = False` flag!
def has_divisor(n: int) -> bool:
    for d in range(2, int(n**0.5) + 1):
        if n % d == 0:
            break
    else:  # Runs ONLY when loop finishes with NO break
        return False
    return True

# 2. Structural Pattern Matching (Python 3.10+) with guards (`if`)
def handle_command(cmd: dict[str, object]) -> str:
    match cmd:
        case {"action": "move", "x": int(x), "y": int(y)} if x >= 0 and y >= 0:
            return f"Moving to ({x}, {y})"
        case {"action": "quit"}:
            return "Shutting down"
        case _:
            return "Unknown command"
```

### Common Pitfalls & Interview Traps

- **Bare names in `match`/`case` are capture variables, NOT constants!** Writing `case STATUS_OK:` binds a local variable `STATUS_OK` matching _anything_! Use dotted names (`case Status.OK:`) for constants.

### Interview Quick-Check

> **Q:** When does the `else:` block attached to a Python `for` loop execute?
> **A:** It executes **only if the loop finished normally without executing a `break` statement** (even if the iterable was empty).

## Related Ideas

- [[Comprehensions - List, Dict, Set, and Generator Expressions]] — Replacing simple accumulation loops
- [[Iterables, Iterators, and the Iterator Protocol]] — How `for` loops drive iterators under the hood

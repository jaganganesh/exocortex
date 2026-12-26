---
Date: "2026-12-26"
Tags:
  - python
  - pytest
  - testing
  - clean-code
Linking Notes:
  - "[[PY 07 - Modules, Packaging & Type Hinting]]"
Reference:
  - "pytest Documentation"
---

## Idea

`pytest` is the industry standard for Python testing: plain `assert` statements (with rich diff introspection), reusable **`@pytest.fixture`** setup/teardown, **`@pytest.mark.parametrize`** for edge-case tables, and `monkeypatch` / `unittest.mock` for isolating I/O.

### Syntax & Clean Example

```python
# Example pytest test module structure
def divide(a: float, b: float) -> float:
    if b == 0:
        raise ZeroDivisionError("Cannot divide by zero")
    return a / b

# In test_math.py:
# import pytest
#
# @pytest.mark.parametrize("a, b, expected", [
#     (10, 2, 5.0),
#     (-9, 3, -3.0),
#     (0, 5, 0.0),
# ])
# def test_divide_valid(a: float, b: float, expected: float) -> None:
#     assert divide(a, b) == expected
#
# def test_divide_by_zero() -> None:
#     with pytest.raises(ZeroDivisionError, match="Cannot divide by zero"):
#         divide(10, 0)
```

### Common Pitfalls & Interview Traps

- **Mock where the symbol is _used_, not where it's _defined_!** If `service.py` does `from db import fetch`, patch `"service.fetch"`, NOT `"db.fetch"`.
- **Prefer dependency injection + in-memory fakes** over heavy mocking whenever possible — tests become less brittle during refactors.

### Interview Quick-Check

> **Q:** Why does `pytest` prefer fixtures over `setUp()`/`tearDown()` methods?
> **A:** Fixtures are explicit (declared as test parameters), composable, scoped (`function`/`module`/`session`), and use `yield` for clean, co-located teardown.

## Related Ideas

- [[Composition, Mixins, and SOLID in Python]] — Dependency injection makes tests clean
- [[Virtual Environments, pyproject.toml, and Modern Tooling (uv, ruff)]] — Running `uv run pytest`

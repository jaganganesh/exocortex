---
Date: "2026-12-26"
Tags:
  - python
  - modules
  - imports
  - architecture
Linking Notes:
  - "[[PY 07 - Modules, Packaging & Type Hinting]]"
Reference:
  - "Python Official Docs — Modules & The Import System"
---

## Idea

Every `.py` file is a **module**; a directory of modules (with `__init__.py` or namespace package) is a **package**. Python caches imported modules in **`sys.modules`** so top-level module code runs **only once** per process.

### Syntax & Clean Example

```python
# Standard import order (PEP 8 / ruff):
# 1. Standard library  2. Third-party  3. Local application
from pathlib import Path

def main() -> None:
    print("Running as standalone script:", Path(__file__).name)

# Guard CLI execution so importing this module in tests does NOT trigger main()!
if __name__ == "__main__":
    main()
```

### Common Pitfalls & Interview Traps

- **Circular imports:** Happen when `a.py` imports `b.py` and `b.py` imports `a.py` at top level. Fix by extracting shared models into a third leaf module, or putting type-only imports inside `if TYPE_CHECKING:`.
- **Shadowing stdlib modules:** Never name a script `random.py`, `json.py`, or `typing.py` — `sys.path[0]` checks the current directory first and shadows Python's standard library!
- **Avoid `from mod import *`:** Pollutes the namespace and breaks static analysis/linters.

### Interview Quick-Check

> **Q:** What does `if __name__ == "__main__":` check?
> **A:** When a file is executed directly (`python app.py`), Python sets `__name__` to `"__main__"`. When imported by another module, `__name__` is the module's name — so guarded code only runs on direct execution.

## Related Ideas

- [[Virtual Environments, pyproject.toml, and Modern Tooling (uv, ruff)]] — Structuring installable Python packages
- [[Type Hints - Basics, Unions, Generics, and Optional]] — Using `if TYPE_CHECKING:` to break type-only import cycles

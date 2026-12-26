---
Date: "2026-12-26"
Tags:
  - python
  - packaging
  - pyproject
  - tooling
Linking Notes:
  - "[[PY 07 - Modules, Packaging & Type Hinting]]"
Reference:
  - "PEP 621 — pyproject.toml"
  - "Astral uv & ruff Docs"
---

## Idea

Never install project packages into your global system Python. Modern Python projects standardize on **`pyproject.toml`** (replacing legacy `setup.py` + `requirements.txt` sprawl), **`uv`** (blazing-fast Rust package/venv/Python manager), **`ruff`** (linter + formatter replacing flake8/black/isort), and **`mypy` / `pyright`** (static type checking).

### Clean Modern `pyproject.toml` Skeleton

```toml
[project]
name = "my-service"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["httpx>=0.27", "pydantic>=2.7"]

[dependency-groups]
dev = ["pytest>=8.0", "ruff>=0.6", "mypy>=1.11"]

[tool.ruff]
line-length = 100
target-version = "py311"
```

### Essential Modern Commands

```bash
uv init && uv add pydantic        # Create project + venv + lockfile (uv.lock)
uv run pytest                     # Run tests inside project venv cleanly
uv run ruff check --fix .         # Lint + auto-fix in milliseconds
uv run mypy src/                  # Static type-check
```

### Interview Quick-Check

> **Q:** Why do production Python projects commit a lockfile (`uv.lock` / `poetry.lock`) alongside `pyproject.toml`?
> **A:** `pyproject.toml` specifies flexible direct dependency ranges (`>=2.7`), while the lockfile pins exact versions and hashes of _all_ transitive dependencies for 100% reproducible builds.

## Related Ideas

- [[Testing with pytest - Fixtures, Parametrize, and Mocking]] — Integrating `pytest` into `pyproject.toml`
- [[Type Hints - Basics, Unions, Generics, and Optional]] — Running `mypy` / `pyright` in CI

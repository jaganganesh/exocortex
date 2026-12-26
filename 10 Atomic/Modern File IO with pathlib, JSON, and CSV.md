---
Date: "2026-12-26"
Tags:
  - python
  - pathlib
  - io
  - json
  - csv
Linking Notes:
  - "[[PY 06 - Error Handling, Context Managers & File IO]]"
Reference:
  - "Python Official Docs — pathlib, json, csv"
---

## Idea

Always use **`pathlib.Path`** instead of legacy `os.path` string manipulation — it's cross-platform, readable (`base / "dir" / "file.json"`), and object-oriented. Always specify **`encoding="utf-8"`** explicitly so Windows (`cp1252`) and Linux behave identically!

### Syntax & Clean Example

```python
import json
from pathlib import Path

def save_config(path: Path, data: dict[str, object]) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    # Atomic-style safe write or clean UTF-8 text write
    path.write_text(json.dumps(data, indent=2), encoding="utf-8")

def load_config(path: Path) -> dict[str, object]:
    if not path.exists():
        return {}
    return json.loads(path.read_text(encoding="utf-8"))
```

### Common Pitfalls & Interview Traps

- **Calling `f.read()` on a multi-gigabyte file:** Loads the entire file into RAM and crashes with OOM. Stream line-by-line with `for line in f:` (O(1) memory).
- **CSV on Windows:** Always pass `newline=""` when opening CSV files (`open(path, "w", newline="", encoding="utf-8")`) so `csv.writer` doesn't insert double blank lines.

### Interview Quick-Check

> **Q:** Why should you always pass `encoding="utf-8"` to `open()` or `Path.read_text()`?
> **A:** Without an explicit encoding, Python falls back to the OS locale default (e.g., `cp1252` on Windows), causing `UnicodeDecodeError` on UTF-8 files containing emojis or non-ASCII text.

## Related Ideas

- [[Strings, f-Strings, Bytes, and Unicode]] — The Unicode Sandwich pattern
- [[Generators, yield, and yield from]] — Streaming large files line-by-line

---
Date: "2026-12-26"
Tags:
  - python
  - metaclasses
  - internals
  - advanced
Linking Notes:
  - "[[PY 09 - Internals, Memory Management & Performance]]"
Reference:
  - "Fluent Python — Chapter 24: Class Metaprogramming"
  - "PEP 487"
---

## Idea

In Python, **classes themselves are objects** — instances of `type` (the default metaclass). In 95% of real-world cases where developers used to write complex metaclasses (plugin registries, subclass validation), Python 3.6+'s **`__init_subclass__`** is **dramatically simpler and cleaner**!

### Syntax & Clean Example

```python
# Modern, clean Plugin Registry using __init_subclass__ (NO metaclass needed!)
class Plugin:
    registry: dict[str, type["Plugin"]] = {}

    def __init_subclass__(cls, *, plugin_name: str, **kwargs: object) -> None:
        super().__init_subclass__(**kwargs)
        if plugin_name in Plugin.registry:
            raise ValueError(f"Duplicate plugin: {plugin_name}")
        Plugin.registry[plugin_name] = cls

class JsonPlugin(Plugin, plugin_name="json"):
    pass

class CsvPlugin(Plugin, plugin_name="csv"):
    pass

print(list(Plugin.registry.keys()))  # ['json', 'csv']
```

### Under the Hood / How It Works

- **`__getattr__` vs `__getattribute__`:**
  - `__getattr__(self, name)`: Called **ONLY when normal attribute lookup fails** (safe, fast, ideal for lazy fallbacks/proxies).
  - `__getattribute__(self, name)`: Called on **EVERY attribute access** (easy to cause infinite recursion unless you call `super().__getattribute__(name)`).

### Interview Quick-Check

> **Q:** What is the difference between `__getattr__` and `__getattribute__`?
> **A:** `__getattribute__` intercepts _every_ attribute lookup unconditionally; `__getattr__` is only invoked as a fallback when the attribute isn't found in the instance or class hierarchy.

## Related Ideas

- [[Classes, Instance vs Class Attributes, and MRO]] — How normal attribute lookup walks MRO
- [[Properties, Descriptors, and __slots__]] — Descriptors vs dynamic attribute hooks

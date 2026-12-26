---
Date: "2026-12-26"
Tags:
  - python
  - abc
  - protocols
  - oop
  - typing
Linking Notes:
  - "[[PY 05 - OOP, Data Model & Modern Classes]]"
Reference:
  - "Fluent Python — Chapter 13: Interfaces, Protocols, and ABCs"
  - "PEP 544"
---

## Idea

Python supports both **nominal interfaces (`abc.ABC`)** (enforced at instantiation time via inheritance) and **structural interfaces (`typing.Protocol`)** (static duck typing — no inheritance required!).

### Syntax & Clean Example

```python
from abc import ABC, abstractmethod
from typing import Protocol

# 1. typing.Protocol (Structural Duck Typing — preferred for decoupled interfaces!)
class Notifier(Protocol):
    def send(self, message: str) -> None: ...

class EmailNotifier:  # Does NOT need to inherit from Notifier!
    def send(self, message: str) -> None:
        print(f"Email: {message}")

def alert(notifier: Notifier, msg: str) -> None:
    notifier.send(msg)

alert(EmailNotifier(), "Deployment complete")

# 2. abc.ABC (Nominal — use when subclasses share concrete methods + enforce overrides)
class Exporter(ABC):
    @abstractmethod
    def export(self, data: dict[str, object]) -> str: ...
```

### Interview Quick-Check

> **Q:** When should you choose `typing.Protocol` over `abc.ABC`?
> **A:** Choose `Protocol` when you want decoupled structural typing (even third-party classes you don't own can satisfy it without inheriting). Choose `ABC` when you want runtime instantiation checks and shared base implementation.

## Related Ideas

- [[Advanced Typing - Protocol, TypeGuard, ParamSpec, and Literal]] — More static typing protocols
- [[Composition, Mixins, and SOLID in Python]] — Decoupling components cleanly

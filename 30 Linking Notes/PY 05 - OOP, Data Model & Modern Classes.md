---
Date: "2026-12-26"
Tags:
  - python
  - moc
  - oop
  - data-model
Project:
  - "[[Python]]"
---

## Overview

Instance vs class attributes & C3 MRO, dunder methods (`__repr__`, `__eq__`, `__hash__`), `@property`/descriptors/`__slots__`, `dataclasses`/`NamedTuple`/`TypedDict`, ABCs/Protocols, and composition.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

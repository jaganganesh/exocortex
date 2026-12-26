---
Date: "2026-12-26"
Tags:
  - python
  - moc
  - errors
  - io
Project:
  - "[[Python]]"
---

## Overview

Structured `try`/`except`/`else`/`finally` & exception chaining, custom exceptions & `except*` groups, context managers (`with`, `contextlib`), and modern `pathlib`/JSON/CSV I/O.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

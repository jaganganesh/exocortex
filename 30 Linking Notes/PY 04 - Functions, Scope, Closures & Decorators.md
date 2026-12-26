---
Date: "2026-12-26"
Tags:
  - python
  - moc
  - functions
  - decorators
Project:
  - "[[Python]]"
---

## Overview

Positional/keyword/`*args`/`**kwargs`, the mutable default argument trap, LEGB scope & closures, lambdas/`functools`, clean decorators with `functools.wraps`, and recursion/memoization.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

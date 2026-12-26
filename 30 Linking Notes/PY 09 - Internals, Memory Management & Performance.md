---
Date: "2026-12-26"
Tags:
  - python
  - moc
  - internals
  - performance
Project:
  - "[[Python]]"
---

## Overview

CPython reference counting & cyclic GC, weakrefs & interning, profiling (`cProfile`/`timeit`) & optimization, metaclasses/`__init_subclass__`, and regex (`re`) performance.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

---
Date: "2026-12-26"
Tags:
  - python
  - moc
  - control-flow
  - iteration
Project:
  - "[[Python]]"
---

## Overview

Loop `else` clauses, structural pattern matching (`match`/`case`), list/dict/set comprehensions & generator expressions, the Iterator Protocol, `yield`/`yield from`, and `itertools`.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

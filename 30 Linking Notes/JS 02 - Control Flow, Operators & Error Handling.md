---
Date: "2026-12-26"
Tags:
  - javascript
  - moc
  - control-flow
Project:
  - "[[JavaScript]]"
---

## Overview

Covers modern defensive operators (`??`, `?.`, short-circuiting), iteration constructs (`for...of` vs `for...in`), structured error handling with custom Error subclasses, and Strict Mode.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

---
Date: "2026-12-26"
Tags:
  - javascript
  - moc
  - arrays
  - data-structures
Project:
  - "[[JavaScript]]"
---

## Overview

Covers functional array pipelines (`map`, `filter`, `reduce`), modern non-mutating ES2023+ array methods, `Map` vs `Object`, `Set` vs `Array`, memory-safe `WeakMap`/`WeakSet`, and the Iteration/Generator protocols.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

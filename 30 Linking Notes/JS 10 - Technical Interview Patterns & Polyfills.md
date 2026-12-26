---
Date: "2026-12-26"
Tags:
  - javascript
  - moc
  - interviews
  - polyfills
Project:
  - "[[JavaScript]]"
---

## Overview

Hands-on interview workbench: clean, spec-aware polyfills (`map`/`filter`/`reduce`, `bind`/`call`/`apply`, `Promise.all`), classic coding challenges (deep clone, flatten, Event Emitter), and Big-O complexity tables.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

---
Date: "2026-12-26"
Tags:
  - typescript
  - moc
  - narrowing
Project:
  - "[[TypeScript]]"
---

## Overview

Refining broad union types into exact types at compile time: built-in guards, discriminated unions + exhaustiveness, custom `is`/`asserts` predicates, and closure narrowing traps.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

---
Date: "2026-12-26"
Tags:
  - typescript
  - moc
  - objects
  - types
Project:
  - "[[TypeScript]]"
---

## Overview

Modeling domain data accurately: `type` vs `interface`, optional/readonly/index signatures, union & intersection types, excess property checking, `as const`, and `satisfies`.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

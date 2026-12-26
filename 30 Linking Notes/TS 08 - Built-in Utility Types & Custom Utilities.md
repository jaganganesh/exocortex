---
Date: "2026-12-26"
Tags:
  - typescript
  - moc
  - utilities
Project:
  - "[[TypeScript]]"
---

## Overview

Standard library transformations (`Partial`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `ReturnType`, `Awaited`), custom deep utilities, and branded nominal types.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

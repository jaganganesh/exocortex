---
Date: "2026-12-26"
Tags:
  - typescript
  - moc
  - modules
  - ecosystem
Project:
  - "[[TypeScript]]"
---

## Overview

Real-world architecture: ESM & `moduleResolution` (`bundler` vs `nodenext`), `.d.ts` files & `@types`, declaration merging/module augmentation, Zod runtime validation, and JS-to-TS migration.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

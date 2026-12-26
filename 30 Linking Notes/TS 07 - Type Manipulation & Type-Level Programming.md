---
Date: "2026-12-26"
Tags:
  - typescript
  - moc
  - type-level
Project:
  - "[[TypeScript]]"
---

## Overview

TypeScript's type-level language: `keyof`/`typeof`/indexed access, distributive conditional types, `infer`, mapped types with `as` key remapping, template literal types, and recursion.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

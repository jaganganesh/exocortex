---
Date: "2026-12-26"
Tags:
  - python
  - moc
  - foundations
Project:
  - "[[Python]]"
---

## Overview

Python's object model (names as references, mutability), numbers/identity (`is` vs `==`), strings/f-strings/bytes, truthiness & walrus operator (`:=`), and shallow vs deep copies.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

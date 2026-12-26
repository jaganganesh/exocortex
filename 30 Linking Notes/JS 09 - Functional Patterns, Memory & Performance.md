---
Date: "2026-12-26"
Tags:
  - javascript
  - moc
  - performance
  - fp
Project:
  - "[[JavaScript]]"
---

## Overview

Covers production engineering patterns: pure functions, currying & composition, memoization, debounce vs throttle, garbage collection & memory leak prevention, and essential regular expressions.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

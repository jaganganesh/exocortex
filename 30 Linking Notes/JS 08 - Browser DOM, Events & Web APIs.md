---
Date: "2026-12-26"
Tags:
  - javascript
  - moc
  - dom
  - browser
Project:
  - "[[JavaScript]]"
---

## Overview

Covers practical frontend engineering: safe DOM manipulation (preventing XSS), event propagation and delegation, browser storage trade-offs, rendering performance (reflow/repaint/`rAF`), and `JSON` serialization.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

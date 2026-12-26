---
Date: "2026-12-26"
Tags:
  - javascript
  - moc
  - async
  - event-loop
Project:
  - "[[JavaScript]]"
---

## Overview

Explains single-threaded concurrency in JavaScript: execution contexts, the call stack, the Event Loop (microtasks vs macrotasks), Promises, combinators (`all`, `allSettled`, `race`, `any`), `async`/`await`, and `fetch` with `AbortController`.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

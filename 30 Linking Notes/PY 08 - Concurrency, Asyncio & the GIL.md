---
Date: "2026-12-26"
Tags:
  - python
  - moc
  - concurrency
  - asyncio
Project:
  - "[[Python]]"
---

## Overview

The GIL, threading vs multiprocessing vs free-threaded Python (3.13+), `concurrent.futures`, `asyncio` event loop & tasks, `TaskGroup`/semaphores/timeouts, and async pitfalls.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

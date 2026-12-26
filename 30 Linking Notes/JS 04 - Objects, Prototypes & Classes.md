---
Date: "2026-12-26"
Tags:
  - javascript
  - moc
  - objects
  - oop
Project:
  - "[[JavaScript]]"
---

## Overview

Explains how JavaScript objects really work under the hood: property descriptors, immutability, shallow vs deep cloning, prototypal inheritance, ES6 `class` syntax, private `#fields`, and getters/setters.

## Table of Contents

```dataview
TABLE WITHOUT ID
  file.link AS "Title",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link)
SORT Status DESC, file.name ASC
```

---
Date: "{{date}}"
Status: Active
Tags:
---

## Goal & Scope

## Connected Linking Notes

```dataview
TABLE WITHOUT ID
  file.link AS "Linking Note",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link) AND contains(lower(file.folder), "linking")
SORT Status DESC, file.name ASC
```

## Research Notes & Drafts

```dataview
TABLE WITHOUT ID
  file.link AS "Atomic Note",
  choice(contains(lower(file.folder), "00 inbox") OR contains(lower(file.folder), "index"), "Draft", "Note") AS "Status"
WHERE contains(file.outlinks, this.file.link) AND !contains(lower(file.folder), "linking")
SORT Status DESC, file.name ASC
```

## Synthesis & Output

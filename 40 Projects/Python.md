---
Date: "2026-12-26"
Status: Active
Tags:
  - python
  - programming
  - interview-prep
  - project
  - bible
---

## Goal & Scope

A complete, beginner-to-advanced Zettelkasten knowledge base for modern **Python (3.11–3.13+)** — built as a daily coding bible, deep conceptual reference, and technical interview handbook.

**Primary Uses:**

- **Daily Coding Reference:** Clean, PEP 8 / Pythonic syntax validated with Python's `ast` parser — free of mutable-default traps, bare `except:`, and $O(n^2)$ pitfalls.
- **Deep Conceptual Understanding:** Mental models drawn from _Fluent Python_ (Luciano Ramalho), _Effective Python_ (Brett Slatkin), _Python Cookbook_, and the Official Python Documentation.
- **Technical Interview Prep:** Big-O complexity tables, DSA templates (sliding window, BFS/DFS, DP, LRU Cache), concurrency trade-offs, and Interview Quick-Checks.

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

### Recommended Learning & Mastery Roadmap

1. **Core Language (Weeks 1–2):** [[PY 01 - Foundations, Object Model & Built-in Types]] and [[PY 02 - Control Flow, Iteration & Comprehensions]].
2. **Data Structures & Functions (Weeks 3–4):** [[PY 03 - Data Structures & collections Mastery]] and [[PY 04 - Functions, Scope, Closures & Decorators]].
3. **OOP & Clean Engineering (Weeks 5–6):** [[PY 05 - OOP, Data Model & Modern Classes]], [[PY 06 - Error Handling, Context Managers & File IO]], and [[PY 07 - Modules, Packaging & Type Hinting]].
4. **Concurrency, Internals & Interviews (Weeks 7–8):** [[PY 08 - Concurrency, Asyncio & the GIL]], [[PY 09 - Internals, Memory Management & Performance]], and [[PY 10 - Technical Interview Patterns & Pythonic Idioms]].

### Active Recall Protocol

- Open any Linking Note, pick 3 Atomic Notes, close the code blocks, and rewrite the idioms and edge cases in a Python REPL.
- Drill the `PY 10` templates under a 15-minute timer without looking at the vault.

---
Date: "2026-12-26"
Status: Active
Tags:
  - javascript
  - programming
  - interview-prep
  - project
  - bible
---

## Goal & Scope

A complete, beginner-friendly yet interview-grade Zettelkasten knowledge base covering modern JavaScript (ES6–ES2025+) from core foundations to engine internals, asynchronous programming, browser APIs, performance, and technical coding challenges.

**Primary Uses:**

- **Daily Coding Reference:** Clean, idiomatically validated syntax free of code smells and legacy traps.
- **Deep Conceptual Understanding:** Mental models drawn from _You Don't Know JS Yet_, _Eloquent JavaScript_, _JavaScript: The Definitive Guide_, and MDN Web Docs.
- **Technical Interview Prep:** Built-in interview quick-checks, edge-case traps, Big-O tables, and production-quality polyfills.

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

### Recommended Learning & Review Order

1. **Core Language (Weeks 1–2):** Start with [[JS 01 - Foundations, Types & Coercion]] and [[JS 02 - Control Flow, Operators & Error Handling]].
2. **The Heart of JS (Weeks 3–4):** Master [[JS 03 - Functions, Scope & Closures]] and [[JS 04 - Objects, Prototypes & Classes]] — these account for ~40% of JS interview questions.
3. **Data & Async (Weeks 5–6):** Study [[JS 05 - Arrays, Collections & Iteration]] and [[JS 06 - Execution Model, Event Loop & Async JS]].
4. **Modern Ecosystem & Browser (Week 7):** Cover [[JS 07 - Modern ES6+ Syntax & Modules]] and [[JS 08 - Browser DOM, Events & Web APIs]].
5. **Senior-Level Polish (Week 8):** Drill [[JS 09 - Functional Patterns, Memory & Performance]] and [[JS 10 - Technical Interview Patterns & Polyfills]].

### Active Recall Protocol

- Never passively re-read notes. Open any Linking Note, pick 3 Atomic Notes from the Dataview table, hide the code block, and rewrite the concept and its edge cases from memory in a scratchpad.
- Answer every **Interview Quick-Check** out loud as if explaining to an interviewer.

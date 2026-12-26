---
Date: "2026-12-26"
Status: Active
Tags:
  - typescript
  - programming
  - interview-prep
  - project
  - bible
---

## Goal & Scope

A complete, beginner-to-mastery Zettelkasten knowledge base for modern **TypeScript (5.x+)** — designed as a daily engineering reference, conceptual bible, and technical interview trainer.

**Primary Uses:**

- **Daily Coding Reference:** Strict, idiomatic TypeScript syntax free of `any` leaks, unsafe casts, and legacy anti-patterns.
- **Deep Type-System Intuition:** Mental models drawn from _Effective TypeScript_ (Dan Vanderkam), _Programming TypeScript_ (Boris Cherny), _Total TypeScript_ (Matt Pocock), and the official TypeScript Handbook.
- **Technical Interview Prep:** Interview Quick-Checks, subtle gotchas, variance rules, and hands-on Type Challenges.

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

1. **Foundations (Weeks 1–2):** [[TS 01 - Foundations, Compiler & Setup]] and [[TS 02 - Objects, Interfaces & Type Aliases]].
2. **Everyday Fluency (Weeks 3–4):** [[TS 03 - Type Narrowing & Control Flow Analysis]], [[TS 04 - Functions, Overloads & Callables]], and [[TS 05 - Classes, OOP & Access Control]].
3. **Generics & Type-Level Power (Weeks 5–6):** [[TS 06 - Generics - From Basics to Mastery]], [[TS 07 - Type Manipulation & Type-Level Programming]], and [[TS 08 - Built-in Utility Types & Custom Utilities]].
4. **Production & Senior Mastery (Weeks 7–8):** [[TS 09 - Modules, Declaration Files & Ecosystem]] and [[TS 10 - Patterns, Performance & Interview Challenges]].

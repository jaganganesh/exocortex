---
Date: "2026-12-26"
Tags:
  - javascript
  - memory
  - garbage-collection
  - performance
Linking Notes:
  - "[[JS 09 - Functional Patterns, Memory & Performance]]"
Reference:
  - "MDN Web Docs — Memory Management"
  - "V8 Blog — Orinoco Garbage Collector"
---

## Idea

JavaScript manages memory automatically using **Mark-and-Sweep Garbage Collection**: starting from **roots** (global object, active call stack frames, active closures/timers/DOM tree), the engine marks every reachable object and sweeps (frees) everything unreachable.

A **memory leak** happens when objects you no longer need remain **accidentally reachable** from a root.

### The 5 Most Common JavaScript Memory Leaks (& Fixes)

```js
// 1. Forgotten Timers -> Always clearInterval() on cleanup!
const id = setInterval(() => pollStatus(), 5000);
clearInterval(id);

// 2. Detached DOM Nodes -> Don't hold references to removed elements
let cachedModal = document.querySelector("#modal");
cachedModal?.remove();
cachedModal = null; // Release reference so GC can reclaim the DOM subtree!

// 3. Unremoved Event Listeners -> Use AbortController to clean up all listeners at once
const ac = new AbortController();
window.addEventListener("scroll", onScroll, { signal: ac.signal });
ac.abort(); // Removes listener cleanly

// 4. Unbounded Caches -> Use WeakMap or bounded LRU Map
const domCache = new WeakMap(); // Auto-frees when DOM node is removed

// 5. Accidental Globals -> Always run in Strict Mode / ES Modules
```

### Under the Hood / How It Works

- **Generational GC (V8):** Most objects die young. V8 splits the heap into **Young Generation (Nursery)** (fast, frequent minor GC) and **Old Generation** (slower major mark-sweep-compact GC for long-lived objects).
- **Circular references do NOT leak in modern JS:** Mark-and-sweep handles `{ a <-> b }` effortlessly — if neither `a` nor `b` is reachable from a root, both are collected together.

### Common Pitfalls & Interview Traps

- **Closure retention:** If a large buffer is referenced by _one_ inner function that stays alive (e.g., on `window`), the buffer cannot be freed until that inner function is released.

### Interview Quick-Check

> **Q:** Do two objects referencing each other (`a.ref = b; b.ref = a`) cause a memory leak in modern JavaScript?
> **A:** No. Modern JS engines use **Mark-and-Sweep** (reachability from roots), not simple reference counting. Once neither `a` nor `b` is reachable from any root, both are garbage-collected.

## Related Ideas

- [[WeakMap and WeakSet for Memory-Safe Metadata]] — Preventing cache-based memory leaks
- [[Closures - How They Work and Practical Uses]] — Understanding how closures keep variables reachable
- [[Event Bubbling, Capturing, and Event Delegation]] — Cleaning up listeners with `AbortController`

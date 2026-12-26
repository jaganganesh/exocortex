---
Date: "2026-12-26"
Tags:
  - javascript
  - weakmap
  - weakset
  - memory
Linking Notes:
  - "[[JS 05 - Arrays, Collections & Iteration]]"
Reference:
  - "MDN Web Docs — WeakMap & WeakSet"
---

## Idea

`WeakMap` and `WeakSet` hold **weak references** to objects (or non-registered Symbols). If an object has no other references anywhere in your program, the Garbage Collector **automatically reclaims it** — preventing memory leaks without manual cleanup.

### Syntax & Clean Example

```js
// Attach private metadata or cache to objects WITHOUT mutating them or leaking memory
const requestMetadata = new WeakMap();

function trackRequest(req) {
  requestMetadata.set(req, { receivedAt: Date.now(), attempts: 1 });
}

function getMetadata(req) {
  return requestMetadata.get(req);
}

let req = { url: "/api/profile" };
trackRequest(req);
console.log(getMetadata(req)); // { receivedAt: ..., attempts: 1 }

// Once `req` is no longer referenced elsewhere, its WeakMap entry is auto-GC'd!
req = null;

// WeakSet: track the active recursion path for cycle detection
function hasCycle(node, active = new WeakSet()) {
  if (node === null || typeof node !== "object") return false;
  if (active.has(node)) return true;
  active.add(node);
  const cycleFound = Object.values(node).some((child) =>
    hasCycle(child, active),
  );
  active.delete(node);
  return cycleFound;
}
```

### Under the Hood / How It Works

- **Not iterable by design:** `WeakMap` and `WeakSet` have **no `.size`, `.keys()`, `.values()`, or `for...of` support**. Because garbage collection timing is non-deterministic, exposing iteration would make program behavior unpredictable.
- **Key restriction:** Keys in `WeakMap` (and values in `WeakSet`) must be **objects** (or non-registered Symbols) — never strings or numbers.

### Common Pitfalls & Interview Traps

- **Using a regular `Map` to cache per-DOM-node or per-object data:** Even after the DOM node is removed from the page, the `Map` keeps a strong reference to it, causing a classic memory leak. Use `WeakMap` instead.

### Interview Quick-Check

> **Q:** Why doesn't `WeakMap` have a `.size` property or a `.forEach()` method?
> **A:** Because entries can be garbage-collected at any unpredictable moment when their keys become unreachable; exposing `.size` or iteration would expose non-deterministic GC timing to application code.

## Related Ideas

- [[Map vs Object and Set vs Array]] — Strong-reference collections when iteration or primitive keys are needed
- [[Garbage Collection and Common Memory Leaks]] — How mark-and-sweep GC interacts with strong vs weak references
- [[Coding Challenge - Deep Clone and Deep Equality]] — Using `WeakMap` to handle circular references cleanly

---
Date: "2026-12-26"
Tags:
  - javascript
  - memoization
  - performance
  - interview-essential
Linking Notes:
  - "[[JS 09 - Functional Patterns, Memory & Performance]]"
Reference:
  - "JavaScript: The Definitive Guide"
  - "Eloquent JavaScript"
---

## Idea

**Memoization** caches the return value of an expensive **pure function** keyed by its arguments, turning repeated $O(2^n)$ or $O(n)$ computations into $O(1)$ cache lookups. Always bound your cache size in production (e.g., **LRU eviction**) to avoid unbounded memory leaks!

### Syntax & Clean Example

```js
// Bounded Memoization (LRU-style eviction using Map's insertion order!)
function memoize(fn, maxSize = 100) {
  const cache = new Map();

  return function memoized(...args) {
    // Simple key for primitive/JSON-serializable args
    const key = JSON.stringify(args);

    if (cache.has(key)) {
      // Refresh recency for LRU behavior
      const value = cache.get(key);
      cache.delete(key);
      cache.set(key, value);
      return value;
    }

    const result = fn.apply(this, args);
    cache.set(key, result);

    if (cache.size > maxSize) {
      // Map.keys().next().value is the oldest (least recently used) key!
      const oldestKey = cache.keys().next().value;
      cache.delete(oldestKey);
    }

    return result;
  };
}

// Memoized Fibonacci: turns O(2^n) exponential recursion into O(n)
const fib = memoize((n) => (n <= 1 ? n : fib(n - 1) + fib(n - 2)));
console.log(fib(40)); // Instant: 102334155
```

### Under the Hood / How It Works

- **Why `Map` makes LRU Cache trivial in JS:** JavaScript `Map` maintains strict insertion order with $O(1)$ `get`, `set`, and `delete`. Deleting and re-inserting on hit keeps the least-recently-used key at the front (`cache.keys().next().value`).
- **Key collision caution:** `JSON.stringify` works for primitives/plain JSON, but fails on functions/circular objects and treats `undefined` in arrays as `null`. For single-object arguments, use a `WeakMap` instead!

### Common Pitfalls & Interview Traps

- **Memoizing impure functions:** Never memoize functions that read mutable global state or `Date.now()` — you'll serve stale results.
- **Unbounded cache = memory leak:** In long-running servers or SPAs, an infinite `Map` cache grows until the process runs out of memory. Always cap size (`maxSize`) or use a TTL / `WeakMap`.

### Interview Quick-Check

> **Q:** How does a JavaScript `Map` allow implementing an $O(1)$ LRU Cache without writing a manual doubly-linked list?
> **A:** `Map` preserves insertion order in $O(1)$. On every cache hit, delete and re-insert the key to move it to the most-recent end; when exceeding capacity, evict the first key via `cache.keys().next().value`.

## Related Ideas

- [[Closures - How They Work and Practical Uses]] — Memoization hides the cache inside a closure
- [[Map vs Object and Set vs Array]] — Leveraging `Map` insertion order for LRU eviction
- [[WeakMap and WeakSet for Memory-Safe Metadata]] — Using `WeakMap` for object-keyed memoization
- [[Pure Functions, Immutability, and Side Effects]] — Why memoization requires referential transparency

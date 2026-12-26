---
Date: "2026-12-26"
Tags:
  - javascript
  - map
  - set
  - data-structures
Linking Notes:
  - "[[JS 05 - Arrays, Collections & Iteration]]"
Reference:
  - "MDN Web Docs — Map & Set"
---

## Idea

Use **`Map`** instead of plain objects for dynamic key-value dictionaries (especially with non-string keys or frequent additions/deletions), and use **`Set`** instead of arrays for unique collections and $O(1)$ membership lookups.

| Feature                 | `Map`                                           | Plain `Object`                             |
| :---------------------- | :---------------------------------------------- | :----------------------------------------- |
| **Key types**           | **Any value** (objects, functions, primitives)  | Strings & Symbols only                     |
| **Size lookup**         | `map.size` — $O(1)$                             | `Object.keys(obj).length` — $O(n)$         |
| **Prototype collision** | None (completely clean)                         | Inherits `toString`, `constructor`, etc.   |
| **JSON support**        | Manual conversion needed                        | Native `JSON.stringify()`                  |
| **Best for**            | Dynamic caches, frequency maps, graph adjacency | Structured records, configs, JSON payloads |

### Syntax & Clean Example

```js
// 1. Frequency counter with Map (safe even if word is "constructor" or "__proto__")
function countWords(words) {
  const counts = new Map();
  for (const word of words) {
    counts.set(word, (counts.get(word) ?? 0) + 1);
  }
  return counts;
}

// 2. Fast O(1) deduplication and membership checks with Set
const rawTags = ["js", "css", "js", "html", "css"];
const uniqueTags = [...new Set(rawTags)]; // ["js", "css", "html"]

// 3. Modern ES2025 Set operations
const frontend = new Set(["js", "html", "css"]);
const backend = new Set(["js", "sql", "go"]);
const shared = frontend.intersection(backend); // Set { "js" }
const combined = frontend.union(backend); // Set { "js", "html", "css", "sql", "go" }
```

### Under the Hood / How It Works

- **Preserved insertion order:** Both `Map` and `Set` strictly preserve insertion order when iterated with `for...of`.
- **Equality algorithm:** Both use `SameValueZero`, meaning `NaN` is treated as equal to `NaN` (so `map.set(NaN, 1); map.get(NaN)` returns `1`).

### Common Pitfalls & Interview Traps

- **Setting properties directly on a Map (`map["a"] = 1`):** This attaches a regular object property instead of a Map entry — `map.get("a")` will be `undefined` and `map.size` won't increase! Always use `.set()` and `.get()`.
- **`O(n^2)` deduplication smell:** Checking `if (!result.includes(x)) result.push(x)` inside a loop is $O(n^2)$. Using a `Set` reduces it to $O(n)$.

### Interview Quick-Check

> **Q:** Why is `Set.prototype.has()` faster than `Array.prototype.includes()` for checking membership in a large list?
> **A:** `Array.includes()` performs a linear $O(n)$ scan, while `Set.has()` uses hash-table lookup averaging $O(1)$ time.

## Related Ideas

- [[WeakMap and WeakSet for Memory-Safe Metadata]] — Weakly-held versions of `Map` and `Set`
- [[Big-O Complexity of Common JavaScript Operations]] — Comparing $O(1)$ hash lookups vs $O(n)$ array scans
- [[Objects, Property Descriptors, and Immutability]] — When plain objects are the right choice

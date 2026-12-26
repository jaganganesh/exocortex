---
Date: "2026-12-26"
Tags:
  - javascript
  - algorithms
  - recursion
  - interview-essential
Linking Notes:
  - "[[JS 10 - Technical Interview Patterns & Polyfills]]"
Reference:
  - "MDN Web Docs — Array.prototype.flat"
  - "GreatFrontEnd Interview Guide"
---

## Idea

Flattening nested structures is a staple interview problem. Know the built-in `arr.flat(depth)` for daily work, AND both the **recursive (depth-controlled)** and **iterative (stack-overflow-safe)** implementations for interviews.

### Syntax & Clean Example

```js
// 1. Recursive flatten with configurable depth (matches Array.prototype.flat)
function flattenArray(arr, depth = 1) {
  const result = [];
  for (const item of arr) {
    if (Array.isArray(item) && depth > 0) {
      result.push(...flattenArray(item, depth - 1));
    } else {
      result.push(item);
    }
  }
  return result;
}

// 2. Iterative full flatten — O(n) time, ZERO recursion stack overflow risk!
function flattenIterative(arr) {
  const stack = [...arr];
  const result = [];

  while (stack.length > 0) {
    const next = stack.pop();
    if (Array.isArray(next)) {
      stack.push(...next); // Push children back onto stack
    } else {
      result.push(next);
    }
  }
  return result.reverse(); // Reverse once at the end -> O(n) instead of O(n^2) shift()!
}

// 3. Flatten nested object into dot-notation keys (common config/API interview prompt)
function flattenObject(obj, prefix = "", result = {}) {
  for (const [key, value] of Object.entries(obj)) {
    const path = prefix ? `${prefix}.${key}` : key;
    if (value !== null && typeof value === "object" && !Array.isArray(value)) {
      flattenObject(value, path, result);
    } else {
      result[path] = value;
    }
  }
  return result;
}

console.log(flattenIterative([1, [2, [3, [4]]]])); // [1, 2, 3, 4]
console.log(flattenObject({ user: { name: "Kai", meta: { role: "dev" } } }));
// { "user.name": "Kai", "user.meta.role": "dev" }
```

### Under the Hood / How It Works

- **Why `.pop()` + `.reverse()` instead of `.shift()`?** `Array.prototype.shift()` re-indexes the entire array on every step ($O(n)$ per step = $O(n^2)$ total!). Using `.pop()` ($O(1)$) and a single `.reverse()` ($O(n)$) keeps total time strictly **$O(n)$**.

### Interview Quick-Check

> **Q:** What is the time complexity difference between using `stack.shift()` vs `stack.pop()` + `result.reverse()` in iterative flatten?
> **A:** `shift()` is $O(n)$ per element, degrading total runtime to $O(n^2)$. `pop()` is $O(1)$ and a single final `reverse()` is $O(n)$, keeping total complexity $O(n)$.

## Related Ideas

- [[Execution Context and the Call Stack]] — Why iterative stack beats recursion on ultra-deep inputs
- [[Big-O Complexity of Common JavaScript Operations]] — Why `pop()` is $O(1)$ while `shift()` is $O(n)$

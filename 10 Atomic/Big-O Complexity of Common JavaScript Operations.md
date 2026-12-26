---
Date: "2026-12-26"
Tags:
  - javascript
  - algorithms
  - big-o
  - performance
  - interview-essential
Linking Notes:
  - "[[JS 10 - Technical Interview Patterns & Polyfills]]"
Reference:
  - "MDN Web Docs"
  - "V8 Engine Internals"
---

## Idea

Knowing the time complexity of built-in JavaScript operations lets you spot hidden $O(n^2)$ bottlenecks instantly during interviews and code reviews.

| Data Structure   | Operation                                    |   Average Time   | Notes                             |
| :--------------- | :------------------------------------------- | :--------------: | :-------------------------------- |
| **Array**        | Access `arr[i]`                              |      $O(1)$      | Direct index lookup               |
| **Array**        | `push()` / `pop()`                           | $O(1)$ amortized | End of array only                 |
| **Array**        | `shift()` / `unshift()` / `splice()`         |    **$O(n)$**    | Shifts all subsequent indices!    |
| **Array**        | `includes()` / `indexOf()` / `find()`        |    **$O(n)$**    | Linear scan                       |
| **Array**        | `sort()` / `toSorted()`                      |  $O(n \log n)$   | Stable TimSort in V8              |
| **Array**        | `slice()` / `concat()` / `[...arr]`          |      $O(n)$      | Allocates and copies all elements |
| **Object / Map** | `get` / `set` / `delete` / `has`             |    **$O(1)$**    | Hash table lookup                 |
| **Object**       | `Object.keys()` / `.values()` / `.entries()` |      $O(n)$      | Builds new array of all keys      |
| **Set**          | `add()` / `has()` / `delete()`               |    **$O(1)$**    | Hash-based membership             |
| **String**       | `str[i]` / `str.length`                      |      $O(1)$      | Direct UTF-16 index               |
| **String**       | `slice()` / `includes()` / `split()`         |      $O(n)$      | Scans or copies string            |

### Syntax & Clean Example

```js
// HIDDEN O(n^2) BOTTLENECK: array.includes() inside a filter loop!
// const common = listA.filter((x) => listB.includes(x));

// OPTIMIZED O(n + m): convert listB to a Set once for O(1) lookups!
function intersectFast(listA, listB) {
  const lookup = new Set(listB); // O(m)
  return listA.filter((item) => lookup.has(item)); // O(n * 1)
}
```

### Common Pitfalls & Interview Traps

- **Using `arr.shift()` as a Queue in BFS:** In interviews, `while (queue.length) { const cur = queue.shift(); }` makes BFS $O(V^2)$ instead of $O(V + E)$! Use a head index pointer (`let head = 0; const cur = queue[head++];`) for true $O(1)$ dequeue!
- **Calling `Object.keys(obj).length` inside a loop:** That's $O(n)$ on every iteration. Use `map.size` ($O(1)$) instead.

### Interview Quick-Check

> **Q:** How do you implement an $O(1)$ queue in JavaScript for BFS without importing a library?
> **A:** Push to the end of an array (`queue.push(x)`) and advance a numeric `head` index (`queue[head++]`) instead of calling `queue.shift()`.

## Related Ideas

- [[Map vs Object and Set vs Array]] — Turning $O(n^2)$ array lookups into $O(n)$ with `Map`/`Set`
- [[Array Searching, Sorting, and Immutability Methods]] — Complexity of sorting and copying methods
- [[Coding Challenge - Flatten Nested Arrays and Objects]] — Practical example of avoiding `shift()`

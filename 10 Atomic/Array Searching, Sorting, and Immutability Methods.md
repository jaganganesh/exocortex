---
Date: "2026-12-26"
Tags:
  - javascript
  - arrays
  - es2023
  - sorting
Linking Notes:
  - "[[JS 05 - Arrays, Collections & Iteration]]"
Reference:
  - "MDN Web Docs — Array.prototype.toSorted & Copying Methods"
---

## Idea

Knowing which Array methods **mutate in-place** vs **return a new copy** prevents one of the most common sources of bugs in JS and React.

| Task              | Mutating (Modifies Original!)  | Non-Mutating (ES2023+ Safe Copy)      |
| :---------------- | :----------------------------- | :------------------------------------ |
| **Sort**          | `arr.sort(cmp)`                | **`arr.toSorted(cmp)`**               |
| **Reverse**       | `arr.reverse()`                | **`arr.toReversed()`**                |
| **Splice**        | `arr.splice(i, del, ...items)` | **`arr.toSpliced(i, del, ...items)`** |
| **Replace index** | `arr[i] = val`                 | **`arr.with(i, val)`**                |

### Syntax & Clean Example

```js
const nums = [10, 2, 30, 5];

// CRITICAL: Default .sort() converts numbers to STRINGS -> [10, 2, 30, 5]!
// Always pass a numeric comparator, and prefer non-mutating toSorted()
const ascending = nums.toSorted((a, b) => a - b); // [2, 5, 10, 30]
console.log(nums); // [10, 2, 30, 5] (original untouched)

// Locale-aware string sorting
const names = ["zara", "Álvaro", "bob"];
const sortedNames = names.toSorted((a, b) => a.localeCompare(b));

// Searching & short-circuiting predicates
const users = [
  { id: 1, active: true },
  { id: 2, active: false },
];
const firstInactive = users.find((u) => !u.active); // { id: 2, active: false }
const hasInactive = users.some((u) => !u.active); // true (stops at first match)
const allActive = users.every((u) => u.active); // false (stops at first mismatch)
const lastItem = users.at(-1); // ES2022 negative indexing!
```

### Under the Hood / How It Works

- **Guaranteed Stable Sort (ES2019+):** `sort()` and `toSorted()` are guaranteed stable (equal elements preserve their original relative order), typically implemented using TimSort ($O(n \log n)$).
- **`includes()` vs `indexOf()`:** `includes()` uses `SameValueZero`, so `[NaN].includes(NaN)` is `true`, whereas `[NaN].indexOf(NaN)` returns `-1`.

### Common Pitfalls & Interview Traps

- **Calling `nums.sort()` with no comparator:** Sorts lexicographically (`[1, 10, 2, 20]`).
- **`slice()` vs `splice()`:** `slice(start, end)` is **non-mutating** (returns a shallow copy). `splice()` **mutates** the original array.

### Interview Quick-Check

> **Q:** Why does `[10, 2, 1].sort()` return `[1, 10, 2]`?
> **A:** Without a comparator function, `Array.prototype.sort()` converts elements to strings and compares UTF-16 code units (`"10"` comes before `"2"`). Always pass `(a, b) => a - b` for numeric sorting.

## Related Ideas

- [[Array Transformation - map, filter, and reduce]] — Core transformation methods
- [[Big-O Complexity of Common JavaScript Operations]] — Time complexity of `push`, `shift`, `splice`, and `sort`
- [[Pure Functions, Immutability, and Side Effects]] — Why ES2023 non-mutating array methods matter for state management

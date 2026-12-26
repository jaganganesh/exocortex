---
Date: "2026-12-26"
Tags:
  - javascript
  - regex
  - strings
  - patterns
Linking Notes:
  - "[[JS 09 - Functional Patterns, Memory & Performance]]"
Reference:
  - "MDN Web Docs — Regular Expressions"
---

## Idea

Regular Expressions match, extract, and transform text patterns. Keep regexes **readable, anchored, and safe from ReDoS** (catastrophic backtracking).

**Core Cheat Sheet:**

- Character classes: `\d` (digit), `\w` (word char), `\s` (whitespace), `.` (any except newline)
- Quantifiers: `*` (0+), `+` (1+), `?` (0 or 1), `{n,m}` (range), add `?` for lazy (`+?`)
- Anchors: `^` (start), `$` (end), `\b` (word boundary)
- Flags: `g` (global), `i` (case-insensitive), `m` (multiline), `u` (Unicode), `s` (dotAll)

### Syntax & Clean Example

```js
// 1. Named capture groups (ES2018) — self-documenting and maintainable!
const LOG_PATTERN =
  /^\[(?<level>INFO|WARN|ERROR)\]\s+(?<date>\d{4}-\d{2}-\d{2}):\s+(?<msg>.+)$/;
const match = "[ERROR] 2026-12-26: Disk full".match(LOG_PATTERN);

if (match?.groups) {
  const { level, date, msg } = match.groups;
  console.log(level, date, msg); // "ERROR", "2026-12-26", "Disk full"
}

// 2. matchAll() for iterating all global matches cleanly (no stateful while-exec bug!)
const hashtags = [..."Learning #js and #webdev today!".matchAll(/#(\w+)/g)].map(
  (m) => m[1],
);
console.log(hashtags); // ["js", "webdev"]
```

### Under the Hood / How It Works

- **Stateful `lastIndex` trap:** A RegExp with the `/g` or `/y` flag mutates `regex.lastIndex` on every `.test()` or `.exec()` call!
  ```js
  const re = /abc/g;
  re.test("abc"); // true  (lastIndex becomes 3)
  re.test("abc"); // FALSE! (starts searching at index 3!)
  ```
  **Fix:** Never use the `g` flag with `.test()` unless you intentionally want stateful iteration.

### Common Pitfalls & Interview Traps

- **Catastrophic Backtracking (ReDoS):** Nested quantifiers like `/(a+)+$/` freeze the JS thread in exponential time on non-matching input! Keep quantifiers flat and bounded.
- **Escaping dynamic user input:** Never pass raw user strings into `new RegExp(userInput)` without escaping special regex metacharacters (`RegExp.escape()` or manual escaping).

### Interview Quick-Check

> **Q:** Why can calling `const re = /foo/g; re.test("foo"); re.test("foo");` return `true` then `false`?
> **A:** The `g` flag makes the RegExp stateful via `re.lastIndex`. The first call advances `lastIndex` to `3`, so the second call starts searching at index `3` and fails (resetting `lastIndex` back to `0`).

## Related Ideas

- [[Strings, Template Literals, and Unicode]] — When simple string methods (`includes`, `startsWith`) beat regex
- [[JSON Serialization, Revivers, and Pitfalls]] — Using regex in a `JSON.parse` reviver for ISO dates

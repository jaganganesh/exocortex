---
Date: "2026-12-26"
Tags:
  - typescript
  - interviews
  - gotchas
  - interview-essential
Linking Notes:
  - "[[TS 10 - Patterns, Performance & Interview Challenges]]"
Reference:
  - "Effective TypeScript"
  - "TypeScript Handbook"
---

## Idea

Rapid-fire 8 gotchas:

1. `Object.keys(obj)` returns `string[]` (structural typing allows extra keys).
2. `{}` means **any non-nullish value** (use `Record<PropertyKey, never>` for an empty object).
3. `any` disables checks; `unknown` requires narrowing; `never` is the empty set.
4. `{ x: string } & { x: number }` compiles with `x: never` (`interface extends` errors).
5. `enum` breaks `--erasableSyntaxOnly` (prefer `as const` objects).
6. Contextual `() => void` allows returning non-void values.
7. Built-in `Omit<T, K>` allows typos in `K` (`K extends keyof any`).
8. `T extends never ? true : false` returns `never` for `never` (wrap in `[T] extends [never]`).

### Syntax & Clean Example

```ts
type EmptyObject = Record<PropertyKey, never>;
type JsonRecord = Record<string, unknown>;
```

## Related Ideas

- [[Why TypeScript and Structural Typing]] — `Object.keys()` gotcha
- [[Special Types - any, unknown, never, and void]] — `any` vs `unknown` vs `never`

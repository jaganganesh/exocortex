---
Date: "2026-12-26"
Tags:
  - typescript
  - types
  - any
  - unknown
  - never
  - interview-essential
Linking Notes:
  - "[[TS 01 - Foundations, Compiler & Setup]]"
Reference:
  - "TypeScript Handbook"
  - "Effective TypeScript"
---

## Idea

| Type          | Meaning                | Assignable FROM anything? | Assignable TO anything? | When to Use                               |
| :------------ | :--------------------- | :-----------------------: | :---------------------: | :---------------------------------------- |
| **`unknown`** | Safe top type          |            Yes            |  **No** (must narrow!)  | External data, `catch (err)`, JSON        |
| **`any`**     | Disables checking      |            Yes            |  **Yes** (contagious!)  | Avoid; temporary migration only           |
| **`never`**   | Empty set (impossible) |          **No**           |           Yes           | Throwing functions, exhaustiveness checks |
| **`void`**    | Return value ignored   |            N/A            |           N/A           | Side-effect functions & callbacks         |

### Syntax & Clean Example

```ts
function parseMessage(input: unknown): string {
  if (typeof input === "string") return input.trim();
  if (input instanceof Error) return input.message;
  return String(input);
}

function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(value)}`);
}
```

### Interview Quick-Check

> **Q:** What is the exact difference between `any` and `unknown`?
> **A:** Both accept any value, but `any` disables type checking completely whereas `unknown` requires narrowing before performing any operation.

## Related Ideas

- [[Discriminated Unions and Exhaustiveness Checking]] — Using `never` for exhaustive switches
- [[Contextual Typing, this Parameters, and void Return Semantics]] — `() => void` callback rules

---
Date: "2026-12-26"
Tags:
  - typescript
  - narrowing
  - discriminated-unions
  - interview-essential
Linking Notes:
  - "[[TS 03 - Type Narrowing & Control Flow Analysis]]"
Reference:
  - "TypeScript Handbook — Narrowing"
  - "Effective TypeScript — Item 28"
---

## Idea

A **Discriminated Union** shares a common literal discriminant property (`status`, `kind`, `type`). Pairing it with `assertNever(state)` guarantees compile-time exhaustiveness whenever new variants are added.

### Syntax & Clean Example

```ts
type NetworkState =
  | { status: "idle" }
  | { status: "loading"; startedAt: number }
  | { status: "success"; data: readonly string[] }
  | { status: "error"; message: string };

function assertNever(x: never): never {
  throw new Error(`Unhandled variant: ${JSON.stringify(x)}`);
}

function renderStatus(state: NetworkState): string {
  switch (state.status) {
    case "idle":
      return "Ready";
    case "loading":
      return `Loading since ${state.startedAt}`;
    case "success":
      return `Loaded ${state.data.length} items`;
    case "error":
      return `Failed: ${state.message}`;
    default:
      return assertNever(state);
  }
}
```

### Interview Quick-Check

> **Q:** How does `assertNever(state)` in a `default` branch catch missing cases at compile time?
> **A:** When all variants are handled, `state` narrows to `never`. If a new variant is added and unhandled, `state` is not `never`, triggering a compile error.

## Related Ideas

- [[Special Types - any, unknown, never, and void]] — How `never` works
- [[Result Pattern and Type-Safe Error Handling]] — Discriminated unions for errors

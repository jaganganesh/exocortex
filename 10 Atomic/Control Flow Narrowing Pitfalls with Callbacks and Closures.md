---
Date: "2026-12-26"
Tags:
  - typescript
  - narrowing
  - closures
  - gotchas
Linking Notes:
  - "[[TS 03 - Type Narrowing & Control Flow Analysis]]"
Reference:
  - "TypeScript 5.4 Release Notes"
---

## Idea

Mutable object properties (`session.user`) lose their narrowing inside asynchronous callbacks because TypeScript cannot prove the property won't mutate before the callback runs. Capture it in a local `const`.

### Syntax & Clean Example

```ts
interface Session {
  user?: { name: string };
}

function scheduleGreeting(session: Session): void {
  if (!session.user) return;
  const user = session.user; // Narrowed permanently
  setTimeout(() => console.log(user.name), 100);
}
```

### Interview Quick-Check

> **Q:** Why does `if (obj.user) setTimeout(() => console.log(obj.user.name), 0)` error, and what's the cleanest fix?
> **A:** `obj.user` could be reassigned before `setTimeout` runs. Assign `const user = obj.user` before the callback.

## Related Ideas

- [[Truthiness, Equality, and Non-Null Assertions]] — Narrowing without `!`

---
Date: "2026-12-26"
Tags:
  - typescript
  - patterns
  - generics
  - design-patterns
  - interview-essential
Linking Notes:
  - "[[TS 10 - Patterns, Performance & Interview Challenges]]"
Reference:
  - "Total TypeScript"
---

## Idea

Map event names to argument tuples (`TEvents[K]`) so `.on()` and `.emit()` enforce exact event names and payload types.

### Syntax & Clean Example

```ts
class TypedEmitter<TEvents extends Record<string, unknown[]>> {
  #listeners = new Map<keyof TEvents, Set<(...args: any[]) => void>>();

  on<K extends keyof TEvents>(
    event: K,
    fn: (...args: TEvents[K]) => void,
  ): () => void {
    const set = this.#listeners.get(event) ?? new Set();
    this.#listeners.set(event, set);
    set.add(fn);
    return () => set.delete(fn);
  }

  emit<K extends keyof TEvents>(event: K, ...args: TEvents[K]): void {
    for (const fn of [...(this.#listeners.get(event) ?? [])]) fn(...args);
  }
}
```

### Interview Quick-Check

> **Q:** Why map event names to tuple types `[userId: string, ts: Date]`?
> **A:** Tuple payloads cleanly support 0, 1, or multiple typed arguments via `...args: TEvents[K]`.

## Related Ideas

- [[Generic Constraints (extends) and keyof]] — `K extends keyof TEvents`

---
Date: "2026-12-26"
Tags:
  - typescript
  - classes
  - generics
Linking Notes:
  - "[[TS 05 - Classes, OOP & Access Control]]"
Reference:
  - "TypeScript Handbook — Generic Classes"
---

## Idea

Instance members can use class type parameters `<T>`, while `static` members cannot (they must declare their own `<U>`).

### Syntax & Clean Example

```ts
class Stack<T> {
  #items: T[] = [];
  push(item: T): void {
    this.#items.push(item);
  }
  pop(): T | undefined {
    return this.#items.pop();
  }
  static from<U>(iterable: Iterable<U>): Stack<U> {
    const s = new Stack<U>();
    for (const item of iterable) s.push(item);
    return s;
  }
}
```

### Interview Quick-Check

> **Q:** Why can't a `static` property reference the class's type parameter `T`?
> **A:** There is only one shared constructor object at runtime across `Stack<number>` and `Stack<string>`.

## Related Ideas

- [[Generic Functions, Interfaces, and Type Parameters]] — Core generics
- [[Type-Safe Event Emitter and Builder Pattern]] — Real-world generic class patterns

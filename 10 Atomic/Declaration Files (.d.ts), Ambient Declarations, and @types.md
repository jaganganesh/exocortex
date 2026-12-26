---
Date: "2026-12-26"
Tags:
  - typescript
  - declarations
  - d-ts
  - ecosystem
Linking Notes:
  - "[[TS 09 - Modules, Declaration Files & Ecosystem]]"
Reference:
  - "TypeScript Handbook — Type Declarations"
---

## Idea

`.d.ts` files hold pure type declarations for JS libraries, non-JS assets (`.svg`, `.css`), and globals. Include `export {};` when using `declare global` so the file is treated as a module.

### Syntax & Clean Example

```ts
declare module "*.svg" {
  const src: string;
  export default src;
}
```

```ts
export {};

declare global {
  interface Window {
    __APP_VERSION__?: string;
  }
}
```

### Interview Quick-Check

> **Q:** Why add `export {};` to a `.d.ts` file containing `declare global`?
> **A:** `declare global` is only legal inside a module file; `export {};` marks the file as a module with zero runtime exports.

## Related Ideas

- [[Declaration Merging and Module Augmentation]] — Extending existing library types

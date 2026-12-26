---
Date: "2026-12-26"
Tags:
  - typescript
  - declaration-merging
  - augmentation
  - advanced
Linking Notes:
  - "[[TS 09 - Modules, Declaration Files & Ecosystem]]"
Reference:
  - "TypeScript Handbook — Declaration Merging"
---

## Idea

Module Augmentation safely extends third-party interfaces (like Express `Request.user` or Vite `ImportMetaEnv`) without forking the package.

### Syntax & Clean Example

```ts
export {};

declare module "vite" {
  interface ImportMetaEnv {
    readonly VITE_API_URL: string;
  }
}
```

### Interview Quick-Check

> **Q:** Why do plugin-extensible libraries expose `interface` instead of `type`?
> **A:** Only `interface` supports Declaration Merging / Module Augmentation.

## Related Ideas

- [[type vs interface - When to Use Each]] — Interface merging vs closed type aliases

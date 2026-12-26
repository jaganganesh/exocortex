---
Date: "2026-12-26"
Tags:
  - typescript
  - tsconfig
  - compiler
  - setup
Linking Notes:
  - "[[TS 01 - Foundations, Compiler & Setup]]"
Reference:
  - "TypeScript TSConfig Reference"
  - "Total TypeScript"
---

## Idea

`tsconfig.json` controls how `tsc` type-checks and emits JavaScript. Always enable **`"strict": true`** from day one.

### Recommended Modern `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

### Key Flags Explained

- **`"strict": true`:** Enables `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, and `useUnknownInCatchVariables`.
- **`"noUncheckedIndexedAccess": true`:** Makes `arr[0]` and `dict[key]` return `T | undefined`, preventing out-of-bounds runtime crashes.
- **`"noEmit": true`:** Use when Vite/esbuild/SWC bundles code and `tsc --noEmit` runs strictly for type-checking.
- **`"skipLibCheck": true`:** Skips re-checking third-party `.d.ts` files in `node_modules`.

### Interview Quick-Check

> **Q:** What does `noUncheckedIndexedAccess: true` change when you read `const first = items[0]`?
> **A:** It types `first` as `Item | undefined` instead of `Item`, forcing a check before use.

## Related Ideas

- [[ESM, moduleResolution (bundler vs nodenext), and verbatimModuleSyntax]] — Choosing `bundler` vs `nodenext`
- [[TypeScript Compiler Performance and Project References]] — Scaling `tsconfig.json` in monorepos
- [[Type Annotations, Type Inference, and Strict Mode]] — How strict mode shapes daily code

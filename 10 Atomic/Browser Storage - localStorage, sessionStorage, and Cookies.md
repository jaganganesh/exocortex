---
Date: "2026-12-26"
Tags:
  - javascript
  - browser
  - storage
  - security
Linking Notes:
  - "[[JS 08 - Browser DOM, Events & Web APIs]]"
Reference:
  - "MDN Web Docs — Web Storage API & HTTP Cookies"
---

## Idea

Choosing the right client-side storage depends on **lifetime**, **size**, **server visibility**, and **security**:

| Feature                    | `localStorage`                        | `sessionStorage`            | Cookies                                      |
| :------------------------- | :------------------------------------ | :-------------------------- | :------------------------------------------- |
| **Capacity**               | ~5–10 MB                              | ~5–10 MB                    | ~4 KB per cookie                             |
| **Lifetime**               | Persists until cleared                | Cleared when **tab closes** | Configurable (`Max-Age`/`Expires`)           |
| **Scope**                  | Shared across all tabs of same origin | Single tab only             | Shared across origin + sent to server        |
| **Sent on HTTP requests?** | No                                    | No                          | **Yes (every matching request!)**            |
| **XSS Protection**         | Vulnerable (readable by JS)           | Vulnerable                  | **`HttpOnly` cookies cannot be read by JS!** |

### Syntax & Clean Example

```js
// Safe JSON wrapper for localStorage (handles QuotaExceededError & invalid JSON)
const storage = {
  get(key, fallback = null) {
    try {
      const raw = localStorage.getItem(key);
      return raw === null ? fallback : JSON.parse(raw);
    } catch {
      return fallback;
    }
  },
  set(key, value) {
    try {
      localStorage.setItem(key, JSON.stringify(value));
      return true;
    } catch {
      // Fails in private mode quotas or when storage is full
      return false;
    }
  },
  remove(key) {
    localStorage.removeItem(key);
  },
};
```

### Under the Hood / How It Works

- **Synchronous API:** `localStorage` and `sessionStorage` are **synchronous** and block the main thread. For large datasets, binary blobs, or offline apps, use asynchronous **IndexedDB**.
- **Security rule for auth tokens:** Never store sensitive session JWTs in `localStorage` if XSS is a risk — prefer **`HttpOnly; Secure; SameSite=Lax`** cookies set by the server.

### Common Pitfalls & Interview Traps

- **Strings only:** `localStorage.setItem("flag", false)` stores `"false"`, and `Boolean(localStorage.getItem("flag"))` is **`true`**! Always `JSON.stringify` / `JSON.parse`.

### Interview Quick-Check

> **Q:** Why should authentication tokens generally be stored in `HttpOnly` cookies rather than `localStorage`?
> **A:** Any JavaScript running on the page (including an injected XSS script) can read `localStorage`. `HttpOnly` cookies are inaccessible to `document.cookie` / JavaScript and are sent automatically by the browser with `Secure` and `SameSite` protections.

## Related Ideas

- [[JSON Serialization, Revivers, and Pitfalls]] — Safely serializing data for Web Storage
- [[DOM Selection, Traversal, and Safe Manipulation]] — Preventing XSS so client storage stays safe

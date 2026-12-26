---
Date: "2026-12-26"
Tags:
  - javascript
  - closures
  - functions
  - interview-essential
Linking Notes:
  - "[[JS 03 - Functions, Scope & Closures]]"
Reference:
  - "You Don't Know JS Yet: Scope & Closures"
  - "MDN Web Docs — Closures"
---

## Idea

A **closure** is a function bundled together with a live reference to its surrounding **lexical environment**. It allows an inner function to remember and access variables from its outer function _even after the outer function has finished executing_.

### Syntax & Clean Example

```js
// Practical Use 1: Private state / encapsulation (no external mutation)
function createBankAccount(initialBalance = 0) {
  let balance = initialBalance; // Private via closure

  return {
    deposit(amount) {
      if (amount <= 0) throw new RangeError("Deposit must be positive");
      balance += amount;
      return balance;
    },
    withdraw(amount) {
      if (amount <= 0 || amount > balance) {
        throw new RangeError("Invalid withdrawal amount");
      }
      balance -= amount;
      return balance;
    },
    getBalance() {
      return balance;
    },
  };
}

const account = createBankAccount(100);
account.deposit(50);
console.log(account.getBalance()); // 150
console.log(account.balance); // undefined (truly private)
```

### Under the Hood / How It Works

- **Live bindings, not snapshots:** A closure captures the _variable binding itself_, not a frozen copy of its value at creation time. If the variable updates, the closure sees the updated value.
- **Memory retention:** Variables captured by an active closure remain on the heap (exempt from garbage collection) as long as the inner function is reachable. Modern engines (like V8) optimize this by only retaining variables that are _actually referenced_ by inner functions.

### Common Pitfalls & Interview Traps

- **Classic `var` loop trap:**
  ```js
  // Prints 0, 1, 2 because `let` creates a fresh binding per iteration
  for (let i = 0; i < 3; i += 1) {
    setTimeout(() => console.log(i), 10);
  }
  ```
- **Stale closures (common in React):** Capturing an old primitive state value inside an effect or timer that doesn't re-subscribe.
- **Unintentional memory leaks:** Retaining a giant object in a closure attached to a long-lived DOM event listener.

### Interview Quick-Check

> **Q:** Does a closure capture a variable's value at the moment the closure is created, or a live reference to the variable?
> **A:** A live reference to the variable binding. That's why mutating the outer variable is visible inside the closure, and why `var` in a `for` loop shares a single binding across all callbacks.

## Related Ideas

- [[Lexical Scope and the Scope Chain]] — The mechanism that makes closures possible
- [[Debounce vs Throttle]] — Two of the most common real-world closure patterns
- [[Memoization and Caching Strategies]] — Uses closures to hold a private cache
- [[Currying, Partial Application, and Function Composition]] — Uses closures to remember pre-filled arguments
- [[Garbage Collection and Common Memory Leaks]] — How long-lived closures can retain memory

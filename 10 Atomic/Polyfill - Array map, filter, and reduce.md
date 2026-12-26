---
Date: "2026-12-26"
Tags:
  - javascript
  - polyfills
  - arrays
  - interview-essential
Linking Notes:
  - "[[JS 10 - Technical Interview Patterns & Polyfills]]"
Reference:
  - "ECMAScript Array.prototype Specification"
  - "GreatFrontEnd Interview Guide"
---

## Idea

Writing clean polyfills for `map`, `filter`, and `reduce` tests your understanding of callbacks, `thisArg`, sparse arrays (`i in this`), and edge cases like empty arrays in `reduce`.

### Syntax & Clean Example

```js
// 1. myMap — preserves length, skips sparse holes, supports thisArg
function myMap(arr, callback, thisArg) {
  if (typeof callback !== "function") {
    throw new TypeError(`${callback} is not a function`);
  }
  const len = arr.length;
  const result = new Array(len);
  for (let i = 0; i < len; i += 1) {
    if (i in arr) {
      result[i] = callback.call(thisArg, arr[i], i, arr);
    }
  }
  return result;
}

// 2. myFilter — collects elements where predicate is truthy
function myFilter(arr, predicate, thisArg) {
  if (typeof predicate !== "function") {
    throw new TypeError(`${predicate} is not a function`);
  }
  const result = [];
  for (let i = 0; i < arr.length; i += 1) {
    if (i in arr && predicate.call(thisArg, arr[i], i, arr)) {
      result.push(arr[i]);
    }
  }
  return result;
}

// 3. myReduce — handles optional initialValue & sparse arrays accurately!
function myReduce(arr, callback, initialValue) {
  if (typeof callback !== "function") {
    throw new TypeError(`${callback} is not a function`);
  }
  const hasInitial = arguments.length >= 3;
  let accumulator = initialValue;
  let startIndex = 0;

  if (!hasInitial) {
    // Find first non-sparse element
    while (startIndex < arr.length && !(startIndex in arr)) {
      startIndex += 1;
    }
    if (startIndex >= arr.length) {
      throw new TypeError("Reduce of empty array with no initial value");
    }
    accumulator = arr[startIndex];
    startIndex += 1;
  }

  for (let i = startIndex; i < arr.length; i += 1) {
    if (i in arr) {
      accumulator = callback(accumulator, arr[i], i, arr);
    }
  }
  return accumulator;
}
```

### Under the Hood / How It Works

- **Why `arguments.length >= 3` instead of `initialValue !== undefined`?** Because a caller might intentionally pass `undefined` as the `initialValue` (`myReduce([1, 2], fn, undefined)`) — checking `arguments.length` distinguishes "omitted" from "explicitly `undefined`"!
- **Why `i in arr`?** Correctly skips empty slots in sparse arrays (`[1, , 3]`), matching the ECMAScript spec.

### Interview Quick-Check

> **Q:** Why do we write `const len = arr.length` before looping in `myMap`?
> **A:** Per the ECMAScript spec, if the callback pushes new elements onto `arr` during iteration, `map` only visits elements up to the original `length` captured at the start.

## Related Ideas

- [[Array Transformation - map, filter, and reduce]] — Conceptual overview of the built-in methods
- [[Explicit Binding - call, apply, and bind]] — Using `.call(thisArg, ...)` inside polyfills

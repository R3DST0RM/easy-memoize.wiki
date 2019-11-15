# `easy-memoize` Documentation

## API

### `easyMemo<T = unknown>(memoFn: (...args: any[]) => T, deps: any[])`

This method is the main memoization function, it's parameters are a function which needs to be memoized and it's corresponding "dependencies".
Based on it's dependencies, the cache key will be different.

E.g.:

```typescript
import easyMemo from "easy-memoize";

const fnToMemoize = (a, b) => a * b;
const memoizedFn = easyMemo(fnToMemoize, []) // as there are no dependencies

memoizedFn(1, 2); // returns 2 and was calculated once
memoizedFn(1, 2); // returns 2 and was retrieved from cache
```
Let's assume, that there is a value in your application, that will change over time (or similar). And your function depends on it. E.g.

```typescript
import easyMemo from "easy-memoize";

const c = /* some value that can change like React props. (In this case a numeric value) */
const fnToMemoize = (a, b) => (a * b) + c;
const memoizedFn = easyMemo(fnToMemoize, [c]); // c is our dependency, if c changes, the return value of our function will differ and therefore needs to be recalculated.
```

You might ask yourself, isn't the whole memoization then obsolete? No, easyMemo will cache dependencies and if at some point `c` will take on a value that is already cached, the memoization function will return the cached value instead.

**Hint: Keep in mind, that this approach will respect the cache depth which can be set separately**

### Clearing cache manually

It's possible to clear all cached values manually. By calling the `clear` function.

```typescript
import { clear } from "easy-memoize";

/* Do some stuff */

// clear the cache manually - which can result in bad performance until cache is rebuilt
clear();
```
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
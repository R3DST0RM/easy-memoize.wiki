In order to prevent expensive and useless rerenders, `easy-memoize` can save your desired values and only calculate a new result if really needed.

```typescript
// BAD!
const mapStateToProps = (state, ownProps) => {
  propsToMemoize: {
    prop1: false,
    prop2: state.shouldBeTrue,
    variant: "inline",
    // etc. you get the idea ...
  },
}

// GOOD!
// Updates only if shouldBeTrue is changed, otherwise the result is known and the SAME object get's returned everytime
// prevReturn === newReturn -> would return true!
const mapStateToProps = ({ shouldBeTrue }, ownProps) => {
  propsToMemoize: easyMemoize(() => {
    prop1: false,
    prop2: shouldBeTrue,
    variant: "inline",
    // etc. you get the idea ...
  }, [shouldBeTrue])(),
}
```
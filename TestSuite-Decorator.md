When a class is annotated with  `@TestSuite`, the tests in that class will be added to the test runner provided with the current JUTA implementation.

## Test suite description

```javascript
@TestSuite({
  description: "My test suite description"
})
export class MyClassToTest() {}
```

## Ignoring a test suite

If for some reason, you just want a test suite to be ignored, you temporarily disable it.

To ignore a test in the JUTA specification, you just set the `disabled` property of the `@TestSuite` decorator to `true`:

```javascript
@TestSuite({
  description: "My test suite description (currently disabled)",
  disabled: true
})
export class MyClassToTest() {}
```
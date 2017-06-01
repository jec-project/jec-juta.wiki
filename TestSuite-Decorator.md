When a class is annotated with  `@TestSuite`, the tests in that class will be added to the test runner provided with the current JUTA implementation.

## Test suite description

The JUTA specification indicates that you must provide the description of a test suite.
You describe a test suite by using the `description` property of the `TestSuiteParams` interface:

```javascript
@TestSuite({
  description: "My test suite description"
})
export class MyClassToTest() {}
```

## Ignoring a test suite

If for some reason, you just want a test suite to be ignored, you temporarily disable it.

To ignore a test suite in the JUTA specification, you just set the optional `disabled` property of the `TestSuiteParams` interface to `true`:

```javascript
@TestSuite({
  description: "Test is ignored as a demonstration",
  disabled: true
})
export class MyClassToTest() {}
```
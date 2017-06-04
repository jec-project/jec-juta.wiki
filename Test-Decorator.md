When a public void method is annotated with `@Test`, it can be run as a test case.

## Test suite description

The JUTA specification indicates that you must provide the description of a test case. You describe a test case by using the `description` property of the `TestParams` interface:

```javascript
@TestSuite({
  description: "My test suite description"
})
export class MyClassToTest() {

  @Test({
    description: "Test is ignored as a demonstration"
  })
  public myTestMethod():void {}
}
```

## Ignoring a test case

If for some reason, you just want a test case to be ignored, you temporarily disable it.

To ignore a test case in the JUTA specification, you just set the optional `disabled` property of the `TestParams` interface to `true`:

```javascript
  @Test({
    description: "My test case description",
    disabled: true
  })
  public myTestMethod():void {}
}
```

## Test execution order

By setting the [`testOrder`](./TestSuite-Decorator#test-execution-order) property of the `TestSuiteParams` interface, you can specify the execution order of test method invocations. 


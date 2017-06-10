When a public void method is annotated with `@Test`, it can be run as a test case.

## Test description

The JUTA specification indicates that you must provide the description of a test case. You describe a test case by using the `description` property of the `TestParams` interface:

```javascript
@Test({
  description: "Test is ignored as a demonstration"
})
public myTestMethod():void {}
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
```

## Test execution order

By setting the [`testOrder`](./TestSuite-Decorator#test-execution-order) property of the `TestSuiteParams` interface, you can specify the execution order of test method invocations whithin a test suite.

Moreover, by setting the `testOrder` property to `TestSorters.ORDER_ASCENDING`, or `TestSorters.ORDER_DESCENDING`, you can specify the execution order for each test. Thus, the `order` optional property of the `TestParams` interface defines the execution order of a test method invocations in the test suite:

```javascript
@Test({
  description: "This test case will be executed in third position",
  order: 3
})
public myThirdTestMethod():void {}

@Test({
  description: "This test case will be executed in first position",
  order: 1
})
public myFirstTestMethod():void {}

@Test({
  description: "This test case will be executed in second position",
  order: 2
})
public mySecondTestMethod():void {}
```

## Asynchronous testing

### `@Async` decorator

You can easily test asynchronous code by using the `@Async` decorator, associated with a callback method. Once the test is complete, you just invoke the callback method.

```javascript
@Test({
  description: "My asynchronous test case description"
})
public myTestMethod(@Async done:Function):void {
  db.findUser(10, (result:User)=> {
    expect(user.name).to.equal("DOE");
    done();
  });
}
```

### Timeout parameter on `@Test` decorator

Asynchronous test can be automatically failed when they take too long to complete, depending on each JUTA implementation.
JUTA allows you optionally specify timeout in milliseconds to cause a test method to fail if it takes longer than that number of milliseconds. Thus, you can extend the amount of time to deal with asynchronous tests unpredictable durations.

```javascript
@Test({
  description: "My long test case description",
  timeout: 6000
})
public myTestMethod(@Async done:Function):void {
  db.findUser(10, (result:User)=> {
    expect(user.name).to.equal("DOE");
    done();
  });
}
```



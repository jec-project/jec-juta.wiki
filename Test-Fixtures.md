> A software test fixture sets up the system for the testing process by providing it with all the necessary code to initialize it, thereby satisfying whatever preconditions there may be. [_[Wikipedia]_](https://en.wikipedia.org/wiki/Test_fixture)

JUTA provides decorators so that test classes can have fixture to setup you test environments.
There are four fixture annotations:
* [`@BeforeClass`](#beforeclass-decorator)
* [`@AfterClass`](#afterclass-decorator)
* [`@Before`](#before-decorator)
* [`@After`](#after-decorator)

## `@BeforeClass` decorator

The `@BeforeClass` decorator allows to invoke a method before running all `@Test` methods of a test class. You typically use this decorator to initialize behaviour of components shared by test methods, such as connection to a data base, etc..

```javascript
@TestSuite({
  description: "My test suite"
})
export class MyClassTest {
  
  @BeforeClass({
    description: "should be run before 'methodToTest'"
  })
  public initTest():void {}

  @Test({
    description: "should be run after 'initTest'"
  })
  public methodToTest():void {}
}
```

## `@AfterClass` decorator

The `@AfterClass` decorator allows to invoke a method after all the `@Test` methods of a test class have been run. You typically use this decorator to reset behaviour of components shared by test methods, such as closing connection to a data base, etc..

```javascript
@TestSuite({
  description: "My test suite"
})
export class MyClassTest {
  
  @AfterClass({
    description: "should be run after 'methodToTest'"
  })
  public resetTest():void {}

  @Test({
    description: "should be run before 'resetTest'"
  })
  public methodToTest():void {}
}
```

## `@Before` decorator

## `@After` decorator
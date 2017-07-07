## `@Async` decorator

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

The `@Async` decorator can be passed as parameter of methods associated with the following decorators:
- [`@Test`](./Test-Decorator)
- [`@BeforeAll`](./Test-Fixtures#beforeall-decorator)
- [`@BeforeClass`](./Test-Fixtures#beforeclass-decorator)
- [`@Before`](./Test-Fixtures#before-decorator)
- [`@AfterAll`](./Test-Fixtures#afterall-decorator)
- [`@AfterClass`](./Test-Fixtures#afterclass-decorator)
- [`@After`](./Test-Fixtures#after-decorator)

## Timeout parameter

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

The `timeout` parameter can be used with the following decorators:
- [`@Test`](./Test-Decorator)
- [`@BeforeAll`](./Test-Fixtures#beforeall-decorator)
- [`@BeforeClass`](./Test-Fixtures#beforeclass-decorator)
- [`@Before`](./Test-Fixtures#before-decorator)
- [`@AfterAll`](./Test-Fixtures#afterall-decorator)
- [`@AfterClass`](./Test-Fixtures#afterclass-decorator)
- [`@After`](./Test-Fixtures#after-decorator)



Test life cycle conventions help reduce repetition in testing (aka the [DRY principle](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)!). These conventions simplify the setup of tests, and provide some initial data to your test cases.

### Before and BeforeEach

These functions have slightly difference purposes.
- `before` is run once before all the tests in a `describe` block
- `beforeEach` is run before each tests in a `describe` block

For further info on these function, visit [Jest's](https://jestjs.io/docs/en/api) resources.

```js
describe("test block", () => {
    before(() => {    
    });

    beforeEach(() => {   
    });

    it("test1", () => {
    }); 
  });
```

### After and AfterEach

Similar to the before functions, `after` and `afterEach` are run after the tests to help with any 'take down' requirements.

### BeforeAll and AfterAll

`beforeAll` and `afterAll` are run once per class, either before or after all tests are executed.



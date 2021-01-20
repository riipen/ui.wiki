Test life cycle conventions help reduce repetition in testing. These conventions simplify the setup of tests, and provide some initial data to your test cases.

### before() and beforeEach()

These functions have slightly difference purposes.
- before() is run once before all the tests in a describe block
- beforeEach() is run before each tests in a describe block

```
describe("test block", () => {
    before(() => {    
    });

    beforeEach(() => {   
    });

    it("test1", () => {
    }); 
  });
```

### after and afterEach()

Similar to the before functions, after and afterEach are run after the tests to help with any 'take down' requirements.

### beforeAll() and afterAll()

These functions are run once per class, either before or after all tests are executed.



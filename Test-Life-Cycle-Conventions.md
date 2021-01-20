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



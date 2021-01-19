# Writing Unit Tests for Riipen UI

## Unit Test Example

Add example here

## Test Block Layout

Naming conventions are important for how the tests are organized. Below are descriptions of the different test block types:

### describe Blocks

Describe blocks are methods used for grouping any number of tests, which are run via **it** or **test** methods. Tests should be grouped when they are related to a common testing purpose. For example, if 3 **it** tests are done to test the functionality of a mouse click event, then those 3 it methods should be grouped in a describe block. 

The format of a describe block is as follows:

```
describe("name of describe block test", () => {
    it("name of it test", () => {
        test body
    });
     it("name of it test", () => {
        test body
    });
     it("name of it test", () => {
        test body
    });
});
```


### it Blocks

### context Blocks


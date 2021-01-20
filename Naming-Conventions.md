## File names
Name the test file `Component.test.jsx`, which lives in the same folder, right beside the `Component.jsx` file that it is testing.

## Describe
All tests for a single component should live inside a `describe` block, named by the component that it is testing. This can then be broken down into smaller sections. There should be a smaller `describe` section for each prop, event, and any other features.

```js
describe('<Chip>', () => {
    // all tests for the Chip component are in here
    describe('color prop', () => {
        it("sets color class name with a valid color", () => {});

        it('gives an error when given an invalid color', () => {});
    });

    describe('onClick prop', () => {
        it('invokes onClick handler when clicked', () => {});
    });
});
```
### !!! TBD do we want this... [kent](https://kentcdodds.com/blog/avoid-nesting-when-youre-testing) doesnt like this
If there are many tests under a particular scenario, `describe` blocks can also help group them together. A typical name for these `describe` blocks may look like "when there is ..." or "when something is ..." and right after these blocks, there may often be an inverse case "when there is not ..." or "when something is not ..."
```js
describe("when something is ...", () => {});
describe("when something is not ...", () => {});
```

## It
Use third person in the present tense. Each `it` block should address one affect or behaviour under a certain scenario or condition. Name each `it` block by the behaviour that it asserts with a declarative statement.
### `it` blocks should be declarative. 
```js
// Bad example: 
it('should return the summary', () => {});
// Good example:
it('returns the summary', () => {});
```

When two tests are inverses of each other, the naming should reflect that. We want tests to look like:
* Does it work given a good value
* Does it work given a bad value
```js
it("sets color class name with a valid color", () => {});
it("gives an error when given an invalid color", () => {});
```
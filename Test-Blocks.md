**tl;dr**
- describe blocks are used to group tests related to an object/component
- it blocks are used for individual tests
- context blocks are used within describe blocks to group a number of related it blocks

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
Structure `it` blocks by following these conventions: 
1. Test setup all together
2. Test action(s) all together
3. Test assertions all together

```
// bad example
it("sets correct default props", () => {
    const wrapper = mount(<Chip />);
    const defaultProps = new Chip().type.defaultProps;
    defaultProps.classes.push("riipen-chip", "riipen");
    expect(
      wrapper
        .find("Chip")
        .props()
        .classes.sort()
    ).toEqual(defaultProps.classes.sort());

    const component = wrapper.find("Chip").childAt(0);
    expect(component.name()).toEqual("div");
    expect(component.hasClass(defaultProps.color)).toEqual(true);
    expect(component.hasClass("disabled")).toEqual(false);
    expect(component.hasClass("hover")).toEqual(false);
    expect(component.hasClass(defaultProps.size)).toEqual(true);
    expect(component.hasClass(defaultProps.variant)).toEqual(true);
    expect(component.childAt(0).name()).toEqual("span");

    expect(toJson(wrapper)).toMatchSnapshot();
});

// good example
it("sets correct default props", () => {
    const defaultProps = new Chip().type.defaultProps;
    defaultProps.classes.push("riipen-chip", "riipen");

    const wrapper = mount(<Chip />);

    const component = wrapper.find("Chip").childAt(0);
    expect(component.name()).toEqual("div");
    expect(component.hasClass(defaultProps.color)).toEqual(true);
    expect(component.hasClass("disabled")).toEqual(false);
    expect(component.hasClass("hover")).toEqual(false);
    expect(component.hasClass(defaultProps.size)).toEqual(true);
    expect(component.hasClass(defaultProps.variant)).toEqual(true);
    expect(component.childAt(0).name()).toEqual("span");

    expect(toJson(wrapper)).toMatchSnapshot();
});
```

### context Blocks

Context blocks function the same as describe blocks, but they are used for different purposes. Describe indicates what you are testing, whereas context indicates a special set of effects that are being tested. 

Context blocks are used inside of describe blocks to group a particular set of it blocks.

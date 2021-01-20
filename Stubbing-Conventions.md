Stubbing, or stub testing, is used to create a stand-in object of what you are testing. The stub only mocks the behaviour, not the entire object. They are used when you can't or don't want to involve the real data associated with an object.

import Chip from "./Chip"

```
describe("Example describe block", function() {
  beforeAll(function() {
    Chip.stub(ToStubComponent, "default").returns(<div>A stub</div>);
  });

  it("basic React components", function() {
    const { container } = render(<App />);

    expect(container).toHaveTextContent("A stub");
  });
});
```
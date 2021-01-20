Stubbing, or stub testing, is used to create a stand-in object of what you are testing. The stub only mocks the behaviour, not the entire object. 

Common use scenarios:
- avoiding using the real data associated with an object
- forcing a method to throw an error in order to test error handling
- prevent a specific method from being called directly


The example below uses [`Sinon.JS`](https://sinonjs.org/releases/latest/stubs/) stub API:
```javascript
import React from "react";
import { render } from "@testing-library/react";
import "jest-dom/extend-expect";

import sinon from "sinon";
import * as ToStubComponent from "./to-stub-component";
import { App } from "./app";

describe("Sinon stub", function() {
  beforeAll(function() {
    sinon.stub(ToStubComponent, "default").returns(<div>A stub</div>);
  });

  it("basic React components", function() {
    const { container } = render(<App />);

    expect(container).toHaveTextContent("A stub");
  });
});
```
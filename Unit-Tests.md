# What we unit test
* It renders correctly
* The states
* The events
* Other interactive features
* Expected errors given something illegal

We only use `mount` for our tests, no `shallow` rendering.


# What we don't unit test
* Implementation details that don't affect user functionality
* Things that we didn't create, like anything third-party

# Good formatting
Use the assemble, act, assert pattern for writing good tests.
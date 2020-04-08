## Unit Testing

The expectation with unit testing is to achieve code coverage. All the files should have have have appropriate test files. We will be using `unittest` the default python unit testing framework. It should provide us with a descriptive enough feature set to run the unit tests. `pytest` and other frameworks are richer but add overhead. Right now the tests need not be parallelised. The gain of having multi threaded tests does not add significant value.

Unit testing should be the first test level of testing added into continuous integration. They will provide a first level assurance that new changes are passing tests. Right now there is no plan to integration integration tests to run as a part of CI build. 

## Integration Testing

Class models will be created to simulate parts of the architecture. With the help of these models we can mock the expected response and behaviour of external dependencies created as a part of our application. 

For example, our architecture will pull tweets from twitter and push them into a data base. For this the test document can be defined as: Given that twitter is responding and we have a response, this must be sent to the data base to be stored. Here we will use `magicmock` a library in python to mock objects. With a model defined for an appropriate twitter response, a side effect to the mock object will be to return this response. We must verify that a "send" order was issued to the data base. 

| Test Case           | Description                                                                                                                                                                                                | Status      |   |   |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------|---|---|
| Twitter API Model   | This test is designed to test the expected response from Twitter. Model response developed here will help in integration testing for data base entry                                                       | In progress |   |   |
| Database API Model  | Similar to the above. A model response from the above test will be used to ensure API will receive response.                                                                                               | In progress |   |   |
| Front end API Model | Front end which displays data will expect response from the back end API. Testing will  be a challenge as it will involve out of code from different languages. This will require a more clear test plan.  | Not started |   |   |

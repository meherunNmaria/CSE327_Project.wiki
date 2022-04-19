## JUnit - Test Framework

### Overview
JUnit is a Regression Testing Framework used by developers to implement unit testing in Java, accelerate programming speed and increase the quality of code. JUnit has been important in the development of test-driven development and is one of a family of unit testing frameworks collectively known as xUnit, that originated with JUnit. JUnit Framework can be easily integrated with either of the following −
* Eclipse
* Ant
* Maven

### Fixtures
Fixtures is a fixed state of a set of objects used as a baseline for running tests. The purpose of a test fixture is to ensure that there is a well-known and fixed environment in which tests are run so that results are repeatable. It includes −
* setUp() method, which runs before every test invocation.
* tearDown() method, which runs after every test method.

### Test Suites
A test suite bundles a few unit test cases and runs them together. In JUnit, both @RunWith and @Suite annotation are used to run the suite test.

### Test Runners
Test runner is used for executing the test cases.

### JUnit Classes
JUnit classes are important classes, used in writing and testing JUnits. Some of the important classes are −
1. Assert − Contains a set of assert methods.
2. TestCase − Contains a test case that defines the fixture to run multiple tests.
3. TestResult − Contains methods to collect the results of executing a test case.



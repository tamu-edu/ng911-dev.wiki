# About the Test Suite
The Test Suite includes a set of services and test cases.  The services include:
* configuration service: validates configuration files and supplies their values to the test cases.
* sender and receiver: emulates the FEs that provide stimulus to and receive output from the Device Under Test.
* stub servers: emulates behavior of the other FEs that the Device Under Test may communicate with.
* coordinator: starts and stops the sender, receiver, and other stub servers as needed for each test variation.
* oracle: reviews the test results and declares a verdict (pass/fail/inconclusive).
* logging service: generates log files.
* reporting service: generates and formats reports.

The test cases perform the actions defined in the Test Descriptions to verify that the Device Under Test conforms to the Requirements.

# Installation Procedure
Installation of the test suite is simple:
* Clone the repository to a local directory
* Install the required Python modules

```
$ cd <directory>
$ git clone https://github.com/tamu-edu/ng911-dev
$ cd test_suite
$ pip install -r requirements.txt
```
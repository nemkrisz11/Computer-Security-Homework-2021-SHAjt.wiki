# CAFF Parser

## Static code check
The c++ code for the parser was analyzed by SonarCloud, which we deployed into GitHub Actions as part of our CI pipeline.

### Code smells
The initial sonar cloud results showed several code smells, we analyzed the issues and fixed the relevant ones, leaving a few irrelevant code smells.

### Bugs
The analyzer didn't show any possible bug in the code.

### Security hotspots
The analyzer didn't show any security-related issue in the code.

## Dynamic tests
We used the given test files to test the whole parser component. With this, we accomplished 91.8 % coverage, 100% function coverage, only the error throw lines were not covered because the test files were valid. Because of this, these tests only covered the valid use-case and that's why we used fuzzing to determine problems with the malformed file handling.

## Valgrind

We supplied one of the given test files as an argument for the parser during the valgrind mem-check and valgrind found no memory leaks or any errors.
The valgrind logs can be viewed on the following [link](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/tree/main/Documentation/valgrind).

## Fuzzing

We used AFL-2.57b for fuzzing the CAFF parser. We morphed a [very small custom CAFF](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Backend/parser/TestFiles/mini.caff), since the given test files were over the 1MB file size limit of AFL.

Our initial fuzzing exposed several unique crashes, which we corrected by using a safe stream advance method in every step during the CAFF parsing process. Additional fuzzing with the same file revealed no new issues. The AFL outputs are available [here](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/tree/main/Documentation/AFL-out).

It may have been worthwhile to create a second, larger custom CAFF to morph, which includes more sections and image data.

# Backend API

## Static code check
The python code was analyzed using SonarCloud, which we deployed into GitHub Actions as part of our CI pipeline.

### Code smells
The initial sonar cloud results showed several code smells relating to the use of duplicate strings in the API responses. We fixed this issue by moving the responses to a separate file as constants.

### Bugs
The results also showed a few "bugs" relating to the parameterization of the flask send_file function. This report was a false-positive, since the parameterization matched the function parameters of the send_file function in Flask version >= 2.0.0.

### Security hotspots
The reports also included two "security hotspots", which we investigated.

One of them warned us about not having set up CSRF protection in the flask application. Including CSRF protection in the flask application can be done with two lines of code, by importing the flask_wtf CSRF protector class, but the client side would have had to be configured to generate and send CSRF tokens to the server. Instead of implementing this, we investigated weather our application is vulnerable to CSRF. We concluded that we have no endpoints that would be particularly vulnerable to CSRF. Additionally, we do not make use of any cookies, and send the JWT as a bearer token, which additionally reduces the risk of CSRF being an issue for us.

The second report related to the logging in the flask application. It warned us to never log sensitive information, store our logs in a secure location, and make sure the logged information is accurate. We reviewed our logging process, and found no such issues with our implementation.

## Dynamic tests
The flask application was tested using pytest to 94.2% code coverage, with [29 unit and integration test cases](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/tree/main/Backend/test/unit), which was deemed acceptable given the time constraints of the project.
The tests cover all main functions of the application, and the most common errors and misuse-cases. Additional checks and responses were implemented in the flask application based on the output of the test, mostly to avoid "internal server error" responses and return more specific error information instead. Some of the test cases are integartion tests for the CAFF parser and the backend, where we uploaded CAFF files directly through the API.

The CI pipeline launched the backend components using docker-compose, and executed the pytest tests inside the flask container. The coverage reports were copied to the CI machine, and handed to the Sonar scanner for evaluation. We reviewed our test coverage reports, and implemented additional test cases to improve coverage.

# Frontend
## Sonar result
The sonar analysis found some security risks but after reviewing those we decided that those are not risks in our system so we marked them negligible.
A notable risk was to only generate a secret key when the user is authenticated but that risk was mainly targeted for banking applications and would require the user to set an authentication lock for our app specifically.

## Unit test
We created a positive and a negative unit test for all the defined API endpoints with the exception of Upload and Download. With these tests we can ensure that all the sent and the received messages are correct. We used a mocked server for the tests. At all we created 26 tests and all run successfully.

[Test results HTML file](https://github.com/nemkrisz11/Computer-Security-Homework-2021-SHAjt/blob/main/Documentation/Frontend/Android/Unit%20test%20results/Test%20Results%20-%20CaffShopApiTests.html)

## Manual testing
All other testing was done by using the application. It was successful too, we discovered a lot of bugs which would be hard to find without human resource.
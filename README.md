SAUCEDEMO E-COMMERCE WEB APPLICATION – MANUAL TESTING

PROJECT OVERVIEW

This project documents manual testing of the SauceDemo e-commerce web
application. It contains 43 test cases covering key user workflows,
including authentication, product inventory, sorting, shopping cart,
checkout, navigation, and special demo-user behaviour.

Application Under Test: SauceDemo E-Commerce Web Application Application
URL: https://www.saucedemo.com/ Project Type: Independent Manual Testing
Practice Project Test Cases: 43 Execution Status in Workbook: 43 Pass, 0
Fail Executed By: Atharv Pandhare

PROJECT OBJECTIVES

-   Validate important e-commerce application workflows.
-   Design and execute structured manual test cases.
-   Verify actual application behaviour against expected results.
-   Cover positive and negative test scenarios.
-   Record execution outcomes and maintain clear QA documentation.

TOOLS USED

-   SauceDemo – application under test
-   Microsoft Excel – test case design, execution tracking, and
    documentation

TEST SCOPE AND MODULE COVERAGE

1.  Login and Authentication – 10 test cases Covers valid and invalid
    login, empty-field validation, password masking, locked-out user
    behaviour, and login error handling.

2.  Product Inventory – 5 test cases Covers the products page, product
    details, product information, inventory display, and navigation back
    to the products page.

3.  Product Sorting – 4 test cases Covers sorting by product name in
    ascending and descending order, and by price from low to high and
    high to low.

4.  Shopping Cart – 9 test cases Covers adding and removing products,
    cart contents, product details, continue-shopping behaviour,
    empty-cart checkout behaviour, and cart state during navigation.

5.  Checkout and Order Processing – 10 test cases Covers checkout
    navigation, customer information, required-field validation, order
    overview, price calculation, order completion, and cancellation
    flows.

6.  Navigation and Session Management – 3 test cases Covers opening and
    closing the navigation menu, logout, and post-logout access
    behaviour.

7.  Special Demo User Scenarios – 2 test cases Covers behaviour checks
    using problem_user and performance_glitch_user demo accounts.

TEST CASE WORKBOOK CONTENTS

The Excel workbook includes the following fields for each test case: -
Scenario TID - Scenario Description - Test Case ID - Pre Condition -
Steps to Execute - Expected Result - Actual Result - Status - Executed
QA Name - Miscellaneous Comments - Priority - Severity

TESTING ACTIVITIES

-   Test scenario identification
-   Test case design
-   Preconditions and test-step documentation
-   Functional testing
-   Positive and negative testing
-   Validation of expected and actual results
-   Test execution and status recording
-   Test documentation

EXECUTION SUMMARY

According to the completed workbook: - Total test cases: 43 - Passed:
43 - Failed: 0

Actual Result entries have been recorded for the executed test cases.
The workbook records Atharv Pandhare as the executing QA.

HOW TO REVIEW OR RE-RUN THE TEST CASES

1.  Open https://www.saucedemo.com/.
2.  Use the appropriate demo account and credentials for the test
    scenario. The standard demo account used for the normal application
    flow is: Username: standard_user Password: secret_sauce
3.  Open the SauceDemo Excel test case workbook.
4.  Review the precondition and follow the numbered execution steps.
5.  Observe the application’s behaviour.
6.  Compare the observed behaviour with the Expected Result.
7.  Record the observed behaviour in Actual Result.
8.  Set the execution status to Pass or Fail based on the observed
    result.
9.  Add comments or supporting evidence where relevant.

REPOSITORY CONTENTS

Recommended repository structure:

ecommerce-manual-testing-saucedemo/ |– README.txt |–
SauceDemo_Ecommerce_Test_Cases.xlsx |– Screenshots/ (optional execution
evidence)

PROJECT SCOPE AND LIMITATIONS

-   This is an independent manual testing practice project using the
    publicly available SauceDemo demo application.
-   It is not an official Sauce Labs testing engagement.
-   Results reflect the application behaviour observed during the
    recorded test execution. Application behaviour may change over time.
-   Special demo accounts may intentionally demonstrate unusual
    behaviour; observations should be documented according to what is
    actually seen.

AUTHOR

Atharv Pandhare Aspiring Manual Tester | QA Engineer

FEEDBACK

This project is part of my learning and portfolio work in Software
Quality Assurance. Suggestions to improve test coverage and
documentation are welcome.

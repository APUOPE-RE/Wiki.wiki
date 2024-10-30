## Overview
Attached is the Excel template for system testing (30.10.2024 Note - Excel file contains test cases regarding Login/registration and password reset functionalities. Excel file for test template will be updated when changes are made).

The view in the Excel file:
![image](https://github.com/user-attachments/assets/949f7013-ec3f-48ef-8b29-c6885cda6106)

The test template file has fields for:
- Test ID
- Name of Tester
- Test Date
- Title = The name of the test.
- Test scope = What part of the program the test case tests.
- Test step = The number of the test step.
- Step Action = Description of what is done in each step.
- Expected result of the step = What should happen after each step.
- Step Passed = Checkbox for marking if the step was passed successfully.
- Step Failed = Checkbox for marking if the step was failed.
- Comment on step results = Comment here if a test fails to describe the failure, or if you have a note regarding the step.
- TEST PASSED? = A handy tool that lights up as Green "True" when all steps of a test case have been successfully passed, and as Red "False" when test cases haven't been run through, or if one of the steps has failed.

## When to do testing?
Short answer = Whenever you have spare time.

**Longer answer:**

Consider running test cases if:
- New code is added to the program.

Consider running the test cases of a specific functionality especially if:
- New code is added to a part of the specific functionality.
- If you want to focus on a specific functionality or a part of the program.
- If you have limited time for testing.

## Why test?
Testing is an integral part of the quality assurance process in software development. What this means, is that we need to test using the software to make sure it works the way it is intended to.

As is mentioned in the course material - If you were the customer buying software, you would most certainly want to know if the software has been tested for bugs, and what parts of it have been tested. By doing test cases and categorizing them to certain parts of the program (for example "Access Management", and more specifically "New user registration and Login"), we know _what parts of the software have been tested_. With this information turned upside-down, we can also tell:
- What parts haven't been tested.
- What parts we should be testing.
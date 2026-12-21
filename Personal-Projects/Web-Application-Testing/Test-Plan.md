# Test Plan: Web Application Functional Testing

## 1. Introduction

This Test Plan defines the testing approach, objectives, scope and activities for the functional testing of the DemoQA Practice Form.

The purpose of this project is to evaluate form functionality, input validation, user interactions and error handling through manual testing.

**Application Under Test:** DemoQA Practice Form

**URL:** https://demoqa.com/automation-practice-form

## 2. Test Objectives

The objectives of this testing project are:

- Verify that all form fields function as expected.
- Validate mandatory and optional input fields.
- Verify input validation for invalid data.
- Test form submission behaviour.
- Identify and document reproducible functional defects.
- Evaluate the application's response to different user inputs.

## 3. Test Scope

### 3.1 In-Scope

The following functionalities will be tested:

| No. | Functionality | Testing Focus |
|---|---|---|
| 1 | First Name | Input validation |
| 2 | Last Name | Input validation |
| 3 | Email | Email format validation |
| 4 | Gender | Selection functionality |
| 5 | Mobile Number | Input validation |
| 6 | Date of Birth | Date selection |
| 7 | Subjects | Input and selection |
| 8 | Hobbies | Checkbox functionality |
| 9 | Picture Upload | File upload |
| 10 | Current Address | Text input |
| 11 | Form Submission | Submission and confirmation |

### 3.2 Out-of-Scope

The following areas are excluded:

- Backend database validation.
- API testing.
- Security and penetration testing.
- Performance and load testing.
- Cross-browser compatibility testing.
- Mobile device compatibility testing.

## 4. Test Strategy

The following testing techniques will be applied:

| Testing Type | Description |
|---|---|
| Functional Testing | Verify application functionality |
| Positive Testing | Verify valid inputs |
| Negative Testing | Verify invalid inputs |
| Boundary Value Analysis | Test input length boundaries |
| Equivalence Partitioning | Test representative input categories |
| Exploratory Testing | Explore unexpected application behaviour |

## 5. Test Environment

| Component | Configuration |
|---|---|
| Operating System | macOS |
| Browser | Microsoft Edge |
| Application | DemoQA Practice Form |
| Testing Type | Manual Testing |
| Testing Tool | 	Microsoft Edge Developer Tools (when required) |
| Documentation | GitHub Markdown |

**Note:** The exact macOS version and Microsoft Edge version will be recorded during test execution.

## 6. Entry Criteria

Testing can begin when:

- The application is accessible.
- The testing environment is available.
- The test scope has been defined.
- Test scenarios have been prepared.

## 7. Exit Criteria

Testing can be considered complete when:

- All planned test cases have been executed.
- Test results have been documented.
- Identified defects have been recorded.
- Test execution results have been summarised.
- Outstanding issues have been documented.

## 8. Risks and Limitations

Potential risks include:

- The demo application may become temporarily unavailable.
- Application behaviour may change without prior notice.
- Third-party browser or network issues may affect testing.
- Some backend behaviours cannot be verified because backend access is unavailable.

## 9. Test Deliverables

The following documents will be maintained:

1. Test Plan
2. Test Cases
3. Bug Reports
4. Test Execution Results
5. Test Summary Report

## 10. Project Status

**Status:** Planned

**Testing Approach:** Manual Functional Testing

**Application:** DemoQA Practice Form

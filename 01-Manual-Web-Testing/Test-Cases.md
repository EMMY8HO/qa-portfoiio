# 🧪 Test Cases

## Test Case Format

Each test case contains:

- Test Case ID
- Test Scenario
- Preconditions
- Test Steps
- Test Data
- Expected Result
- Actual Result
- Status

---

## Authentication Test Cases

### TC-001 — Login with valid credentials

| Field | Details |
|---|---|
| Test Case ID | TC-001 |
| Scenario | Verify user can log in with valid credentials |
| Priority | High |
| Preconditions | Registered user account exists |
| Test Data | Valid username/email and password |
| Steps | 1. Open login page<br>2. Enter valid username/email<br>3. Enter valid password<br>4. Click Login |
| Expected Result | User should be successfully logged in and redirected to the appropriate page |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

### TC-002 — Login with invalid credentials

| Field | Details |
|---|---|
| Test Case ID | TC-002 |
| Scenario | Verify login fails with invalid credentials |
| Priority | High |
| Preconditions | Login page is accessible |
| Test Data | Invalid username/email or password |
| Steps | 1. Open login page<br>2. Enter invalid credentials<br>3. Click Login |
| Expected Result | Login should fail and an appropriate error message should be displayed |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

### TC-003 — Login with empty fields

| Field | Details |
|---|---|
| Test Case ID | TC-003 |
| Scenario | Verify login validation for empty fields |
| Priority | High |
| Preconditions | Login page is accessible |
| Test Data | Empty username/email and password |
| Steps | 1. Open login page<br>2. Leave required fields empty<br>3. Click Login |
| Expected Result | Appropriate validation messages should be displayed and login should not proceed |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

## Registration Test Cases

### TC-004 — Register with valid information

| Field | Details |
|---|---|
| Test Case ID | TC-004 |
| Scenario | Verify user can register with valid information |
| Priority | High |
| Preconditions | Registration page is accessible |
| Test Data | Valid registration information |
| Steps | 1. Open registration page<br>2. Enter valid information<br>3. Submit the form |
| Expected Result | Registration should be completed successfully |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

### TC-005 — Registration with missing required fields

| Field | Details |
|---|---|
| Test Case ID | TC-005 |
| Scenario | Verify required-field validation |
| Priority | High |
| Preconditions | Registration page is accessible |
| Test Data | Leave one or more required fields empty |
| Steps | 1. Open registration page<br>2. Leave required fields empty<br>3. Submit the form |
| Expected Result | Validation messages should identify the required fields |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

## Navigation Test Cases

### TC-006 — Verify main navigation

| Field | Details |
|---|---|
| Test Case ID | TC-006 |
| Scenario | Verify main navigation links work correctly |
| Priority | High |
| Preconditions | Application is accessible |
| Test Data | N/A |
| Steps | 1. Open application<br>2. Select each main navigation option<br>3. Observe the destination |
| Expected Result | Each navigation option should take the user to the correct page |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

## Form Validation Test Cases

### TC-007 — Submit form with valid data

| Field | Details |
|---|---|
| Test Case ID | TC-007 |
| Scenario | Verify valid data is accepted |
| Priority | High |
| Preconditions | Target form is accessible |
| Test Data | Valid values for all required fields |
| Steps | 1. Open form<br>2. Enter valid information<br>3. Submit |
| Expected Result | Form should be submitted successfully |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

### TC-008 — Submit form with invalid data

| Field | Details |
|---|---|
| Test Case ID | TC-008 |
| Scenario | Verify invalid data is rejected |
| Priority | High |
| Preconditions | Target form is accessible |
| Test Data | Invalid input |
| Steps | 1. Open form<br>2. Enter invalid information<br>3. Submit |
| Expected Result | Invalid information should be rejected and appropriate validation should be displayed |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

## Negative Test Cases

### TC-009 — Submit empty form

| Field | Details |
|---|---|
| Test Case ID | TC-009 |
| Scenario | Verify application handles empty input |
| Priority | High |
| Preconditions | Target form is accessible |
| Test Data | No input |
| Steps | 1. Open form<br>2. Leave all fields empty<br>3. Submit |
| Expected Result | Form should not be submitted and required-field validation should be displayed |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

## Responsive Test Cases

### TC-010 — Verify mobile display

| Field | Details |
|---|---|
| Test Case ID | TC-010 |
| Scenario | Verify application displays correctly on a mobile-sized screen |
| Priority | High |
| Preconditions | Application is accessible |
| Test Data | Mobile viewport |
| Steps | 1. Open application<br>2. Set browser viewport to mobile size<br>3. Navigate through key pages |
| Expected Result | Content should remain visible and usable without inappropriate overlap or horizontal scrolling |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

## Regression Test Cases

### TC-011 — Verify previously fixed functionality

| Field | Details |
|---|---|
| Test Case ID | TC-011 |
| Scenario | Verify previously fixed functionality remains working |
| Priority | High |
| Preconditions | A previously reported defect has been fixed |
| Test Data | Same data used during original defect reproduction |
| Steps | 1. Navigate to affected functionality<br>2. Repeat the original reproduction steps<br>3. Observe the result |
| Expected Result | The previously reported defect should no longer occur |
| Actual Result | To be recorded during execution |
| Status | Not Executed |

---

## Test Execution Status

| Status | Meaning |
|---|---|
| Not Executed | Test has not yet been performed |
| Pass | Actual result matches expected result |
| Fail | Actual result does not match expected result |
| Blocked | Test cannot be executed because of a blocker |
| Retest | Test is waiting for verification after a defect fix |

---

## Important Note

The actual results and test statuses will be completed during real test execution.

No test should be marked as **Passed** or **Failed** until it has actually been executed.

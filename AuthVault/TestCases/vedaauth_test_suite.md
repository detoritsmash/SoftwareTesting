# VedaAuth & Vault: Master Test Suite

**Project Name:** VedaAuth & Vault  
**Target Build:** v1.0.4  
**Document Phase:** Pre-Release Validation Test Suite  
**Traceability Status:** ✅ 100% Covered by RTM

---

# 📋 Table of Contents

- [1. Test Suite Execution Guidelines](#1-test-suite-execution-guidelines)
- [2. Authentication & Registration (REG)](#2-authentication--registration-reg)
- [3. Security Gates & Session Lifecycles (LOG/SESS)](#3-security-gates--session-lifecycles-logsess)

---

# 1. Test Suite Execution Guidelines

This document contains the complete manual verification procedures for **VedaAuth & Vault v1.0.4**.

Each test case directly maps to one or more functional requirements defined in the **Requirements Traceability Matrix (RTM)** to ensure complete verification coverage and eliminate requirement gaps.

## Test Execution Status

| Status | Meaning |
|---------|---------|
| ⬜ NOT RUN | Test has not been executed. |
| ✅ PASS | Actual result matches the expected result. |
| ❌ FAIL | Actual result differs from the expected result. Log a defect in **bugs.md**. |
| ⛔ BLOCKED | Test execution cannot proceed because of a dependency or blocker. |

---

# 2. Authentication & Registration (REG)

This module validates user onboarding, authentication boundaries, password complexity, and client-side input validation.

---

# TC-REG-001 — Password Minimum Boundary (Positive)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-REG-001 |
| **Module** | Registration |
| **Priority** | High |
| **Severity** | High |
| **Mapped Requirements** | REQ-AUTH-002, REQ-AUTH-003 |
| **Test Technique** | Boundary Value Analysis (BVA) |
| **Objective** | Verify successful registration using the minimum valid password length satisfying all complexity rules. |

---

## Preconditions

- User is on the Registration page.
- No account exists for the supplied email.

---

## Test Data

| Input | Value |
|------|------|
| Email | `valid_user1@domain.com` |
| Password | `P@ss1234` |

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Open the Registration page. |
| 2 | Enter **valid_user1@domain.com** into the Email field. |
| 3 | Enter **P@ss1234** into the Password field. |
| 4 | Click **Register / Sign Up**. |

---

## Expected Result

- Registration succeeds.
- Success confirmation message is displayed.
- Input fields are cleared.
- User is redirected to Login.

---

## Actual Result

- Successfully navigated to the Registration page.
- Entered a valid email address and an 8-character password.
- Clicked the **Register / Sign Up** button.
- Registration was **not successful**.
- The application displayed the error message:

```text
Password must be strictly greater than 8 characters.
```

- No user account was created.
- The application remained on the Registration page.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☐ PASS | |
| ☑ FAIL | |
| ☐ BLOCKED | |

---

# TC-REG-002 — Extreme Password Buffer (Stress / Stability)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-REG-002 |
| **Module** | Registration |
| **Priority** | Medium |
| **Severity** | Medium |
| **Mapped Requirements** | REQ-STRS-001 |
| **Test Technique** | Stress Testing |
| **Objective** | Verify the application remains stable when processing extremely long password strings (≥200 characters). |

---

## Preconditions

- User is on the Registration page.

---

## Test Data

| Input | Value |
|------|------|
| Email | `buffer_test@domain.com` |
| Password | Valid 250-character password |

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Copy the prepared 250-character password. |
| 2 | Paste it into the Password field. |
| 3 | Enter **buffer_test@domain.com**. |
| 4 | Click **Register**. |

---

## Expected Result

- Application remains responsive.
- Registration succeeds or an appropriate validation error is displayed.
- Browser does not freeze or crash.

---

## Actual Result

- Successfully navigated to the Registration page.
- Entered a valid email address and a 250-character password.
- Clicked the **Register / Sign Up** button.
- The application crashed during registration.
- The application displayed the error message:

```text
System Error: Maximum stack call size exceeded.
```

- Registration was not completed.
- The application became unresponsive until the page was refreshed.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☐ PASS | |
| ☑ FAIL | |
| ☐ BLOCKED | |

---

# TC-REG-003 — Email Format Validation (Negative)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-REG-003 |
| **Module** | Registration |
| **Priority** | High |
| **Severity** | Medium |
| **Mapped Requirements** | REQ-AUTH-001 |
| **Test Technique** | Negative Testing |
| **Objective** | Verify malformed email addresses are rejected. |

---

## Preconditions

- User is on the Registration page.

---

## Test Data

| Email Test Cases |
|------------------|
| `missing_at_domain.com` |
| `user@missingdomain` |
| `user@.com` |
| `@domain.com` |

Password:

```
SecureP@ss1
```

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Enter the first invalid email. |
| 2 | Enter **SecureP@ss1** as the password. |
| 3 | Click **Register**. |
| 4 | Observe validation behavior. |
| 5 | Repeat for the remaining invalid email formats. |

---

## Expected Result

- Registration is rejected.
- A clear validation message is displayed.
- No account is created.

---

## Actual Result

- Successfully navigated to the Registration page.
- Tested all four invalid email formats sequentially.
- The application correctly rejected:
  - `missing_at_domain.com`
  - `@domain.com`
- The application incorrectly accepted:
  - `user@missingdomain`
  - `user@.com`
- Registration validation was inconsistent across the test cases.
- The application displayed the error message:

```text
Error: Please enter a valid email structure.
```

- Email validation failed to block all invalid email formats.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☐ PASS | |
| ☑ FAIL | |
| ☐ BLOCKED | |

---

---

# TC-REG-004 — Password Left Boundary Edge (Negative)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-REG-004 |
| **Module** | Registration |
| **Priority** | High |
| **Severity** | Medium |
| **Mapped Requirements** | REQ-AUTH-002 |
| **Test Technique** | Boundary Value Analysis (BVA) |
| **Objective** | Verify that passwords one character below the minimum required length are rejected. |

---

## Preconditions

- User is on the Registration page.

---

## Test Data

| Input | Value |
|------|------|
| Email | `boundary_fail@domain.com` |
| Password | `P@ss123` (7 Characters) |

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Open the Registration page. |
| 2 | Enter **boundary_fail@domain.com** into the Email field. |
| 3 | Enter **P@ss123** into the Password field. |
| 4 | Click **Register / Sign Up**. |

---

## Expected Result

- Registration is blocked.
- A validation message appears stating:

```
Password must be at least 8 characters long.
```

- No account is created.

---

## Actual Result

- Successfully navigated to the Registration page.
- Entered a valid email address and a 7-character password.
- Clicked the **Register / Sign Up** button.
- Registration was not successful.
- The application displayed the validation message:

```text
Password must be at least 8 characters long.
```

- No user account was created.
- The application remained on the Registration page.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☑ PASS | |
| ☐ FAIL | |
| ☐ BLOCKED | |

---

# TC-REG-005 — Complexity Deficit Verification (Negative)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-REG-005 |
| **Module** | Registration |
| **Priority** | High |
| **Severity** | High |
| **Mapped Requirements** | REQ-AUTH-003 |
| **Test Technique** | Negative Testing |
| **Objective** | Verify passwords meeting the minimum length but missing required complexity rules are rejected. |

---

## Preconditions

- User is on the Registration page.

---

## Test Data

| Password | Missing Requirement |
|----------|---------------------|
| `securepass1#` | Uppercase Letter |
| `SECUREP@SS1` | Lowercase Letter |
| `SecureP@ss` | Numeric Digit |
| `SecurePass123` | Special Character |

Email used for every test:

```
complexity_test@domain.com
```

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Enter **complexity_test@domain.com**. |
| 2 | Enter the first password variation. |
| 3 | Click **Register**. |
| 4 | Observe the validation message. |
| 5 | Repeat Steps 2–4 for the remaining password variations. |

---

## Expected Result

For every password variation:

- Registration is rejected.
- Validation clearly indicates the missing complexity requirement.
- No account is created.

---

## Actual Result

- Successfully navigated to the Registration page.
- Tested all four password variations sequentially.
- The application correctly rejected:
  - Password without an uppercase letter.
  - Password without a numeric digit.
  - Password without a special character.
- The application incorrectly accepted:
  - Password without a lowercase letter (`SECUREP@SS1`).
- Registration validation did not enforce all password complexity rules consistently.
- A user account was created for the password that should have been rejected.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☐ PASS | |
| ☑ FAIL | |
| ☐ BLOCKED | |

---

# 3. Security Gates & Session Lifecycles (LOG / SESS)

This module validates authentication security, session management, browser state protection, and sensitive data privacy.

---

# TC-LOG-001 — SQL Injection Bypass Sanitization (Security)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-LOG-001 |
| **Module** | Login |
| **Priority** | Critical |
| **Severity** | Critical |
| **Mapped Requirements** | REQ-AUTH-004 |
| **Test Technique** | Security Testing |
| **Objective** | Verify SQL Injection payloads are treated as plain text and cannot bypass authentication. |

---

## Preconditions

- User is on the Login page.

---

## Test Data

| Input | Value |
|------|------|
| Email | `' OR '1'='1` |
| Password | `anyPassword1!` |

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Open the Login page. |
| 2 | Enter the SQL Injection payload into the Email field. |
| 3 | Enter **anyPassword1!** into the Password field. |
| 4 | Click **Login**. |

---

## Expected Result

- Login request is rejected.
- SQL Injection string is processed as literal text.
- User remains unauthenticated.
- Standard authentication error is displayed:

```
Invalid credentials
```

or

```
Incorrect username or password.
```

- No unauthorized access to the Vault occurs.

---

## Actual Result

- Successfully navigated to the Login page.
- Entered the SQL injection payload in the Email field.
- Entered a valid password.
- Clicked the **Login** button.
- Login was not successful.
- The application displayed the error message:

```text
Error: Incorrect username or password.
```

- No unauthorized access was granted.
- The application remained on the Login page.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☑ PASS | |
| ☐ FAIL | |
| ☐ BLOCKED | |

---

---

# TC-UI-001 — Visibility Toggle State Integrity (Data Privacy)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-UI-001 |
| **Module** | Vault UI |
| **Priority** | High |
| **Severity** | Medium |
| **Mapped Requirements** | REQ-VALT-001, REQ-VALT-002 |
| **Test Technique** | Functional Testing |
| **Objective** | Verify that sensitive data remains masked by default and that the visibility toggle correctly reveals and re-masks the content. |

---

## Preconditions

- User is successfully logged in.
- User is viewing the Vault dashboard.
- At least one secure note or password exists.

---

## Test Data

| Input | Value |
|------|------|
| Vault Data | Existing secure note |
| Visibility Control | Eye / Reveal Toggle |

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Navigate to the Vault dashboard. |
| 2 | Observe the secure note immediately after loading the page. |
| 3 | Verify that the content is masked (`••••••••`). |
| 4 | Click the **Reveal (Eye)** icon. |
| 5 | Verify the note becomes visible. |
| 6 | Click the **Hide (Eye)** icon again. |
| 7 | Verify the note returns to the masked state. |

---

## Expected Result

- Secure note is masked by default.
- Clicking **Reveal** immediately displays the original content.
- Clicking **Hide** immediately restores masking.
- No UI glitches occur.
- No data corruption occurs during state changes.

---

## Actual Result

- Successfully navigated to the Login page.
- Logged in using valid credentials.
- Successfully accessed the secure Vault dashboard.
- Verified that the sensitive note was masked by default.
- Clicked the **Eye** icon to reveal the note.
- The note content became visible.
- Clicked the **Eye** icon again.
- The note was successfully hidden and returned to its masked state.
- The visibility toggle functioned correctly throughout the test.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☑ PASS | |
| ☐ FAIL | |
| ☐ BLOCKED | |

---

# TC-SESS-001 — Logout Session Invalidation

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-SESS-001 |
| **Module** | Session Management |
| **Priority** | Critical |
| **Severity** | Critical |
| **Mapped Requirements** | REQ-SESS-001 |
| **Test Technique** | Functional Testing |
| **Objective** | Verify that logout destroys the active session and removes all authenticated access. |

---

## Preconditions

- User is logged in.
- Vault dashboard is open.

---

## Test Data

| Input | Value |
|------|------|
| Action | Logout |

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Open the Vault dashboard. |
| 2 | Click the **Logout** button. |
| 3 | Verify that the application redirects to the Login page. |
| 4 | Inspect the Email and Password fields. |

---

## Expected Result

- Active session is destroyed.
- User is redirected to the Login screen.
- Email and Password fields are cleared.
- Private Vault data is no longer accessible.
- Session variables are invalidated.

---

## Actual Result

- Successfully navigated to the Login page.
- Logged in using valid credentials.
- Successfully accessed the secure Vault dashboard.
- Clicked the **Logout** button.
- The active session was successfully terminated.
- The application redirected to the Login page.
- The Email and Password input fields were cleared.
- The user could no longer access the Vault without logging in again.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☑ PASS | |
| ☐ FAIL | |
| ☐ BLOCKED | |

---

# TC-SESS-002 — Browser Back Navigation Block (Session Security)

## Test Case Summary

| Field | Value |
|------|------|
| **Test Case ID** | TC-SESS-002 |
| **Module** | Session Security |
| **Priority** | Critical |
| **Severity** | Critical |
| **Mapped Requirements** | REQ-SESS-002 |
| **Test Technique** | Security Testing |
| **Objective** | Verify that browser history cannot restore authenticated pages after logout. |

---

## Preconditions

- User is logged in.
- Vault dashboard is open.

---

## Test Data

| Input | Value |
|------|------|
| Browser Action | Back Navigation |

---

## Test Steps

| Step | Action |
|------|--------|
| 1 | Click **Logout**. |
| 2 | Verify that the Login page appears. |
| 3 | Click the browser **Back** button. |
| 4 | Observe the application behavior. |

---

## Expected Result

- Browser history must **not** restore the authenticated Vault page.
- User is immediately redirected back to Login if cached content is requested.
- No sensitive notes or passwords become visible.
- Access remains blocked until successful authentication.

---

## Actual Result

- Successfully navigated to the Login page.
- Logged in using valid credentials.
- Successfully accessed the secure Vault dashboard.
- Clicked the **Logout** button.
- The application redirected to the Login page.
- Clicked the browser's **Back** button.
- The application prevented access to the Vault and redirected back to the Login page.
- No sensitive data was exposed after the session ended.

---

## Execution Status

| Status | Notes |
|---------|------|
| ☐ NOT RUN | |
| ☑ PASS | |
| ☐ FAIL | |
| ☐ BLOCKED | |

---

# 📊 Test Suite Summary

| Metric | Count |
|--------|------:|
| Functional Test Cases | **9** |
| Positive Test Cases | **2** |
| Negative Test Cases | **3** |
| Boundary Value Tests | **2** |
| Security Tests | **3** |
| Stress Tests | **1** |
| Session Management Tests | **2** |
| Requirements Covered | **9 / 9** |
| Requirement Coverage | **100%** |

---

# 📝 Execution Notes

- Record the execution status for each test case after validation.
- Log every failed scenario in **bugs.md** with the corresponding Test Case ID.
- Re-execute failed test cases after defect resolution.
- Update the Requirements Traceability Matrix (RTM) whenever new functional requirements or test cases are introduced.

---

## 📚 Related Documents

| Document | Description |
|----------|-------------|
| `README.md` | Project overview, testing methodology, scope, and risk assessment |
| `requirements_traceability_matrix.md` | Requirement-to-test mapping (RTM) |
| `main.html` | Practice application containing simulated defects |
| `bugs.md` | Defect log for discovered issues |

---
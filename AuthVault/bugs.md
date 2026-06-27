# 🐛 Defect Tracking & Bug Log: Build v1.0.4

This document logs all functional, boundary, security, and UI defects identified during the manual verification cycle of **VedaAuth & Vault (Build v1.0.4)**. Each defect is classified by Technical Severity and Business Priority to assist engineering teams in triage and resolution.

---

## 📊 Defect Metrics Dashboard

| Total Bugs Logged | Blocker / Critical | Major / High | Minor / Medium | Low / Cosmetic |
| :---: | :---: | :---: | :---: | :---: |
| **4** | 1 | 2 | 1 | 0 |

---

## 🗂️ Master Defect Log

### 🪲 BUG-001: Password Minimum Length Assertion Rejects Bound Values ($L = 8$)

* **Bug ID:** `BUG-001`
* **Severity:** Major (Key business workflow broken)
* **Priority:** High (Blocks valid user registration path)
* **Component:** Onboarding / Registration UI
* **Environment:** Chrome v124, Windows 11
* **Mapped Test Case:** `TC-REG-001`

#### Description
The registration module incorrectly rejects passwords that are exactly 8 characters long, despite the specification stating a minimum restriction of $L \ge 8$. The underlying code implements a strictly greater than operator ($L > 8$) instead of an inclusive boundary evaluation.

#### Steps to Reproduce
1. Launch the application landing page.
2. Navigate to the Registration interface view.
3. Enter a unique, valid email format address (`test123@domain.com`).
4. Type `P@ss1234` into the Password input container (exact length is 8 characters).
5. Click the **Sign Up** button element.

#### Expected Result
The system registers the account, outputs a success notification banner, and routes the interface viewport smoothly to the Login panel view state.

#### Actual Result
Registration fails. The application displays an explicit validation message alert: `Error: Password must be strictly greater than 8 characters.`

#### Visual Evidence
* **File Pointer:** `../evidence/TC-REG-001_boundary_failure.png`

---

### 🪲 BUG-002: Maximum Stack Call Size Exceeded on Long Input Strings

* **Bug ID:** `BUG-002`
* **Severity:** Blocker (Causes application crash / Client-side DoS)
* **Priority:** High (Severe application instability parameter)
* **Component:** Text Parsing Engine / Input Fields
* **Environment:** Chrome v124, Windows 11
* **Mapped Test Case:** `TC-REG-002`

#### Description
Entering a password input string exceeding 200 characters causes an unhandled client-side runtime exception. The script engine hits an infinite recursive loop or lacks buffer parsing isolation, crashing the active browser tab context completely.

#### Steps to Reproduce
1. Open the local application instance in the browser browser.
2. In the registration form viewport, input a valid username structure.
3. Copy a continuous string payload block consisting of 250 characters ending with valid complexity properties (`A111...1#`).
4. Paste the 250-character string value directly into the Password target element.
5. Hit the **Sign Up** button configuration.

#### Expected Result
The system parses the input context securely, rejecting or accepting based on size limits via an operational interface warning without disturbing tab processing registers.

#### Actual Result
The browser tab freezes instantly. Checking the web developer console logs reveals a hard runtime engine crash: `System Error: Maximum stack call size exceeded`.

#### Visual Evidence
* **File Pointer:** `../evidence/TC-REG-002_stack_overflow.png`

---

### 🪲 BUG-003: Incomplete Email Top-Level Domain Syntax Bypasses Filter Gates

* **Bug ID:** `BUG-003`
* **Severity:** Major (Security profile vulnerability/Malformed data ingestion)
* **Priority:** Medium (Corrupts data validation structures)
* **Component:** Input Sanitization Regex Engine
* **Environment:** Chrome v124, Windows 11
* **Mapped Test Case:** `TC-REG-003`

#### Description
The email registration parser fails to evaluate trailing domain suffixes properly. It successfully catches missing `@` symbols but allows structural strings with incomplete top-level extensions (e.g., `user@missingdomain` and `user@.com`) to register successfully.

#### Steps to Reproduce
1. Open the target registration UI structure.
2. Enter `user@missingdomain` into the username field container.
3. Input a standard compliant password (`SecureP@ss1`).
4. Click **Sign Up** and observe the confirmation state.
5. Refresh browser, clear cache, and repeat utilizing the value string `user@.com`.

#### Expected Result
Registration is intercepted for all four test combinations, showing the explicit inline indicator: `Error: Please enter a valid email structure`.

#### Tracking Anomaly Delta
* **Variation 1 (`missing_at_domain.com`):** Blocked successfully (Pass).
* **Variation 2 (`user@missingdomain`):** Passed verification gates and created user (Fail).
* **Variation 3 (`user@.com`):** Passed verification gates and created user (Fail).
* **Variation 4 (`@domain.com`):** Blocked successfully (Pass).

#### Actual Result
The application only catches structures 1 and 4. Malformed domain inputs 2 and 3 bypass execution logic completely, writing broken emails straight into local store profiles.

#### Visual Evidence
* **File Pointer:** `../evidence/TC-REG-003_email_validation(1).png`
* **File Pointer:** `../evidence/TC-REG-003_email_validation(2).png`

---

### 🪲 BUG-004: Lowercase Password Character Complexity Restriction Fails to Validate

* **Bug ID:** `BUG-004`
* **Severity:** Minor (Security algorithm policy mismatch)
* **Priority:** Medium (Lowers target credential complexity)
* **Component:** Complexity Verification Logic
* **Environment:** Chrome v124, Windows 11
* **Mapped Test Case:** `TC-REG-005`

#### Description
The validation parser skipped character group evaluation assertions on lowercase parameters. As a result, users can create records using entirely capitalized strings, rendering policy requirements ineffective.

#### Steps to Reproduce
1. Open the user Registeration page.
2. Fill the text field layout with a fresh valid destination mailbox.
3. Input `SECUREP@SS1` (Contains Upper, Digit, Special Character from $\{@, \#, \$, \%, \&, *\}$, but zero lowercase symbols).
4. Click the register action submission toggle button.

#### Expected Result
System halts account writing pathways, throwing a validation field instruction: `Password must contain at least one lowercase letter`.

#### Actual Result
The password string successfully bypassed complexity filters, created a profile, and asks to redirect to the login panel view without warning.

#### Visual Evidence
* **File Pointer:** `../evidence/TC-REG-005_complexity_validation.png`

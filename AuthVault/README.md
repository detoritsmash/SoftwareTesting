# VedaAuth & Vault: Manual QA Testing & Security Verification Suite

An industry-standard manual software testing portfolio showcasing professional QA methodology, structured risk assessment, and comprehensive defect verification against **VedaAuth & Vault (Build v1.0.4).**

---

# 🚀 Project Overview

In professional software development, manual testing is not just *"clicking buttons"*—it is a structured, analytical exploration of software boundaries, security posture, and user experience.

This project simulates a pre-production validation cycle for **VedaAuth & Vault**, a secure client-side authentication engine and encrypted notes locker.

By analyzing the system requirements, identifying potential threat vectors, and mapping high-risk user flows, this suite demonstrates how structured QA protects user data privacy and prevents critical system failures before software reaches production.

---

# 📋 1. Project Scope

A clearly defined scope ensures optimal test coverage while preventing unnecessary scope creep.

## 📥 In Scope (Critical-to-Quality Features)

### Identity & Access Control

- Validation of email formatting
- Password complexity verification (Length **L ≥ 8**, character diversity)
- SQL Injection (SQLi) authentication bypass testing
- Login validation and authentication workflows

### Vault Data Privacy

- Verification of password masking (`••••••••`)
- Show/Hide password toggle functionality
- Secure notes visibility controls

### Session Security

- Logout invalidates user session
- Browser Back button cannot restore authenticated state
- Unauthorized access prevention

### Input Boundary Stress Testing

- Validation of maximum input lengths (L ≥ 200 characters)
- Prevention of client-side crashes due to oversized inputs

---

## 📤 Out of Scope

- Performance & Load Testing (10,000+ concurrent users)
- Third-party OAuth (Google, GitHub SSO)
- Backend API security testing
- Database penetration testing

---

# ⚡ 2. Risk Assessment & Mitigation Strategy

Risk-Based Testing (RBT) prioritizes testing efforts according to business impact and probability of occurrence.

| Risk ID | Risk Scenario | Probability | Impact | Risk Level | QA Testing Mitigation Strategy |
|----------|---------------|------------|--------|------------|--------------------------------|
| **R-001** | **Authentication Bypass (SQLi)**<br><br>An attacker injects SQL payloads into login fields to bypass authentication. | Medium | Critical | **High** | Execute SQL Injection payloads across username and email input fields during authentication testing. |
| **R-002** | **Sensitive Data Leakage**<br><br>Plain-text secure notes remain visible in the DOM or browser cache after logout. | High | High | **High** | Verify masking behavior, inspect DOM after logout, and validate browser Back-button navigation does not expose sensitive information. |
| **R-003** | **Client-Side Memory Leak / DoS**<br><br>Excessively long input strings cause browser instability or application crashes. | Low | Medium | **Medium** | Perform Boundary Value Analysis using extremely long inputs (L ≥ 200) across all registration fields. |
| **R-004** | **Off-by-One Password Validation**<br><br>Password validation incorrectly rejects or accepts boundary values (e.g., `L > 8` instead of `L ≥ 8`). | Medium | Medium | **Medium** | Execute Boundary Value Analysis using password lengths of **7**, **8**, and **9** characters. |

---

# 🛠️ 3. Testing Strategy & Methodology

This suite applies multiple complementary testing techniques to maximize functional and security coverage.

```text
                  MANUAL TESTING STRATEGY
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
      ▼                    ▼                    ▼
 Functional Tests     Boundary Value      Security Testing
  • UI Integrity      • EP & BVA          • SQL Injection
  • State Changes     • Character Limits  • Unauthorized Access
```

## A. Test Case Design Techniques

### Equivalence Partitioning (EP)

Inputs are divided into valid and invalid classes.

**Example**

Valid Email

```
user@domain.com
```

Invalid Emails

```
user@domain
user@com
@domain.com
```

---

### Boundary Value Analysis (BVA)

Tests values immediately below, at, and above critical limits.

Example for password validation (**L ≥ 8**):

- Length = 7 ❌
- Length = 8 ✅
- Length = 9 ✅

---

### Negative Testing

Deliberately supplies:

- Empty fields
- Invalid characters
- Unexpected inputs
- Malformed data

to verify graceful error handling.

---

## B. Defect Classification Framework

Each discovered bug is categorized by **Severity** and **Priority**.

| Severity | Description |
|----------|-------------|
| 🔴 Blocker / Critical | Application crash, authentication bypass, or sensitive data exposure |
| 🟠 Major / High | Core business workflow fails with no workaround |
| 🟡 Minor / Medium | Functional issue with an available workaround |
| 🟢 Low / Cosmetic | UI inconsistencies, spelling mistakes, alignment issues |

---

# 🗂️ 4. Test Deliverables & Execution

Repository contents:

| File | Purpose |
|------|---------|
| **README.md** | Project overview, methodology, scope, and risk assessment |
| **vedaauth_test_suite.md** | Manual test cases with expected results |
| **AuthVault - vedaauth_test_suite.csv** | Raw, spreadsheet-compatible execution logs with step details, outputs, and PASS/FAIL statuses. |
| **Requirements_Traceability_Matrix.md** | Requirements mapped to test cases proving $100\%$ coverage. |
| **AuthVault - RTM.csv** | Raw Spreadsheet-compatible Requirement Traceability matrix |
| **main.html** | Practice application containing intentionally injected defects |
| **bugs.md** | Bug report log documenting discovered defects |

---

# 👨‍💻 How to Review This Portfolio

### 1. Review the Strategy

Read this document to understand the testing scope, methodology, and risk analysis.

### 2. Examine Traceability

Open **Requirements_Traceability_Matrix.md** or **AuthVault - RTM.csv**(raw) to verify mapping between specifications and test cases, confirming $100\%$ coverage.

### 3. Examine Test Cases

Open **vedaauth_test_suite.md** to read detailed test scripts, and check **AuthVault - vedaauth_test_suite.csv** for raw inputs, actual behavior, and execution results.

### 4. Run the Application

Download **main.html**, open it locally in any browser, and run the manual test scenarios.

### 5. Review Bug Reports

Inspect **bugs.md** to see professionally documented defects discovered during execution.

---

# Requirements Traceability Matrix (RTM)

**Project Name:** VedaAuth & Vault  
**Target Build:** v1.0.4

---

## 📄 Document Objective

The Requirements Traceability Matrix (RTM) below establishes bidirectional tracing between the product specifications and the active manual test cases. This matrix ensures that every requirement is fully validated by at least one positive or negative test case.

---

## 📊 1. Traceability Summary

The matrix below establishes bidirectional traceability between product requirements and the executed manual test cases. Every requirement is validated through one or more positive and/or negative test scenarios.

| Requirement ID | Functional Requirement | Test Case(s) | Requirement Category | Coverage Status |
|---------------|------------------------|--------------|-----------|----------------|
| **REQ-AUTH-001** | System shall validate email format before registration. | TC-REG-003 | Authentication | ✅ Covered |
| **REQ-AUTH-002** | Password length shall be **L ≥ 8** characters. | TC-REG-001, TC-REG-004 | Authentication | ✅ Covered |
| **REQ-AUTH-003** | Password shall contain uppercase, lowercase, digit, and special character. | TC-REG-001, TC-REG-005 | Authentication | ✅ Covered |
| **REQ-AUTH-004** | Authentication inputs shall reject SQL Injection attempts. | TC-LOG-001 | Security | ✅ Covered |
| **REQ-VALT-001** | Password field shall remain masked by default. | TC-UI-001 | Functional | ✅ Covered |
| **REQ-VALT-002** | Visibility toggle shall correctly reveal and hide sensitive information. | TC-UI-001 | Functional | ✅ Covered |
| **REQ-SESS-001** | Logout shall terminate the active user session. | TC-SESS-001 | Session Security | ✅ Covered |
| **REQ-SESS-002** | Browser Back navigation shall not restore authenticated pages after logout. | TC-SESS-002 | Session Security | ✅ Covered |
| **REQ-STRS-001** | Application shall safely process extremely long input values without crashing. | TC-REG-002 | Stress / Boundary | ✅ Covered |

---

# 🔍 2. Traceability Key & Test Case Specifications

The references below describe the purpose of each test case implemented in **vedaauth_test_suite.md**.

---

## Authentication & Registration

### TC-REG-001 — Password Minimum Boundary

**Purpose:** Verify that a password of exactly **8 characters** satisfying all complexity rules successfully registers a user.

**Validates:** REQ-AUTH-002, REQ-AUTH-003

---

### TC-REG-002 — Extreme Password Buffer

**Purpose:** Verify application stability when passwords exceed **200 characters**, ensuring no browser crash or client-side instability.

**Validates:** REQ-STRS-001

---

### TC-REG-003 — Email Format Validation

**Purpose:** Verify invalid email formats (e.g., `test@com`, `test@.com`, `@domain.com`) are rejected with appropriate validation messages.

**Validates:** REQ-AUTH-001

---

### TC-REG-004 — Password Left Boundary Edge

**Purpose:** Verify that passwords containing **7 characters** are rejected according to the minimum length requirement.

**Validates:** REQ-AUTH-002

---

### TC-REG-005 — Complexity Deficit Verification

**Purpose:** Verify passwords meeting the minimum length but missing uppercase letters, digits, or special characters are rejected.

**Validates:** REQ-AUTH-003

---

## Security & Session Management

### TC-LOG-001 — SQL Injection Bypass Sanitization

**Purpose:** Verify SQL Injection payloads such as

```sql
' OR '1'='1
```

do not bypass authentication and instead return an authentication failure.

**Validates:** REQ-AUTH-004

---

### TC-UI-001 — Visibility Toggle State Integrity

**Purpose:** Verify the password visibility toggle correctly switches between masked and unmasked states while preserving data integrity.

**Validates:** REQ-VALT-001, REQ-VALT-002

---

### TC-SESS-001 — Logout Session Invalidation

**Purpose:** Verify logout immediately invalidates the active session, clears sensitive UI data, and prevents further access.

**Validates:** REQ-SESS-001

---

### TC-SESS-002 — Browser Back Navigation Protection

**Purpose:** Verify browser history navigation cannot restore authenticated pages or expose sensitive vault information after logout.

**Validates:** REQ-SESS-002

---

## ✅ Coverage Summary

| Metric | Value |
|---------|------:|
| Functional Requirements | **9** |
| Test Cases | **9** |
| Requirement Coverage | **100%** |
| Traceability Status | ✅ Complete |
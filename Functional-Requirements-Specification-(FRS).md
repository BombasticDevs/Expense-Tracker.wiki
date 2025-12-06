# **Functional Requirements Specification (FRS)**

**Version 1.0**

**Project:** Bombastic Devs Expense Tracker — Release 1.0

**WBS Reference:** 2.1.1

**Document Status:** For Stakeholder Review

**Date:** November 9 2025


---

## **1. Document Information**

| Item                  | Description                                                         |
| --------------------- | ------------------------------------------------------------------- |
| **Document Title**    | Functional Requirements Specification (FRS)                         |
| **Document ID**       | FRS-NSET-V0.1                                                       |
| **Prepared By**       | Business Analyst (Lead), Product Owner, Development Representatives |
| **Reviewed By**       | Product Owner, System Architect, QA Lead, Security Engineer         |
| **Approved By**       | _(Pending)_                                                         |
| **Source References** | SRS.md v1.0 (06 Nov 2025), WBS.md v1.0 (09 Nov 2025)                |
| **Scope**             | Web-based Bombastic Devs Expense Tracker — Release 1.0              |
| **Confidentiality**   | Internal Use Only – Premium Account Software Division               |

---

## **2. Purpose and Scope**

This document defines the **functional requirements** for the _Bombastic Devs Expense Tracker_ product.
It provides the detailed specifications for each user-facing and system-driven functionality planned in **Release 1.0**, aligning with the approved **Software Requirements Specification (SRS)** and **Work Breakdown Structure (WBS)**.

It serves as the authoritative reference for:

- System Design & Architecture
- Development & Integration
- Test Case & RTM Derivation
- Stakeholder Sign-Off

---

## **3. References**

| Reference ID | Document                            | Version | Date        |
| ------------ | ----------------------------------- | ------- | ----------- |
| SRS-NSET     | Software Requirements Specification | 1.0     | 06 Nov 2025 |
| WBS-NSET     | Work Breakdown Structure            | 1.0     | 09 Nov 2025 |
| QA-PLAN      | Quality Assurance Plan              | _(TBD)_ | _(TBD)_     |

---

## **4. Functional Overview**

The _Bombastic Devs Expense Tracker_ enables users to manage multi-currency financial transactions, budgets, goals, and analytics across multiple wallets.
This FRS defines all required **functional capabilities, dependencies, and acceptance criteria** necessary to deliver **Release 1.0** per SRS Section 4.

---

## **5. Functional Requirements Catalogue**

### **5.1 User Management**

| ID           | Requirement Description                             | Priority | Dependencies       | Acceptance Criteria                                                          |
| ------------ | --------------------------------------------------- | -------- | ------------------ | ---------------------------------------------------------------------------- |
| **FR-UM-01** | User registration (name, email, password, currency) | Must     | FR-UM-02, FR-NO-01 | Account created + verification email < 1 min; invalid fields ⇒ inline errors |
| **FR-UM-02** | Email authentication + JWT token refresh            | Must     | FR-SE-01, FR-NO-01 | Valid login ⇒ JWT/refresh pair; lockout after 5 failed attempts              |
| **FR-UM-03** | Manage profile & preferences (currency, timezone)   | Should   | FR-UM-02           | Updates reflected on dashboard ≤ 30 s                                        |
| **FR-UM-04** | Password reset via secure link                      | Must     | FR-NO-02           | Link expires in 15 min; single use only                                      |

---

### **5.2 Transaction Management**

| ID           | Requirement Description                                               | Priority | Dependencies    | Acceptance Criteria                            |
| ------------ | --------------------------------------------------------------------- | -------- | --------------- | ---------------------------------------------- |
| **FR-TR-01** | Create income/expense transactions with categories, tags, attachments | Must     | FR-WA-01        | Valid data persisted with audit trail          |
| **FR-TR-02** | Edit/delete transactions with audit tracking                          | Must     | FR-SE-02        | Versioning for edits; soft delete for removals |
| **FR-TR-03** | Recurring transactions (daily/weekly/monthly/custom)                  | Should   | FR-SC-01        | Auto-generation of future entries              |
| **FR-TR-04** | Advanced search/filter (date, amount, category, wallet, tags)         | Must     | FR-AN-01        | Query ≤ 2 s for 10 k records                   |
| **FR-TR-05** | Upload attachments (receipts) ≤ 5 MB                                  | Could    | Storage Service | Upload ≤ 5 MB succeeds; larger ⇒ error message |

---

### **5.3 Wallet Management**

| ID           | Requirement                                        | Priority | Dependencies | Acceptance Criteria                           |
| ------------ | -------------------------------------------------- | -------- | ------------ | --------------------------------------------- |
| **FR-WA-01** | Manage multiple wallets (cash, bank, card, crypto) | Must     | FR-MC-01     | CRUD operations; no duplicates per user       |
| **FR-WA-02** | Track inter-wallet transfers (double-entry)        | Must     | FR-TR-01     | Transfer adjusts both wallets + reference log |
| **FR-WA-03** | Flag inactive/archived wallets                     | Could    | —            | Hidden from default views; history retained   |

---

### **5.4 Budget Management**

| ID           | Requirement                             | Priority | Dependencies | Acceptance Criteria                 |
| ------------ | --------------------------------------- | -------- | ------------ | ----------------------------------- |
| **FR-BU-01** | Create budgets per category/timeframe   | Must     | FR-TR-01     | Enforces currency, amount, duration |
| **FR-BU-02** | Budget consumption alerts (50/80/100 %) | Should   | FR-NO-03     | Alert within 5 min of threshold     |
| **FR-BU-03** | Budget vs actual dashboard widget       | Must     | FR-AN-02     | Shows % used + remaining amount     |

---

### **5.5 Goal Management**

| ID           | Requirement                                        | Priority | Dependencies | Acceptance Criteria                            |
| ------------ | -------------------------------------------------- | -------- | ------------ | ---------------------------------------------- |
| **FR-GO-01** | Savings goals (target amount/date, linked wallets) | Should   | FR-WA-01     | Progress auto-updates from transactions        |
| **FR-GO-02** | Goal milestones and manual contributions           | Could    | FR-GO-01     | Contributions logged or mapped to transactions |
| **FR-GO-03** | Notifications for goal status (achieved/off-track) | Should   | FR-NO-03     | Off-track > 10 % variance ⇒ alert              |

---

### **5.6 Analytics & Reporting**

| ID           | Requirement                                  | Priority | Dependencies       | Acceptance Criteria                     |
| ------------ | -------------------------------------------- | -------- | ------------------ | --------------------------------------- |
| **FR-AN-01** | Dashboard summary (income, expense, trends)  | Must     | FR-TR-01, FR-WA-01 | Loads ≤ 2 s; aggregated data            |
| **FR-AN-02** | Charts (category, time-series, wallet-based) | Should   | FR-TR-04           | Supports week/month/year/custom filters |
| **FR-AN-03** | Export reports (CSV/PDF)                     | Could    | Export Service     | Download ≤ 10 s for ≤ 12 months data    |

---

### **5.7 Notifications & Scheduler**

| ID           | Requirement                                          | Priority | Dependencies                 | Acceptance Criteria                 |
| ------------ | ---------------------------------------------------- | -------- | ---------------------------- | ----------------------------------- |
| **FR-NO-01** | Transactional emails (verification, alerts)          | Must     | Email Service                | SMTP success response logged        |
| **FR-NO-02** | Password reset & security notifications              | Must     | FR-UM-04                     | Unique link logged; expiry enforced |
| **FR-NO-03** | Budget/goal alerts and digest summaries              | Should   | FR-BU-02, FR-GO-03, FR-TR-03 | Opt-in/out per notification type    |
| **FR-SC-01** | Scheduler for recurring jobs (transactions, reports) | Must     | RabbitMQ                     | Job success/failure status logged   |

---

### **5.8 Cross-Cutting Requirements**

| ID           | Requirement                                               | Priority | Dependencies | Acceptance Criteria                                 |
| ------------ | --------------------------------------------------------- | -------- | ------------ | --------------------------------------------------- |
| **FR-MC-01** | Multi-currency tracking and conversion                    | Should   | FX Source    | Currency code stored; conversion shown on dashboard |
| **FR-CS-01** | Categorization framework (categories/sub-categories/tags) | Must     | FR-TR-01     | CRUD custom categories; system defaults protected   |
| **FR-SR-01** | Saved filters for search reuse                            | Could    | FR-TR-04     | Saved filter accessible via dashboard shortcut      |

---

## **6. Functional Dependencies**

- **Authentication (FR-UM-02):** Prerequisite for all authenticated user flows.
- **Wallets (FR-WA-01):** Foundation for transactions, budgets, and goals.
- **Scheduler (FR-SC-01):** Triggers recurring tasks and notifications.
- **Multi-Currency (FR-MC-01):** Impacts wallets, transactions, analytics.

---

## **7. Acceptance Criteria Framework**

- Each FR includes measurable criteria for **verification and validation**.
- Acceptance tests will be modeled using **BDD (Given-When-Then)** syntax.
- Criteria traceable to **RTM** for audit readiness.

---

## **8. Gaps & Open Items**

| Gap ID     | Description                                     | Impact | Proposed Resolution                        |
| ---------- | ----------------------------------------------- | ------ | ------------------------------------------ |
| **GAP-01** | Storage limits/provider undefined               | Medium | Decide between S3 or Blob; set file limit  |
| **GAP-02** | Missing retry policy for recurring transactions | Medium | Add retry/backoff policy to Scheduler spec |
| **GAP-03** | Budget alert thresholds hardcoded               | Low    | Confirm custom threshold config            |
| **GAP-04** | Export formats limited (CSV/PDF only)           | Low    | Validate need for XLSX support             |
| **GAP-05** | FX conversion source/frequency unspecified      | Medium | Select provider + define update interval   |

---

## **9. Stakeholder Sign-Off**

| Role              | Name        | Status | Date |
| ----------------- | ----------- | ------ | ---- |
| Product Owner     | _(Pending)_ | —      | —    |
| System Architect  | _(Pending)_ | —      | —    |
| QA Lead           | _(Pending)_ | —      | —    |
| Security Engineer | _(Pending)_ | —      | —    |

**Next Review:** WBS 2.1.6 Stakeholder Session
Upon gap closure, this document and the RTM will be **baselined**.

---

## **10. Revision History**

| Version | Date        | Description              | Author                |
| ------- | ----------- | ------------------------ | --------------------- |
| 0.1     | 09 Nov 2025 | Initial draft for review | Business Analyst Team |

---

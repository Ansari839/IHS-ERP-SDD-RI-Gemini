<!--
---
- Version change: 1.0.0 -> 1.1.0
- List of modified principles:
    - All principles have been updated with more specific, measurable rules.
- Added sections:
    - N/A
- Removed sections:
    - N/A
- Templates requiring updates:
    - ✅ .specify/templates/plan-template.md
    - ✅ .specify/templates/spec-template.md
- Follow-up TODOs:
    - None
---
-->

# IHS ERP Project Constitution
*Global rules and quality standards for all modules, features, and tasks*

**VERSION**: 1.1.0
**RATIFICATION_DATE**: 2025-12-12
**LAST_AMENDED_DATE**: 2025-12-12

---

## 1. Core Principles
- **Accuracy & Consistency:** All calculations must be fully documented, independently testable, and produce identical results across modules. The data mismatch rate across modules must be 0% in final validation tests.
- **Traceability:** All critical actions and state changes MUST be logged. Audit logs MUST be append-only and include `user_id`, `module`, `action`, `before_state`, `after_state`, `timestamp`, and `ip_address`.
- **Security:** The principle of least privilege must be enforced. Passwords MUST be hashed using bcrypt (minimum 10 rounds). The application MUST NOT store passwords, tokens, or API keys in plain text. Tokens MUST be stored securely using HTTP-only cookies or encrypted client-side storage.
- **User-Friendliness:** An interface is considered 'intuitive' if it meets the success criterion of allowing >95% of users to complete their primary task without assistance.
- **Testable Standards:** All rules and requirements must be measurable and verifiable through automated or manual tests. Vague statements like "easy to use" are insufficient without concrete metrics.

---

## 2. Quality Standards
- **Data & Input Validation:** All input MUST be validated on the client and server-side. Validation rules cannot be bypassed under any condition.
- **Transactional Integrity:** All operations involving financial or inventory data MUST be executed within an ACID-compliant database transaction. No direct database modification is permitted without an accompanying, version-controlled migration script.
- **Log Immutability:** Audit logs MUST be append-only and protected against unauthorized modification or deletion at the infrastructure level.
- **Standard Error Format:** All API error responses MUST follow the standard format: `{ "status": "error", "error_code": "UNIQUE_CODE", "message": "User-friendly message" }`.
- **API Performance:** Standard API queries MUST respond in under 2 seconds.
- **Interface Standards:** All forms must follow the standard ERP UI layout: labels on the left, 8px spacing between elements, and required fields marked with a red asterisk. All validation error messages must display within 200ms of the triggering event.

---

## 3. Source / Verification Requirements
- **Cross-Module Reconciliation:** A daily automated process MUST run to verify data integrity and consistency between the Accounts, Inventory, and Sales modules.
- **Data Freshness:** All generated reports (CSV/PDF) MUST re-fetch fresh data directly from the source of truth at the moment of export.
- **Audit Log Verification:** Audit logs are subject to periodic review to ensure they meet the 100% coverage requirement for critical actions.

---

## 4. Constraints
- **System Uptime:** The production system MUST maintain 99.9% uptime, excluding scheduled maintenance windows.
- **Record & Export Limits:** Tables are limited to a maximum of 1 million records. CSV/PDF exports are limited to a maximum of 10,000 rows.
- **API Rate Limits:** Public-facing API endpoints MUST be rate-limited to 100 requests per minute per user/IP.
- **Security Policies:** Passwords MUST have a minimum of 8 characters, including 1 uppercase letter and 1 number. User sessions MUST time out after 30 minutes of inactivity.
- **UI/UX Consistency:** All dashboards and user-facing components MUST follow the established UI style guide.

---

## 5. Success Criteria
- **Data Integrity:** Data mismatch rate across all integrated modules MUST be 0%.
- **Log Coverage:** Critical actions (e.g., create, update, delete, login, permission change) MUST have 100% audit log coverage.
- **System Performance:** API and backend error rates MUST be less than 1%.
- **User Adoption:** >95% of primary user tasks must be completed successfully without external help.

---

## 6. Enforcement Rules
- **Mandatory Workflow:** All feature development MUST follow the prescribed `spec -> plan -> tasks -> implementation` workflow without exception.
- **CI/CD Enforcement:** The CI/CD pipeline MUST include automated checks to enforce constitution compliance (e.g., linting, security scans, unit tests) before allowing a build or deployment.
- **No Direct Database Access:** Direct database manipulation in any environment is strictly forbidden and MUST be blocked at the infrastructure level. All changes must be made through version-controlled migrations.
- **Compliance Before Merge:** No feature can be merged if it bypasses data validation, audit logs, or security constraints.

---

## 7. Governance
- **Amendment Procedure:** Changes to this constitution must be proposed via a pull request and require at least one approval from a project maintainer.
- **Versioning Policy:**
    - **MAJOR** (e.g., 1.x.x -> 2.0.0): For backward-incompatible changes.
    - **MINOR** (e.g., x.1.x -> x.2.0): For adding new principles or significant, backward-compatible expansions.
    - **PATCH** (e.g., x.x.1 -> x.x.2): For clarifications and typo fixes.
- **Compliance Checklist:** All pull requests MUST include a completed 'Constitution Compliance Checklist' in their description, confirming the author has verified their changes against these rules.
- **Violation Policy:** Pull requests with identified constitution violations MUST NOT be merged until all violations are addressed.

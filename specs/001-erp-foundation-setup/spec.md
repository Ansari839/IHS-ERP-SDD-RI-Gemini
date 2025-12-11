# Feature Specification: Phase 1 - Foundation & Setup

**Feature Branch**: `001-erp-foundation-setup`
**Created**: 2025-12-12
**Status**: Draft
**Input**: User description: "Phase 1 Specification — Foundation & Setup..."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Super Admin User Creation (Priority: P1)

A Super Admin needs to create new users, assign them roles, and set initial permissions so that other employees can access the ERP system securely.

**Why this priority**: This is the most fundamental administrative task, required before any other user can access the system.
**Independent Test**: A new user can be created, can log in, is forced to change their password, and can only see the modules/routes assigned to their role.

**Acceptance Scenarios**:
1.  **Given** a Super Admin is logged in, **When** they navigate to User Management and create a new user with a temporary password and a specific role, **Then** the user is created successfully and receives their credentials.
2.  **Given** a new user logs in for the first time, **When** they enter their temporary password, **Then** they are immediately prompted to create a new, permanent password.
3.  **Given** a Super Admin overrides a specific API permission for a user, **When** the PIN verification is successful, **Then** the user's access rights are updated instantly.

### User Story 2 - Warehouse & Location Setup (Priority: P2)

A Super Admin needs to configure the physical layout of the business by creating warehouses and production locations so that inventory and production flows can be accurately tracked later.

**Why this priority**: Warehouses and locations are foundational data for the Inventory and Production modules.
**Independent Test**: A new warehouse and a new location can be created via the UI, and they appear in the system for use in other modules.

**Acceptance Scenarios**:
1.  **Given** a Super Admin is on the "Inventory -> Warehouses" page, **When** they create a new warehouse called "Main Warehouse", **Then** it appears in the list of warehouses.
2.  **Given** a Super Admin is on the "Production -> Locations" page, **When** they create a new location called "Dyeing Unit", **Then** it appears in the list of production locations.

### User Story 3 - Fiscal Year Management (Priority: P3)

A Super Admin needs to define and close fiscal years to ensure that financial transactions are properly segmented and that old records are locked from changes.

**Why this priority**: This is critical for financial integrity and reporting.
**Independent Test**: A Super Admin can define a new fiscal year. They can close an existing fiscal year, which requires PIN verification and successfully locks all transactions within that year.

**Acceptance Scenarios**:
1.  **Given** a Super Admin is in the Fiscal Year module, **When** they define a new fiscal year from Jan 1, 2026 to Dec 31, 2026, **Then** the new fiscal year is created.
2.  **Given** a Super Admin clicks "Close FY 2025", **When** they enter the correct PIN, **Then** the fiscal year is locked, and a test to modify a transaction from that year fails.

### Edge Cases
- What happens when a Super Admin tries to create a user with an existing email address? (Should fail with a clear error).
- How does the system handle an incorrect PIN entry during a sensitive operation? (Should show an error and block the action).
- What happens if a user tries to access a route they are not authorized for? (Should show a 403 Forbidden or similar access denied page).
- What happens when a user forgets their password? (A forgotten password flow must exist).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001 (Users)**: The system MUST allow a seeded Super Admin to log in and perform CRUD operations on users.
- **FR-002 (Users)**: New users MUST be forced to change their temporary password upon first login.
- **FR-003 (Users)**: A forgotten password flow MUST exist (email/SMS integration can be a placeholder).
- **FR-004 (Roles)**: The Super Admin MUST be able to perform CRUD operations on roles, including assigning module-level and feature/API-level permissions (CRUD flags).
- **FR-005 (Permissions)**: The Super Admin MUST be able to override role permissions for a specific user, which MUST require PIN verification for sensitive changes.
- **FR-006 (Permissions)**: Access changes MUST apply instantly without requiring a page refresh.
- **FR-007 (Warehouse)**: The Super Admin MUST be able to perform CRUD operations on warehouses, and names must be unique.
- **FR-008 (Location)**: The Super Admin MUST be able to perform CRUD operations on production locations, and names must be unique.
- **FR-009 (Units)**: The Super Admin MUST be able to perform CRUD operations on units of measure (e.g., KG, Meter), including Name, Short Code, and Type (Weight/Length/Quantity).
- **FR-010 (Fiscal Year)**: The Super Admin MUST be able to define a fiscal year (start/end date) and close a fiscal year, which MUST require PIN verification and lock all associated transactions.
- **FR-011 (Security)**: Passwords MUST have a minimum length of 8 characters. The Super Admin's PIN must be numeric.

### Key Entities
- **User**: Represents a system user (Super Admin, Admin, etc.) with credentials and assigned roles/permissions.
- **Role**: A collection of permissions that can be assigned to users.
- **Permission**: A specific access right, either at the module level or API (CRUD) level.
- **Warehouse**: A physical or logical place where inventory is stored.
- **Location**: A specific stage in the production process (e.g., Grey, Dyeing, Packing).
- **Unit**: A unit of measure for items (e.g., KG, Meter, Pieces).
- **FiscalYear**: A defined financial period with a start and end date that can be open or closed.

## Constitution Alignment *(mandatory)*

*This section ensures that the feature specification aligns with the project's core principles as defined in the constitution (v1.1.0).*

- **Accuracy & Consistency:** All CRUD operations for setup modules (Users, Roles, Warehouse, etc.) must ensure data is stored and retrieved with 100% accuracy. There are no cross-module calculations in this phase.
- **Traceability:** All sensitive actions (user creation, role modification, permission override, fiscal year closing) will be logged with all required fields (`user_id`, `module`, `action`, `before_state`, `after_state`, `timestamp`, `ip_address`).
- **Security:** The system design will enforce the principle of least privilege through its role-based access. Passwords will be hashed via bcrypt, and PINs for sensitive operations add another layer of security. No plaintext secrets will be used.
- **Data & Input Validation:** All forms for creating/editing users, roles, etc., will have robust server-side validation for mandatory fields, data types, and uniqueness constraints (e.g., warehouse names).
- **Transactional Integrity:** While this phase is setup-focused, the principle will be respected by ensuring all configuration changes are saved atomically.
- **Interface Standards:** All configuration forms will adhere to the standard ERP UI layout.
- **Standard Error Format:** All API responses for failed actions (e.g., creating a user with a duplicate email) will use the standard error format.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001 (Admin Readiness)**: A Super Admin must be able to complete the entire initial system setup (create a new admin user, a new role, a warehouse, a location, a unit, and a fiscal year) in under 15 minutes.
- **SC-002 (Security Compliance)**: 100% of sensitive operations (permission overrides, FY close) must be blocked without successful PIN verification. 100% of new users must be forced to reset their password on first login.
- **SC-003 (Access Control)**: 100% of unauthorized access attempts to modules or API routes must be blocked, and these attempts should be logged.
- **SC-004 (Configuration Integrity)**: Data mismatch rate for all configuration entities across the database must be 0%. All created configurations must be immediately available for use.

## Non-Goals (Explicit Exclusions)
- No sales, purchase, accounting, or production transactions.
- No reporting system or dashboard analytics.
- No automated unit conversions between different types.
- No multi-company or multi-tenant support.
- No support for assigning multiple roles to a single user.
- No background jobs, automated workflows, approvals, or notifications.
- Mobile responsiveness is not required.

## Assumptions
- A database is already set up and accessible.
- A "Super Admin" user is seeded in the database before the system starts.
- The initial UI shell or framework exists where these configuration modules can be placed.

# AccessHub — User Account Management Requirements

> **Portfolio demonstration:** This is a sample requirements document for a fictional product. The requirements are proposed examples created to demonstrate how product needs can be organised and communicated. They are not approved requirements for a real system.

## 1. Purpose

This document describes sample user-account management requirements for AccessHub.

It provides a shared view of the intended user needs, scope, and acceptance criteria for the proposed account-management capability.

## 2. Background

AccessHub is a fictional user management platform. The proposed account-management capability is intended to help authorised administrators create, find, view, update, and deactivate user accounts.

## 3. Intended Users

- **Super Administrator:** Oversees platform-level administration.
- **Organisation Administrator:** Manages user accounts within the assigned organisation.
- **Standard User:** Accesses the platform according to assigned permissions.

## 4. Scope

### In scope

- View and search user records.
- Create a user account.
- Update user information.
- Assign an available role.
- Deactivate a user account.
- Display account status.

### Out of scope

- Self-service registration.
- Password recovery.
- Multi-factor authentication.
- Bulk user import.
- Permanent deletion and data-retention implementation.
- Integration with external identity providers.

## 5. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system should allow an authorised administrator to view user records within the administrator's permitted scope. | High |
| FR-02 | The system should allow an authorised administrator to search for a user by name or registered email address. | High |
| FR-03 | The system should allow an authorised administrator to create a user account using the required account information. | High |
| FR-04 | The system should allow an authorised administrator to update permitted user information. | High |
| FR-05 | The system should allow an authorised administrator to assign an available role to a user. | High |
| FR-06 | The system should allow an authorised administrator to deactivate a user account. | High |
| FR-07 | The system should display whether a user account is active or inactive. | Medium |

## 6. User Stories and Acceptance Criteria

### US-01: View the user directory

**User story:** As an organisation administrator, I want to view the user directory so that I can locate and review accounts within my organisation.

**Acceptance criteria:**

- The user directory displays the user records available to the administrator.
- The administrator can select a record to view its details.
- Users outside the administrator's permitted scope are not presented as accessible records.

### US-02: Create a user account

**User story:** As an organisation administrator, I want to create a user account so that an approved person can be given access to AccessHub.

**Acceptance criteria:**

- The account form provides fields for the required user information.
- The administrator must provide the required information before submitting the form.
- The administrator can select an available role.
- The system provides a clear result after the submission.

### US-03: Update user information

**User story:** As an organisation administrator, I want to update a user's information so that the account remains accurate.

**Acceptance criteria:**

- The administrator can open an existing user record.
- Permitted fields can be edited.
- The administrator can review the changes before saving.
- The updated information is displayed after a successful save.

### US-04: Deactivate a user account

**User story:** As an organisation administrator, I want to deactivate an account when a user no longer requires access.

**Acceptance criteria:**

- The administrator can select the correct user account.
- The application asks the administrator to confirm the deactivation.
- The account status is shown as inactive after the action.
- The user record remains available for administrative reference in this proposed product model.

## 7. Business Rules

| ID | Rule |
|---|---|
| BR-01 | Only authorised administrators can create or manage other users' accounts. |
| BR-02 | Organisation administrators can manage accounts only within their assigned organisation. |
| BR-03 | Each user account must have an assigned role. |
| BR-04 | Account deactivation changes the account status to inactive. |
| BR-05 | Standard users cannot perform administrative account-management actions. |

## 8. Assumptions and Open Questions

The following items require confirmation before these sample requirements could be used for implementation:

- What exact fields are mandatory when creating a user?
- Can a user have more than one role?
- What is the approved process for reactivating an inactive account?
- What confirmation or approval is required before deactivation?
- How should duplicate email addresses be handled?
- What account information can standard users update themselves?

These questions are intentionally listed rather than answered through unsupported assumptions.

## 9. Related Documentation

- [Product Overview](../product-overview/product-overview.md)
- [Managing User Accounts](../user-guides/managing-user-accounts.md)
- [Roles and Permissions](../user-guides/roles-and-permissions.md)
- [User Onboarding and Offboarding SOP](user-onboarding-and-offboarding-sop.md)

## 10. Document Information

| Field | Details |
|---|---|
| Document | User Account Management Requirements |
| Document Type | Requirements Documentation |
| Version | 1.0 |
| Status | Fictional Portfolio Demonstration |
| Author | Priyanka Mat |

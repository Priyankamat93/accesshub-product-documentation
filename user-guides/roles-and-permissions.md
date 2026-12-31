# AccessHub — Roles and Permissions Guide

## 1. Introduction

AccessHub uses Role-Based Access Control (RBAC) to manage user access to application features and administrative functions.

RBAC allows administrators to assign roles to users based on their responsibilities within the organisation.

Each role is associated with a defined set of permissions that determines which actions a user can perform.

This guide explains the available roles, their responsibilities, and the permissions associated with each role.

## 2. Understanding Role-Based Access Control

Role-Based Access Control is an access management model in which permissions are assigned to roles rather than directly to individual users.

Users receive access to application features through their assigned roles.

For example, an organisation administrator may have permission to create and update user accounts, while a standard user may only have permission to view their own account information.

This approach helps organisations maintain consistent access policies.

## 3. AccessHub User Roles

AccessHub includes three proposed user roles.

### 3.1 Super Administrator

A Super Administrator is responsible for platform-level administration.

Responsibilities include:

- Managing platform-level settings.
- Overseeing administrative access.
- Managing organisation-level configurations.
- Reviewing user account information across the platform.

### 3.2 Organisation Administrator

An Organisation Administrator manages users and access within their assigned organisation.

Responsibilities include:

- Creating user accounts.
- Viewing and searching user records.
- Updating user information.
- Assigning available user roles.
- Deactivating user accounts.
- Reviewing account status.

### 3.3 Standard User

A Standard User accesses the platform using their assigned account and permissions.

Responsibilities include:

- Signing in to the platform.
- Viewing permitted application information.
- Accessing their own account details.
- Updating permitted personal information.

Standard Users cannot perform administrative user management activities.

## 4. Permissions Matrix

The following matrix illustrates the proposed permissions associated with each AccessHub role.

| Permission | Super Administrator | Organisation Administrator | Standard User |
|---|---|---|---|
| View user records | Yes | Yes, within assigned organisation | Own account only |
| Create user accounts | Yes | Yes | No |
| Update user accounts | Yes | Yes, within assigned organisation | Permitted own details only |
| Deactivate user accounts | Yes | Yes, within assigned organisation | No |
| Assign user roles | Yes | Yes, within assigned organisation | No |
| Manage platform settings | Yes | No | No |
| Manage organisation settings | Yes | Assigned organisation only, where permitted | No |

**Note:** This matrix represents the proposed access model for the fictional AccessHub platform. It is intended to illustrate role and permission documentation rather than describe a verified implementation.

## 5. Assigning a User Role

Organisation administrators can assign an available role when creating or updating a user account.

### Prerequisites

Before assigning a role:

- Sign in to AccessHub.
- Ensure that your account has role management permissions.
- Identify the user account that requires a role assignment.
- Determine which role is appropriate for the user's responsibilities.

### Procedure

1. Navigate to **User Management**.
2. Search for the required user.
3. Open the user's account details.
4. Select **Edit**.
5. Locate the **User Role** field.
6. Select the appropriate role.
7. Review the selected role.
8. Select **Save Changes**.

**Expected result:** The user's assigned role is updated.

The permissions associated with the new role determine which application features the user can access.

## 6. Reviewing User Permissions

To review a user's assigned role:

1. Open **User Management**.
2. Search for the required user.
3. Open the user's account details.
4. Locate the assigned role.
5. Review the role information.

Use the permissions matrix in this guide to understand the access associated with each role.

## 7. Access Restrictions

Users may be unable to access certain application features because of their assigned roles.

Common access restrictions include:

- Standard users cannot create or deactivate other user accounts.
- Organisation administrators cannot manage platform-level settings.
- Organisation administrators are restricted to users within their assigned organisation.
- Users cannot access administrative functions unless their assigned role permits them.

If a user requires additional access, contact an authorised administrator.

## 8. Best Practices for Role Management

Follow these practices when managing user roles:

- Assign roles according to job responsibilities.
- Grant only the permissions required to perform assigned tasks.
- Review role assignments periodically.
- Remove unnecessary access when responsibilities change.
- Verify the user's organisation before making access changes.
- Follow organisational security and access management policies.

## 9. Common Access Issues

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| User cannot access an administrative feature | Assigned role does not include the required permission | Verify the user's assigned role. |
| Administrator cannot find a user | User belongs to another organisation | Verify the organisation associated with the account. |
| User cannot update account information | The requested field is restricted | Contact an authorised administrator. |
| Role assignment is unavailable | Insufficient administrative permissions | Contact a Super Administrator. |

## 10. Related Documentation

- AccessHub Product Overview
- Getting Started Guide
- Managing User Accounts
- Frequently Asked Questions
- Troubleshooting Guide

## 11. Document Information

| Field | Details |
|---|---|
| Document | Roles and Permissions Guide |
| Product | AccessHub |
| Document Type | User Guide |
| Version | 1.0 |
| Status | Portfolio Demonstration |
| Author | Priyanka Mat |

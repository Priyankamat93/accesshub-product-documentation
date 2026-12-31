# AccessHub — Managing User Accounts

## 1. Introduction

This guide explains how organisation administrators can manage user accounts in AccessHub.

It covers the process of viewing, searching, creating, updating, and deactivating user accounts.

The procedures in this document are based on the fictional product's proposed functionality.

## 2. Prerequisites

Before managing user accounts, ensure that:

- You have a valid AccessHub account.
- You are signed in to the application.
- Your assigned role includes user management permissions.
- You have the required information for the user account you want to manage.

**Note:** Standard users do not have administrative permissions to manage other user accounts.

## 3. Viewing User Accounts

To view existing user accounts:

1. Sign in to AccessHub.
2. Navigate to **User Management**.
3. Open the user directory.
4. Review the list of available user records.
5. Select a user to view the available account information.

**Expected result:** The application displays the user directory and the available information for the selected account.

## 4. Searching for a User

Use the search functionality to locate a specific user account.

### Procedure

1. Open **User Management**.
2. Locate the search field.
3. Enter the user's name or registered email address.
4. Submit the search.
5. Review the matching results.
6. Select the required user account.

**Expected result:** The application displays user records matching the search criteria.

**Tip:** Use the registered email address when you need to distinguish between users with similar names.

## 5. Creating a User Account

Organisation administrators can create user accounts for individuals who need access to the platform.

### Prerequisites

Before creating an account, obtain the following information:

- User's full name.
- Registered email address.
- Required user role.

### Procedure

1. Navigate to **User Management**.
2. Select **Add User**.
3. Enter the user's full name.
4. Enter the user's email address.
5. Select the appropriate user role.
6. Review the entered information.
7. Select **Create User**.

**Expected result:** The application creates the user account and displays a confirmation message.

### Validation considerations

The application should validate the following information:

| Field | Validation |
|---|---|
| Full name | A value must be provided. |
| Email address | A valid email address must be entered. |
| User role | An available role must be selected. |

If the submitted information is invalid, the application should display an appropriate validation message.

## 6. Updating User Information

Administrators can update the details associated with an existing user account.

### Procedure

1. Open **User Management**.
2. Search for the required user.
3. Select the user's account.
4. Open the account details.
5. Select **Edit**.
6. Update the required information.
7. Review the changes.
8. Select **Save Changes**.

**Expected result:** The updated information is saved and displayed in the user's account details.

**Important:** Review the changes before saving to avoid unintentionally modifying account information.

## 7. Deactivating a User Account

Administrators may need to deactivate accounts when users no longer require access to the platform.

### Procedure

1. Navigate to **User Management**.
2. Search for the required user.
3. Open the user's account details.
4. Locate the account status option.
5. Select **Deactivate Account**.
6. Review the confirmation prompt.
7. Confirm the action.

**Expected result:** The account status changes to inactive.

**Important:** Deactivation is different from permanent deletion. This guide assumes that deactivation retains the user record for administrative reference.

## 8. Common Issues

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| User not found | Incorrect search information | Verify the user's name or email address. |
| Unable to create account | Required information is missing or invalid | Review the entered information. |
| Unable to update account | Insufficient permissions | Contact an organisation administrator. |
| User management unavailable | Assigned role does not include the required permissions | Verify your assigned role. |
| Changes not saved | Validation error or application issue | Review the information and retry. |

## 9. Best Practices

When managing user accounts:

- Verify user information before creating an account.
- Assign roles according to the user's responsibilities.
- Review account details before saving changes.
- Confirm the correct user account before deactivation.
- Follow your organisation's access management procedures.
- Avoid sharing account credentials with other users.

## 10. Related Documentation

- AccessHub Product Overview
- Getting Started Guide
- Roles and Permissions
- Frequently Asked Questions
- Troubleshooting Guide

## 11. Document Information

| Field | Details |
|---|---|
| Document | Managing User Accounts |
| Product | AccessHub |
| Document Type | User Guide |
| Version | 1.0 |
| Status | Portfolio Demonstration |
| Author | Priyanka Mat |

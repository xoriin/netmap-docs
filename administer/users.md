---
title: Users
sidebar_position: 3
keywords: [admin, users, accounts, password reset, unlock, force logout, 2FA]
---

# Users

**Admin → Users** is where you create accounts, change roles, and reset or sign out users. You need `user_manage`.

## Summary

- **Sign-In Security** is a ring of users split into **Two-factor**, **SSO only** and **Password only**, with the share using two-factor authentication in the centre.
- The **Users** card shows how many accounts are active and disabled, **Two-factor** shows how many use it, **SSO accounts** counts users who signed in through OIDC, and **Password only** counts users with neither.
- **Users by Role** ranks the roles by how many users hold each one.

## Add A User

1. Select **Add user**.
2. Enter a **Username** (3 to 80 characters) and a **Password** of at least 12 characters.
3. Optionally enter an **Email**, which password reset emails need.
4. Choose a **Role**, and clear **Active straight away** if the account shouldn't sign in yet.
5. Save the new user.

## Find A User

The **Users** list shows each person's **User**, **Role**, **Sign-in** and **Status**. Search by name or email, or filter by role and status. **Sign-in** shows whether the account uses a password or SSO, with a **2FA** pill when two-factor authentication is on.

## Manage A User

Select a user to open **User Details**. Change the **Email** or **Role**, then select **Save changes**. Nothing changes until you save, and **Cancel** puts the old values back.

The other actions in the panel take effect on their own:

| Action | What it does |
|---|---|
| **Password** | **Reset** sets a new password of at least 12 characters. For an account with no password, **Set** adds one beside single sign-on. |
| **Two-factor** | **Reset** turns off two-factor authentication. Shown to SuperAdmins when the user has it on. |
| **Sign-in lock** | **Unlock** clears failed sign-in attempts. |
| **Sessions** | **Sign out** ends the user's sessions on every device. |
| **Photo** | Add, change or remove a PNG, JPEG or WebP image of up to 2 MB. |
| **Audit history** | **View** opens the user's activity in [Security And Audit](./security-and-audit.md). Needs `audit_view`. |
| **Disable account** | Blocks sign-in and keeps the user's history. NetMap asks first. **Enable** lets them sign in again. |

For an account that uses single sign-on, hover over the sign-in note under the username to see the last SSO sign-in.

## What Each Action Affects

Resetting a password or two-factor authentication signs the user out everywhere. After a password reset, a notification tells you whether NetMap emailed the user. No email is sent if the user has no address, or if `APP_URL` and an enabled email notification method aren't set up.

**Sign out** ends sessions but leaves API keys working. Disabling an account stops both its sessions and its API keys, and role changes apply to both on the next request.

## Limits For Delegated User Managers

If you have `user_manage` but aren't a SuperAdmin, you can't create SuperAdmins or change, reset, disable or sign out an existing SuperAdmin. Only a SuperAdmin can reset another user's two-factor authentication. See [Permissions](./permissions.md#superadmin-only-actions).

## Related Pages

- [Groups And Roles](./groups.md)
- [Two-Factor Authentication](./two-factor-authentication.md)
- [OIDC SSO](../configuration/oidc-sso.md)

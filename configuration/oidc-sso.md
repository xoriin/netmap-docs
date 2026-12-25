---
title: OIDC SSO
sidebar_position: 4
keywords: [OIDC, SSO, authentication, PKCE]
---

# OIDC SSO

NetMap supports generic OpenID Connect Authorization Code + PKCE login beside local authentication. OIDC is configured by a SuperAdmin and should be tested before it is required for users.

## Provider Prerequisites

Create a confidential OIDC client with:

- a redirect URI exactly matching NetMap's callback URL;
- `openid` plus the profile and email scopes you need;
- a client secret stored in a secret manager or a `*_FILE` secret file; and
- a provider JWKS endpoint that NetMap can reach from the container.

Set the public callback URL in the provider and in `OIDC_REDIRECT_URL`. It must use the same scheme and host users use to open NetMap.

## Configure OIDC

Environment settings provide a baseline:

```dotenv
OIDC_ENABLED=true
OIDC_ISSUER=https://id.example.com/realms/netmap
OIDC_CLIENT_ID=netmap
OIDC_CLIENT_SECRET=<client-secret>
OIDC_REDIRECT_URL=https://netmap.example.com/api/v1/auth/oidc/callback
OIDC_SCOPES="openid profile email"
OIDC_PROVIDER_NAME=Company SSO
OIDC_AUTO_PROVISION=false
OIDC_LINK_BY_EMAIL=false
OIDC_ALLOW_UNVERIFIED_EMAIL=false
OIDC_MFA_POLICY=local_totp
```

The issuer is the provider's base URL, for example `https://accounts.google.com` for Google. If you paste the discovery document URL (ending in `/.well-known/openid-configuration`), NetMap uses the base URL from it.

SuperAdmin-managed settings in Admin → Security → Single Sign-On override environment values for managed fields. The client secret is encrypted with `MASTER_KEY` and is write-only after saving. Do not expect it to be returned by the settings API.

## Example: Google

You need a Google account that can use the [Google Cloud console](https://console.cloud.google.com/), and a NetMap address that starts with `https://` and uses a real domain name, such as `netmap.example.com`. Google doesn't accept an IP address or a made-up ending such as `.local` or `.lan`. The address doesn't have to be reachable from the internet. For testing on the same computer, Google also accepts `http://localhost`.

**In Google**

1. Create a project, or choose an existing one.
2. Set up the OAuth consent screen. Choose **Internal** to allow only your Google Workspace organisation, or **External** for any Google account. NetMap only asks for a person's name, email and profile, so you don't need to add test users.
3. Create an OAuth client with the type **Web application**.
4. Under **Authorized redirect URIs**, add your NetMap address followed by `/api/v1/auth/oidc/callback`, for example `https://netmap.example.com/api/v1/auth/oidc/callback`. It must match exactly, including `https` and with no slash at the end.
5. Copy the client ID and client secret.

**In NetMap**, go to Admin → Security → Single Sign-On and enter:

| Field | Value |
|---|---|
| **Provider name** | `Google` |
| **Issuer URL** | `https://accounts.google.com` |
| **Client ID** | The client ID from Google |
| **Client secret** | The client secret from Google |
| **Redirect URL** | The same address you gave Google. Leave it empty to use the address built from `APP_URL`. |
| **Scopes** | `openid profile email` |

Save, then select **Test provider**. When every check passes, turn on **Enable "Continue with SSO" on the login screen** and save again.

Decide who can sign in. **External** lets any Google account reach NetMap, so before you turn on **Auto-provision new users on first SSO sign-in**, set **Allowed email domains** to your own domain. Don't use `gmail.com` there, because it lets in anyone with a Gmail address. With auto-provision off, people need an existing NetMap account: they link it from [Profile](../using-netmap/profile.md#single-sign-on), or you turn on link by email.

Google doesn't send group membership when people sign in, so set roles in NetMap instead of using role mappings.

## Test Before Enabling Required SSO

1. Configure the issuer, client, callback, and scopes.
2. Use the provider-test action in Admin → Security → Single Sign-On.
3. Open a private browser window and complete a real sign-in.
4. Confirm the expected existing account is linked or that auto-provisioning creates the intended default role.
5. Confirm the audit log records the sign-in and account-link/provision event.
6. Keep a local SuperAdmin recovery login available.

Enable **Require SSO** only after the provider test passes and an active SuperAdmin exists. Non-SuperAdmin local login is then restricted, but SuperAdmin local login remains the emergency recovery path.

## Linking And Provisioning

NetMap links an account by `(issuer, subject)` first. With `OIDC_AUTO_PROVISION=true`, an otherwise unmatched identity can create a local account with `OIDC_DEFAULT_ROLE`. Users can also link their own account from [Profile](../using-netmap/profile.md#single-sign-on).

### Link By Email

With link by email on, a first SSO sign-in can attach to an existing NetMap account with the same provider-verified email. Admin accounts and accounts with two-factor authentication are never linked this way, and disabled accounts are never linked.

| Installation | Default |
|---|---|
| New installation | Off |
| Upgrade with SSO already configured | Kept on, with a SuperAdmin security notice |

Settings in `.env` or `/etc/netmap/netmap.env` are honoured on upgrade, so an explicit `OIDC_LINK_BY_EMAIL=false` stays off.

When link by email is off, signing in with an email that an unlinked account already uses is refused with the same generic "no linked account" message as any unknown identity. NetMap does not create a second account and does not reveal that the email is in use.

### Acknowledge The Security Notice

If you keep link by email on deliberately, a SuperAdmin can select **I understand, keep it on** in Admin → Security → Single Sign-On. The notice is hidden and the settings show who acknowledged it and when. It returns automatically if the issuer, client ID or link-by-email setting changes. The startup log warning is not affected.

The default role must never be SuperAdmin. Use explicit, reviewed role mappings for elevated access.

## Two-Factor Authentication With SSO

SSO does not bypass NetMap two-factor authentication. After the provider sign-in, users who have two-factor authentication on, or whose role requires it, enter their NetMap authenticator code or set one up. To rely on the provider's own MFA instead, set `OIDC_MFA_POLICY=trust_idp`; any other value uses the default, `local_totp`.

## Claims And Roles

Role claim mapping is opt-in. Configure the group claim and mappings only after confirming the provider's actual token shape. Local roles win by default; enabling provider-managed roles allows claims to change non-SuperAdmin roles. Local SuperAdmins are protected from claim-based downgrade.

Relevant settings include `OIDC_GROUP_CLAIM`, `OIDC_ROLE_MAPPINGS`, `OIDC_MANAGE_ROLES`, `OIDC_DEFAULT_ROLE`, and `OIDC_ALLOW_SUPER_ADMIN`.

## Security Behaviour

- State, nonce, and PKCE verifier records are single-use and time-limited.
- The browser transaction is bound to a SameSite=Lax `netmap_oidc_txn` cookie so the cross-site top-level callback can complete.
- ID tokens are checked against the issuer, audience, authorized party when applicable, nonce, expiry, JWKS, and asymmetric signing algorithms.
- Provider access and refresh tokens never reach the SPA; successful login issues the normal NetMap session cookies.
- Callback failures redirect to the login page with a user-facing error code.

## Troubleshooting

- **Provider button missing:** check `OIDC_ENABLED`, managed settings, and whether the provider test passed.
- **Redirect URI error:** compare the provider URI and `OIDC_REDIRECT_URL` character for character, including scheme, host, port, and path.
- **State or nonce error:** retry in a fresh window and check that the reverse proxy preserves cookies and `X-Forwarded-Proto`.
- **Email link did not occur:** the server log (Admin → Logs) gives the reason. Admin and two-factor accounts link only from their Profile; otherwise verify the email claim is verified and that the issuer/subject is not already linked to another account.
- **Unexpected role:** disable provider-managed roles, review the claim mapping, and restore the local role from Admin.
- **No OpenID discovery document (HTTP 404):** the provider was reached but the issuer URL is wrong. Use the provider's base URL, not its sign-in or token endpoint.
- **Provider unreachable:** test issuer discovery and JWKS reachability from inside the NetMap network namespace.

## API Endpoints

- `GET /api/v1/auth/oidc/status`
- `GET /api/v1/auth/oidc/login`
- `GET /api/v1/auth/oidc/callback`
- `GET /api/v1/admin/oidc-settings`
- `PUT /api/v1/admin/oidc-settings`
- `POST /api/v1/admin/oidc-settings/test`
- `POST /api/v1/admin/oidc/link-by-email/acknowledge`
- `GET /api/v1/auth/me/identities`
- `POST /api/v1/auth/me/identities/link`
- `DELETE /api/v1/auth/me/identities/{identity_id}`
- `POST /api/v1/auth/me/email/sso`

## Related Pages

- [First-Run Setup and Authentication](../installation/first-run-and-authentication.md)
- [Authentication Problems](../troubleshooting/authentication-problems.md)
- [Security Overview](../security/index.md)
- [Secrets Management](../security/secrets-management.md)

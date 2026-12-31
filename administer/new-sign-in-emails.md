---
title: New Sign-In Emails
sidebar_position: 4
keywords: [new device, sign-in alert, security email, login notification]
---

# New Sign-In Emails

NetMap can email a user when their account signs in from a browser it has not seen before, or from a country the account has not been used in before. The email lists the sign-in type, the browser and system (for example "Safari on iPhone"), the location with its IP address, and the time. A sign-in that is new in both ways sends one email.

## Sign Out The Device From The Email

**Sign out this device** opens a NetMap page that asks you to confirm, because some mail scanners open links by themselves. It ends that one sign-in and forgets the browser, so your other devices stay signed in and a later sign-in from it sends another email. You don't need to be signed in to use it.

If you didn't recognise the sign-in, change your password as well. That signs out every device.

- The button needs `APP_URL`, as password reset links do, and only works where you can reach NetMap. Without `APP_URL` the email tells you to change your password instead.
- The link lasts as long as a sign-in does (`REFRESH_TOKEN_DAYS`). Treat it like a reset link and don't share it.
- Accounts without a NetMap password are told to secure their account with the single sign-on provider.

## How A Device Is Recognised

At each sign-in NetMap sets a long-lived `netmap_device` cookie in the browser and stores only a hash of it against the account. A later sign-in from the same browser is recognised and sends nothing.

- The first browser an account signs in from is remembered without an email, so new accounts, and every account on its first sign-in after upgrading to 1.8.0, are not emailed.
- Clearing cookies, a private window or a different browser counts as a new device.
- Several accounts can share one browser; each account remembers it separately.
- NetMap keeps the 50 most recently used browsers per account.

Emails need an email address on the account and a working account email server (the first enabled SMTP method under [Notifications](./notifications.md)). Without either, sign-in works as normal and nothing is sent. Sending happens in the background, so a slow or failing mail server never delays sign-in.

## How The Country Is Found

The country comes from a file inside NetMap, so no address is sent to another service. It is updated with NetMap releases. Data by [DB-IP](https://db-ip.com).

- It is a best guess. A VPN or mobile network can show the wrong country.
- Addresses on your own network show as **Local network** and never count as a new country.
- If an account has only signed in from your own network, its first sign-in from outside sends an email.
- Countries of the browsers NetMap already knows count as seen when you upgrade.
- Only sign-ins are checked, not later activity in a session that is already signed in.
- **Behind a reverse proxy**, set `TRUSTED_PROXY_IPS` (see [Reverse Proxy](../installation/reverse-proxy.md)). Otherwise NetMap sees only the proxy's address and cannot tell the country.

## Turn It On Or Off

- **For everyone (SuperAdmin):** **Admin → Security → Sign-In Alerts → Email users when they sign in from a new device or country**. On by default.
- **For yourself:** **Profile → Preferences → New sign-in emails**.

## Audit Events

| Event | Meaning |
|---|---|
| `auth.new_device_notice` | A new-device email was queued for an account; the detail lists the browser, IP address and country |
| `auth.new_country_notice` | The same, for a known browser in a new country |
| `auth.device_signed_out_by_link` | A device was signed out with the button in an email |
| `admin.new_device_alerts_changed` | A SuperAdmin turned the emails on or off for everyone |

## Use The API

- `PATCH /api/v1/auth/me` with `{"new_device_alerts": false}` turns them off for your account; `GET /api/v1/auth/me` returns the current value.
- `PUT /api/v1/admin/settings` with `{"new_device_alerts_enabled": false}` turns them off for everyone (SuperAdmin).

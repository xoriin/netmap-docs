---
title: Logs
sidebar_position: 12
keywords: [admin, logs, application log, traceback, diagnostics, troubleshooting]
---

# Logs

**Admin → Logs** shows NetMap's own recent log entries, so you can see what the server is doing without shell access to the container. You need `diagnostics_view`.

Events your firewall sends to NetMap aren't in this list. They're in **Security**; on a computer, **Firewall events** at the top of the list takes you there if you have `security_view`.

## Read And Filter Entries

- Filter by **Level** (the level you pick and above), **Source** (such as `monitors`, `discovery`, `snmp`, `auth` or `syslog`), **Text** in the message, logger or exception, and a **Since** and **Until** time under **Any time**. On a phone, all but the text search are behind **Filters**. Times are shown in your browser's time zone.
- New entries appear automatically every few seconds. Select **Pause** to stop following them and **Resume** to continue.
- Select **Load older** below the list to page back through earlier entries.
- Select a row to read its full message, date and logger. Rows marked **Traceback** also show the stored traceback.

## What Is Kept

Entries include service start-up, monitor misses, monitor and device status changes, discovery and SNMP problems, and configuration changes. NetMap keeps them in memory only: the newest 5,000 by default, and the list starts empty after a restart. When older entries have been dropped to make room, the view shows **Some entries were dropped**. Passwords, tokens, keys, cookies and the password in a URL are replaced with `[REDACTED]` before an entry is stored.

For longer history, read the container log instead (see [Logging](../operations/logging.md)). Administrators can change how many entries are kept and the lowest level stored with the `APP_LOG_*` settings in the [Configuration Reference](../configuration/configuration.md).

## Related Pages

- [Logging](../operations/logging.md)
- [System](./system.md)
- [Permissions](./permissions.md)

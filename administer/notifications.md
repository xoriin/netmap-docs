---
title: Notifications
sidebar_position: 8
keywords: [admin, notifications, methods, email, ntfy, Telegram, Slack, Apprise, email branding]
---

# Notifications

**Admin → Notifications** is where you set up the notification methods used by alert rules, reservation reminders and scheduled discovery, and the look of NetMap's emails. You need `notification_manage`.

## Summary

The tab opens with **Deliveries, Last 14 Days**, showing sent and failed deliveries per day, beside the **Methods**, **Active**, **Sent, 14 days** and **Failed, 14 days** cards. **Notification Methods** shows each method's sends per day, beside **Methods by Type** and **Recent Failures**.

## Notification Methods

Create a named method, test it, and only then attach it to rules. The built-in choices are ntfy, Telegram, Signal, SMTP email, Discord, Slack, Gotify, Pushover, Google Chat, generic JSON webhooks and custom Apprise URLs. An Apprise URL can reach other services, such as Matrix, Mattermost, Webex Teams, Opsgenie, PagerDuty and SMS gateways.

Secrets in a method are encrypted, never shown again after saving, and kept out of logs. Check which rules use a method before you edit, disable or delete it.

For SMTP email, port 465 is always encrypted from the start, whatever **Use STARTTLS** says. On other ports, such as 587, leave **Use STARTTLS** on unless your mail server does not support it.

Provider errors, TLS or credential failures, blocked private targets and disabled methods are recorded as failed deliveries. Webhook targets follow NetMap's private-target controls.

## Monitoring Warnings

NetMap can email you when its own checks stop, because down alerts may not be sent while that lasts. This is off by default, and only SuperAdmins can change it.

Turn on **Send an email when NetMap stops checking devices** to use it. The email:

- Is sent when checks have been stopped for more than 10 minutes, so a restart or a short delay does not send one.
- Goes to every active email method, at most once every 6 hours.
- Lists the affected status page items and when each was last checked.

It does not mean a device is down. Down alerts come from your [alert rules](alerts.md) and are not affected by this setting.

## Email Branding

SMTP alerts and account emails, such as password resets, welcome emails and [new sign-in emails](./new-sign-in-emails.md), are sent as HTML with a plain-text copy. Account emails use the first enabled SMTP method.

A SuperAdmin sets their look under **Email Branding**:

- the Login banner or clean stripe template;
- brand name, accent colour, installation URL and footer text;
- an optional PNG, JPEG or WebP logo of up to 256 KB; and
- whether to include the support email and URL from [System](./system.md).

The brand name is also the sender name people see in their inbox. If you leave it empty, emails use the application name from [System](./system.md). The sender address is the **From address** of the SMTP method.

A live preview shows the real email before you save. The default NetMap logo is linked from the public NetMap repository, so mail clients never contact your installation, while an uploaded logo is attached to each email. Security wording, reset-link expiry guidance and the email layout are fixed.

## Related Pages

- [Alerts](./alerts.md)
- [Create An Alert Rule](../guides/create-alert-rule.md)
- [Automation API Guide](../api/guides/automation.md)

---
title: Security Events
sidebar_position: 9
keywords: [security, syslog, firewall, events]
---

# Security Events

The Security workspace is the broad firewall/syslog search surface. It is separate from topology's selected-device activity view and stores events in `firewall.db` so log volume does not lock the main inventory database. Viewing requires `security_view`; filtered export requires `firewall_export`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/screenshots/use-netmap/security-events/security-events-dark.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/screenshots/use-netmap/security-events/security-events-light.png" alt="The Security events table, with syslog or firewall rows from syd-fw-01.contoso.local and an Auckland or London address." width="800">
  </picture>
  <figcaption>The Security events table for Contoso Ltd.</figcaption>
</figure>

## Ingestion

Configure a firewall or router to forward its firewall events by syslog to the NetMap host and the enabled listener. Other syslog messages are counted as unparsed and not stored; see [Syslog](../configuration/syslog.md). Defaults are UDP `1514` and TCP `1514`; bridge mode requires publishing both protocol ports, while host mode binds them directly. UDP is lightweight but lossy; TCP provides a persistent stream with a configured connection limit. Messages are capped by `SYSLOG_MAX_LINE_BYTES` (default 8192), and `SYSLOG_MAX_TCP_CONNECTIONS` limits concurrent TCP senders.

`SYSLOG_SENDER_ALLOWLIST` accepts sender IPs/CIDRs. Rejected senders are logged as rejected, including the proxy/trusted-client interpretation where configured. Restrict the allowlist to expected devices and test with a single sender before broadening it.

NetMap accepts common RFC-style and firewall log formats. Parsed fields include timestamp, source/destination addresses and ports, action, protocol, interface, rule, and reason. Unrecognised messages remain available as raw logs rather than being discarded.

## Traffic Mix And Top Sources

The workspace opens with **Traffic Mix** and **Top Sources** beside the **Stored events**, **Received packets**, **Unparsed packets**, and **Denied senders** cards. Both charts use the events currently loaded in the table, so they follow your filters and live events. **Traffic Mix** splits them into **Blocked** (block, deny, reject, or drop actions), **Passed** (pass, allow, or accept), and **Other**, with the blocked share in the ring. **Top Sources** ranks the five source IPs with the most events and shows how many of each were blocked.

## Event List

The timeline above the list shows the loaded events over time, coloured by result. Each row shows the time, result, source, destination, service, interface and rule. Blocked events have a red edge. The service is the usual one for the destination port, so **HTTPS** means port 443, not that NetMap inspected the traffic.

NetMap describes each address with the first of these that fits:

| Address | Shown as |
|---|---|
| A device in NetMap | its name and icon |
| Has a DHCP lease, IP reservation or recorded public address | that name and where it came from |
| Inside your network but not known | **Not in NetMap**, marked in amber |
| On the internet | **Internet** and the country the address is registered in |
| Broadcast, multicast and similar | a label saying so |

Countries are looked up inside NetMap, so no addresses are sent out.

Select a row to open its details. They start with a sentence saying what happened, then compare both ends (device, address, port, and network), list the rule, interface, and how many loaded events came from the same source, and end with the raw log. From there you can show a device on the map, add an unknown address as a device (requires `topology_write`), filter by the source or rule, or copy the log. NetMap never adds devices from logs by itself, because the source address in a log can be faked.

Select an address, result, port, interface or rule in a row to filter by it.

## Search And Filters

Search raw text with full-text matching or combine structured filters for address, port, protocol, action, interface, rule, reason, and time range. The FTS5 mirror indexes `firewall_events.raw_log`; field filters continue to use the parsed columns. Saved searches are named filters owned by the creating user; apply or delete them from the workspace.

## Live Events And Device Correlation

The live stream uses an authenticated WebSocket and reconnects when the connection drops, subject to `SYSLOG_WS_MAX_CONNECTIONS`; after reconnecting it reloads the event list so events received while offline are not missed, and the topbar shows whether the stream is connecting, connected, reconnecting, or paused. With **Auto-scroll** on, the table follows new events to the top. While an event is open, the list stays where it is so you can read it. Event table columns can be resized by dragging their dividers; widths are remembered per browser, and **Reset columns** (or double-clicking a divider) restores the default layout.

API-key authentication is intentionally not supported for this WebSocket; use a browser session or the polling API. Selecting a device activity view correlates events by the device IP and returns an isolated empty/error result if the firewall database is unavailable; it does not make topology perform a broad log aggregation.

## Export And Retention

Export the current filtered result as CSV or JSON with `firewall_export`; limits and active filters are included in the request. `FIREWALL_LOG_RETENTION_DAYS` controls retention (default 7). Cleanup deletes rows in committed batches, and FTS maintenance/rebuild runs after startup so large databases do not delay health checks. Plan disk space for raw logs plus the FTS index.

## Corruption Recovery

Schema-level corruption of `firewall.db` triggers controlled disposal, removal of the firewall database/WAL/SHM sidecars, and recreation. FTS shadow-table corruption is handled separately by rebuilding the FTS index without deleting the main event table. Treat automatic recovery as data loss for unrecovered raw events; restore from an external backup when required.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| no events arrive, **Unparsed packets** rising | messages are not firewall events NetMap can read | check the last dropped message in **Admin → System** and send firewall logs |
| no events arrive | listener disabled, wrong port/protocol, firewall, or bridge mapping | check `SYSLOG_*`, publish ports, and inspect container logs |
| sender rejected | allowlist excludes its address or proxy trust is wrong | correct the CIDR/forwarded-client configuration |
| fields are empty | unsupported sender format | retain/search the raw log and add a parser mapping if supported |
| search is slow/incomplete | FTS maintenance or index corruption | check startup logs and allow the rebuild to finish |
| live stream disconnects | WebSocket limit, proxy upgrade, or expired session | verify proxy WebSocket support and reconnect with a browser session |
| `403` | missing `security_view`/`firewall_export` | update the role or API-key owner permissions |

## API Equivalents

- `GET /api/v1/syslog/status`
- `GET /api/v1/syslog/events`
- `POST /api/v1/syslog/addresses`
- `GET/POST /api/v1/syslog/searches`
- `DELETE /api/v1/syslog/searches/{search_id}`
- WebSocket live stream (browser session authentication)

## Related Pages

- [Syslog](../configuration/syslog.md)
- [Search Syslog Events](../guides/search-syslog.md)
- [Ports](../reference/ports.md)

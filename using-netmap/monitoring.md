---
title: Monitoring
sidebar_position: 7
keywords: [monitoring, health, service checks, HTTP monitors]
---

# Monitoring

Monitoring has **Devices**, **Endpoints** and **Status pages** views. This page covers devices and their service checks; see [HTTP Endpoint Monitors](./endpoint-monitors.md) and [Status Pages](./status-pages.md) for the others. Changes need `monitoring_write`, and **Status pages** needs `status_page_manage`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/screenshots/use-netmap/monitoring/monitoring-devices-dark.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/screenshots/use-netmap/monitoring/monitoring-devices-light.png" alt="The Monitoring Devices view for Contoso Ltd, with syd-fw-01 Online, lon-ap-02 and bne-dc-ups-01 in Warning, and akl-cam-yard-03 Offline." width="800">
  </picture>
  <figcaption>The Monitoring Devices view for Contoso Ltd.</figcaption>
</figure>

## Devices View

The Devices view lists your monitored devices with search, filters and pages, and opens a details window for each one with heartbeat history, service-check results, uptime, latency, packet loss, incidents and analysis. Each row shows the address, type, status, recent heartbeat, health over 24 hours and 7 days, latency, services and last check. Select a heading to sort by it. Drag a column divider to resize it, or double-click to reset all columns.

The view opens with **Fleet Health**, a ring of the devices matching your filters split into **Healthy**, **Unexpected**, **Unknown**, and **Paused**. Beside it are the **Monitored**, **Healthy**, **Unexpected**, **Avg RTT**, **Monitored ports**, and **Live ping** cards. Select **Healthy** or **Unexpected** to filter the table, **Monitored** to clear those filters, or **Monitored ports** to manage service checks.

Above the device table, **Highest Latency** ranks up to six devices by average RTT. **Devices by VLAN** counts every matching device by its VLAN, including **No VLAN** for unassigned devices. Both start as horizontal bars and follow the device table filters across all matching pages. Changing the table page does not change chart membership.

### Tags

Tags from Inventory show under each device name, and endpoint tags show under each endpoint name. The search box also finds tags. Select **Tags** in the toolbar and tick one or more to see rows that have any of them; **Clear tags** shows everything again. The filter works the same way on Endpoints.

### Chart Styles

Use the sliders icon in either chart header to change its style; see [Personal Chart Views](./chart-views.md). **Highest Latency** is a ranking, so it offers bars, columns, line, area, dot plot, number and data table, but not ring, pie, stacked bar, treemap or gauge. Hover or focus a mark to read its full label and value.

## Health Model

Health is observed versus expected, not a raw ping flag:

- `healthy` means checks meet the expected state;
- `unhealthy` means an expected-online device is failing;
- `unknown` means no reliable observation exists;
- `paused`/disabled/lifecycle states mean the device is not actively checked;
- an expected-offline device is healthy when it is offline intentionally.

Ping, attached service checks, manual status, expected status, monitoring pause, and lifecycle are combined by the server. Prefer the returned `health_status` rather than recomputing it in an integration.

## Controls And Fleet Data

Administrators can enable/disable global live ping monitoring and set the monitoring interval within the configured safe range. The interval runs from the start of one scheduled batch to the next: time spent checking devices and services counts toward it. A batch that takes longer than the interval finishes before the next starts; checks do not overlap. A per-device Pause/Resume control overrides normal checks and is visible in Inventory, Details, Overview, and Monitoring.

### Snooze Alerts

Use **Snooze alerts** in a device's or endpoint's details window to mute its alerts for **1 hour**, **4 hours**, **Until tomorrow** (8 AM your time) or **Until it recovers**. The last choice is offered while something is down. Checks keep running and the item still shows as down.

If it is still down when a timed snooze ends, you get one alert. If it recovered in the meantime, you get nothing. **Until it recovers** still sends the "back online" alert if you have a rule for it; endpoints have no such rule.

A snooze applies to everyone and includes the device's service checks. A crossed-out bell after the name marks a snoozed item; hover over it to see when it ends and who set it. Choose **End snooze now** to turn alerts back on early. Public status pages are not affected.

Snoozing a device needs topology write permission, the same as pausing it. Snoozing an endpoint needs monitoring write permission.

Favourites are per-user. Search and filters include health, expected/paused state, and favourites.

Users with monitoring write permission can run one device's enabled checks immediately with **Check now**, from the header of the device's details window (beside **Pause monitoring**) or from its service-check configuration. It runs the same status probe and service checks as a scheduled cycle for that device only, records normal history, and evaluates alert rules; it is unavailable while the device is paused or not active.

When you return to Monitoring, it shows the last data it loaded straight away and then refreshes. Fleet totals load before the device table, and a device that has never been checked shows no value rather than zero latency.

A device with no IP address that is not monitored by hostname is never probed: monitoring, live status, and service checks skip it and show it as Unknown.

## Monitor A Device By Hostname

Use this when a device's IP address changes, for example with DHCP or behind a load balancer. NetMap looks the hostname up before each check and follows it to the current address.

1. Open the device's details and double-click **Monitored by**. When adding a device, use the **Monitoring** section of the form.
2. Set **Monitor by** to **Hostname** and enter the name, preferably in full, such as `nas.home.lan`.
3. Select **Test lookup** to see the address NetMap finds, then save.

Ping, service checks and live status all use the address that was found. If the name has several addresses, NetMap tries up to three, IPv4 first. Lookups are reused for 30 seconds.

The saved IP address never changes by itself. Device details show the **Current address**; select **Save as IP address** to store it.

When a lookup fails, the device shows as Unknown, not offline, and its details window explains why. That time lowers its health percentage, because the device could not be checked. Use the lookup [alert rules](../guides/create-alert-rule.md) to be told about it.

NetMap uses the DNS settings of its container, so a name that works on your computer may not work there. If it doesn't, set `dns:` or `extra_hosts:` in your compose file, or use `network_mode: host`. Loopback, link-local and multicast addresses are refused.

## History, Baselines And Incidents

Heartbeat history shows sampled status and RTT over the selected range.

In the device details window, move the pointer along the heartbeat to enlarge each check and see its time, status, expected state, RTT and service results; click a check to keep its details open, use the left and right arrow keys to step through checks, and press Escape to close them. New checks animate in at the right-hand end as they arrive.

Uptime is the proportion of successful observations; latency and packet-loss values are calculated only from available samples.

Device analysis reports p50/p95, standard deviation, trend, and an anomaly score when enough samples exist; insufficient data is shown explicitly. Flapping detection identifies repeated state changes over the configured threshold. Incidents include start, end, duration, and longest outage when an outage has closed.

### Zoom The Response Time Chart

The **Response Time** chart in the device details window, endpoint details and an Overview favourite shows a dashed line at the average. It reads the time and RTT of the nearest reading under the pointer, or with the arrow keys.

- Scroll over the chart to zoom into part of the timeline.
- Drag to move along the zoomed timeline.
- Double-click, press Escape or select **Reset zoom** to return to the full range.

## Service Checks

Service checks are device-scoped and can be applied globally or to selected devices. TCP checks use a port or range; UDP checks report reachability limitations because many UDP services do not acknowledge arbitrary probes. HTTP/HTTPS device checks support method, path, expected status, redirects, TLS verification, timeout, and scope. Results show protocol, status, response time, and readable failure details. An HTTP/HTTPS response must finish within 20 seconds, or within the check's timeout if that is longer; a page that never finishes loading fails the check, so use a TCP check for it.

Each check has its own time limit, so one that gets stuck does not hold up the others. NetMap records it as failed, or **Unknown** for a device's own ping check, and names it in **Admin → Logs**. If device or endpoint checks stop finishing altogether, SuperAdmins see a **Monitoring needs attention** warning on every page until the checks run again.

Checks can be paused, resumed, edited, or deleted; history is retained according to monitoring retention settings.

The list can be kept in automatic alphabetical order or switched to manual order. Manual mode provides a drag handle on each row and stores the chosen sequence. Dragging shows a translucent copy and opens space at the prospective drop position.

### Monitoring Delays On Status Pages

Device, service and endpoint results reach status pages as their checks finish. If a result is overdue, its status shows **Unknown**, and the page says **Monitoring updates delayed**. A completed unsuccessful check still follows the normal down and retry rules.

If a delay lasts more than 2 minutes, NetMap logs it and shows **Monitoring needs attention** to SuperAdmins. To get an email as well, turn on **Monitoring Warnings** in [Notifications](../administer/notifications.md#monitoring-warnings).

### DHCP Checks

A DHCP check sends `DHCPINFORM` to UDP 67 and requires a matching `DHCPACK`. It never requests, renews, reserves, or releases a lease. The image grants only low-port bind capability for the UDP 68 reply. Microsoft DHCP commonly ignores an inform whose `ciaddr` is outside a served scope, so Docker bridge mode often needs `network_mode: host`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| device is up but shows offline | it does not answer ping, and TCP ports 80, 443, 22, 8080 and 8443 are closed or blocked | allow ping from NetMap to the device. An open DNS port (53) does not count, because some firewalls answer it for every address |
| device appears offline while intentionally down | expected status is online or monitoring is not paused | set expected offline or pause monitoring |
| all ping checks fail in a container | missing `CAP_NET_RAW` | verify image capabilities and host/network permissions |
| hostname lookup fails | the container uses different DNS servers from your computer | use the full name, or set `dns:` or `extra_hosts:` in the compose file |
| DHCP check fails on Windows Server | `ciaddr` is outside the served scope or bridge networking hides the route | test with host networking and a matching scope |

For endpoint failures, see [Endpoint History And Troubleshooting](./endpoint-monitors.md#endpoint-history-and-troubleshooting).

## Use The API

- `GET /api/v1/monitoring/summary`
- `GET /api/v1/monitoring/devices`
- `GET /api/v1/monitoring/devices/{device_id}/history`
- `GET /api/v1/monitoring/devices/{device_id}/analysis`
- `POST /api/v1/monitoring/devices/{device_id}/check`
- `GET/POST /api/v1/monitoring/service-checks`
- `PUT/DELETE /api/v1/monitoring/service-checks/{target_id}`
- `GET/PUT /api/v1/monitoring/service-checks/order-config`

## Related Pages

- [HTTP Endpoint Monitors](./endpoint-monitors.md)
- [Status Pages](./status-pages.md)
- [Configure Service Checks](../guides/configure-service-checks.md)

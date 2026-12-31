---
title: Device Details
sidebar_position: 5
keywords: [devices, details, inventory, monitoring]
---

# Device Details

The device details view is the record-level editor used from Overview, Inventory, Topology, Monitoring, IPAM, and Security. The same device record is shared by those workspaces, so an edit is visible everywhere after refresh.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/screenshots/use-netmap/device-details/device-details-core-switch-dark.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/screenshots/use-netmap/device-details/device-details-core-switch-light.png" alt="Device details for syd-core-sw-01.contoso.local, a core switch at 10.10.90.2 in Sydney HQ Mgmt, shown as Online." width="800">
  </picture>
  <figcaption>Device details for syd-core-sw-01.contoso.local.</figcaption>
</figure>

## Open And Edit A Record

Select a device row, node, result, or linked IP. Users with `topology_write` can double-click an editable value, type a replacement, then press Enter or leave the field to save. Escape cancels. Read-only users see values but no edit affordance.

The **Hostname**, **IP address** and **MAC address** fields have a copy button beside them, in Inventory and in the Topology details panel. Clicking it copies the value and briefly shows a check mark; it works for read-only users and on plain-HTTP installs too.

Delete is irreversible and requires confirmation.

## Identity And Classification Fields

The form and details view support:

| Field | Guidance |
|---|---|
| Display name | Friendly label shown in lists and topology; may be blank when hostname/IP is available. |
| Hostname | DNS name or local host label; keep it distinct from display name when both are useful. |
| IP address | A valid IPv4 or IPv6 address; it is used for monitoring and security-event correlation. |
| MAC address | Normalised hardware address when known; discovery may populate it. |
| Vendor / OS | Free-text enrichment displayed in inventory and details. |
| Device type / icon | Built-in or custom type; the selected type supplies the default icon. |
| Status | Manual seed value (`online`, `offline`, `warning`, or `unknown`); monitoring can provide the observed state. |
| Lifecycle | `planned`, `active`, `retired`, or `ignored`; non-active records are not treated as active outages. |

Health is resolved from observed state, expected status, monitoring pause, and lifecycle. Do not interpret the raw manual status as the final health badge. An expected-offline device is intentional; a paused, retired, or ignored device is not actively monitored.

## Connect With SSH Or RDP

The **Connect** line opens a client on your own computer. NetMap is not part of the connection, and it never asks for or stores the password.

- **SSH** opens your computer's SSH client. The copy button beside it copies the command, for example `ssh -p 2222 admin@192.168.1.40`, if your browser has no SSH client set up.
- **RDP** downloads a small `.rdp` file that opens in Remote Desktop.

NetMap checks ports 22 (SSH) and 3389 (RDP) when you open the details, and shows a button only for a port that answers. If neither does, there is no **Connect** line. Users with `topology_write` can change this with the settings button on the same line, or **Remote access** at the bottom of the details when the line is hidden: turn SSH or RDP on or off, and add a username or a different port. NetMap then checks the ports you saved. The check runs from the NetMap server, so a device that only your own computer can reach has no buttons. Read-only users can use the buttons but not change the settings.

A device monitored by hostname connects by that hostname. Other devices use the IP address.

## Organisation And Enrichment

Assign a VLAN/group explicitly or leave it unassigned. A topology group label can also be inferred from relationships; inference does not create an explicit group assignment. Assign a location/site to include the device in site filters. Subnet accepts CIDR notation.

Tags are comma-separated values and notes are free text. An SNMP profile can be selected for eligible enrichment; credentials remain protected by the profile and are not shown in the device record.

## Monitoring And Favourites

Pause or resume monitoring from the details header. Paused devices show a paused state rather than an outage and do not receive normal checks. To keep checking but mute alerts, use the bell on the **Status** row; see [Snooze Alerts](monitoring.md#snooze-alerts). Favourites are per-user and affect the Overview favourites list only; favouriting never changes monitoring or inventory data.

## Activity And SNMP ARP Enrichment

The Activity tab is available to users with security-event permission. It shows how many firewall events in the last 24 hours were passed or blocked, then the latest ones, each with the other address, the direction, the port and the time. The same event several times in a row is shown once with a count, such as **×5**. A firewall-database failure does not affect the rest of the device view. With an SNMP profile, **SNMP ARP preview** lists proposed field changes without writing them. Review the current and suggested values, then choose **Apply updates**; no-change previews are safe to dismiss.

Refresh Inventory after applying enrichment.

## Delete A Device

Use Delete only after checking topology links, monitoring history, observations, reservations, and security references. The API performs the supported relationship cleanup, but deletion removes the device record and cannot be undone through the UI. Export or record required information first.

## Troubleshooting State

- A stale badge may mean the monitoring refresh is still running; compare the last-check time in Monitoring.
- `unknown` means no reliable observation is available, not necessarily that the device is offline.
- `warning` indicates a partial or degraded check.
- Ping failures in a container can result from missing `CAP_NET_RAW`; verify the image capability and host networking requirements.
- Expected offline, paused, retired, and ignored records should not be treated as unexpected outages.

## Related Pages

- [Inventory](./inventory.md)
- [Monitoring](./monitoring.md)
- [Add A Device](../guides/add-device.md)
- [Import Devices](../guides/import-devices.md)
- [Security Events](./security-events.md)

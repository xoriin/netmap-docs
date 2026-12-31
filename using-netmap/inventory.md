---
title: Inventory
sidebar_position: 4
keywords: [inventory, devices]
---

# Inventory

Inventory is the searchable table of every device NetMap knows about. Any signed-in user can view it; creating, editing, importing, bulk editing and deleting need `topology_write`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/screenshots/use-netmap/inventory/inventory-devices-dark.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/screenshots/use-netmap/inventory/inventory-devices-light.png" alt="The Inventory device table for Contoso Ltd, including the core switch, firewall, an offline Auckland camera, a London access point in warning, and a UPS in warning." width="800">
  </picture>
  <figcaption>The Inventory device table for Contoso Ltd.</figcaption>
</figure>

## Workspace Tour

The header contains the device total and refresh state. The toolbar provides group/VLAN, location, type and status filters, a star that shows favourites only, search, and **+ Device**. The arrow beside **+ Device** holds **Import from a file** and **Scan the network**. When space is short, such as with a device open, the filters fold into one **Filters** button that shows how many are on. The **×** button clears every filter. The grid shows identity, health, type, group/VLAN, location, and monitoring information; select a row to open its overview drawer. Pagination, page size and sort order are local browser preferences.

## Search, Filters And Sorting

Search matches rendered identity fields, including display name, hostname, IP address, MAC address, vendor, and operating-system text. Filters can be combined:

- Status uses resolved health (`online`, `offline`, `warning`, `unknown`) plus `paused` and `disabled`; expected-offline devices are not unexpected outages.
- Group/VLAN includes explicit assignments and inferred topology-group labels.
- Device type lists only types present in the current inventory and resets to “All types” if the selected type disappears.
- Location includes each site and an explicit `Unassigned` option.
- Favourites limits rows to devices favourited by the current user.

Click a sortable header to change direction. The column and direction you choose are remembered in this browser. IP columns use numeric address ordering rather than lexical string ordering.

## Typical Workflow

1. Open Inventory.
2. Search or filter the device list.
3. Select a device to inspect its details.
4. Edit fields when metadata is stale.
5. Use import for bulk onboarding.
6. Move to Topology when relationships or layout need attention.

## Columns And Selection

Drag a column divider to resize one column; your widths are saved in this browser. Double-click a divider to reset the defaults. Wide grids scroll sideways. While a device is open beside the list, the list shows only the columns that fit; your widths come back when you close it. Tick individual rows, or use the tick box in the table header to select every device on the page. While anything is ticked, the toolbar shows the bulk actions instead: **Select all** (every device matching the filters, on all pages), **Change**, **Enable**, **Disable**, **Delete**, and **×** to clear the selection. On a phone, the same actions are in the **Bulk** menu.

Bulk actions can assign a group/VLAN, device type, or location (including clearing a value), pause or resume monitoring, and delete devices. Every destructive operation asks for confirmation. Bulk edits require `topology_write`; deleting a device also removes or detaches related records according to the API device-delete rules.

## Details Drawer And Manual Editing

Selecting a row opens the device overview drawer. It includes health, heartbeat/RTT information, identity and metadata, favourite state, monitoring controls, and links to related security activity when the user has security permission. Double-click editable fields, press Enter to save, Escape to cancel, or leave the field to blur-save. Use [Add A Device](../guides/add-device.md) for the complete field workflow.

## Import And Export

Import accepts `.csv` and `.json`. The modal parses the file locally, previews rows, marks invalid rows, and enables import only for valid records. Correct rejected rows and upload again rather than assuming a partial import succeeded. See [Import Devices](../guides/import-devices.md) for the column contract and duplicate handling.

Inventory export is available from the Exports workspace for supported formats and permissions; use the direct inventory view for interactive filtering before exporting.

## Colours And Icons

Group/VLAN, location, and device-type values render as stable entity chips. Explicit configured colours win; otherwise a stable name hash selects a palette colour. The Profile → Preferences **Colour-coded entities** setting can disable tinting while preserving icons and layout. Built-in device types use standard icons; custom types use their configured icon.

Security summaries in the drawer also need `security_view`. A missing action usually means a permission or lifecycle restriction, not a failed save.

## Cloud Assets

The **Cloud assets** tab lists saved cloud resources alongside your external IP addresses; see [Cloud Assets](./cloud-assets.md).

## Use The API

```bash
curl --fail-with-body \
  --url "${NETMAP_URL}/api/v1/topology/devices" \
  --header "X-API-Key: ${NETMAP_API_KEY}" \
  --header "Accept: application/json"
```

Other device endpoints:

- `GET /api/v1/topology/devices`
- `POST /api/v1/topology/devices`
- `PATCH /api/v1/topology/devices/{device_id}`
- `DELETE /api/v1/topology/devices/{device_id}`
- `POST /api/v1/topology/devices/import`

## Common Problems

| Symptom | Likely cause | Fix |
|---|---|---|
| cannot save edits | missing `topology_write` | ask a SuperAdmin to adjust role permissions |
| duplicate-looking devices | discovery/import created separate records | merge manually or correct import data |
| device missing from topology | hidden group/filter or missing graph refresh | check topology filters and reload |
| type filter is empty | no device currently uses that type | clear the filter or add a device of that type |
| colours differ from a screenshot | entity-colour preference is disabled | re-enable **Colour-coded entities** in Profile → Preferences |
| import shows rejected rows | invalid field, duplicate, or unsupported alias | correct the listed row errors and retry |

## Related Pages

- [Add A Device](../guides/add-device.md)
- [Import Devices](../guides/import-devices.md)
- [Topology](./topology.md)
- [Monitoring](./monitoring.md)

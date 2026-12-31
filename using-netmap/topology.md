---
title: Topology
sidebar_position: 3
keywords: [topology, graph, layouts, relationships]
---

# Topology

Topology turns inventory records into an interactive map of devices, group zones, sites, and relationships. Viewing requires authentication; changing graph data or layouts requires `topology_write`.

<figure>
  <picture>
    <source srcset="../.gitbook/assets/screenshots/use-netmap/topology/topology-overview-dark.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/screenshots/use-netmap/topology/topology-overview-light.png" alt="Wide NetMap topology of Contoso Ltd showing all six locations — Sydney HQ, the Melbourne, Singapore and London offices, the Auckland plant, and Brisbane DC — plus the Auckland WAN link and dashed Azure and AWS cloud groups." width="800">
  </picture>
  <figcaption>Topology of Contoso Ltd, showing all six sites, the Auckland WAN link, and the Azure and AWS cloud groups.</figcaption>
</figure>

<figure>
  <picture>
    <source srcset="../.gitbook/assets/screenshots/use-netmap/topology/topology-sites-dark.png" media="(prefers-color-scheme: dark)">
    <img src="../.gitbook/assets/screenshots/use-netmap/topology/topology-sites-light.png" alt="A NetMap topology map zoomed to Sydney HQ, showing the DMZ, Mgmt, Servers, CCTV, Wi-Fi and IoT groups, including syd-fw-01 and syd-core-sw-01." width="800">
  </picture>
  <figcaption>Sydney HQ on the Topology map.</figcaption>
</figure>

## Workspace Tour

The canvas occupies the centre, with a toolbar for the site filter, **Groups**, **Display**, **Export**, **Link mode** and **+ Device**. The arrow beside **+ Device** holds **Add a link** and **Scan the network**. **Fit**, **Arrange groups**, **Find**, **Path**, **Layouts** and **View** sit on the map itself. On a phone, Fit, Reset view, Scan and + Link are plain toolbar buttons. The entity list can search and select devices, links, and groups. The mini-map shows the current model extent; the details panel edits the selected entity. Site filtering, online/offline counts, and a live refresh indicator describe the current graph view rather than the entire database.

## Canvas Navigation And Display

Drag empty canvas space to pan, use the wheel or trackpad to zoom, select a node or edge to open details, and use Fit to frame visible elements. The mini-map viewport rectangle can be clicked to pan without changing zoom. Search accepts a device name, hostname, or IP; selecting a result centres it and briefly pulses the match. The location filter offers **All Sites** or one site.

Device icons, labels, group visibility, and hidden-group search are independent display preferences and persist with the autosaved layout.

Group zones contain their member devices, and [cloud groups](./vlans.md#cloud-groups) are drawn with a dashed outline; a relationship can connect devices, groups, or a device to its parent zone. Path mode accounts for both drawn edges and membership hops, so a device-to-switch route can pass through a VLAN/group zone even when no direct edge is drawn. If no route exists, the endpoints remain selected and the UI reports no path.

A device that is down has a red icon on a soft red tile, and its group's header shows how many are down, such as **3 down**, beside the number online. When a group's box is small, only the red number shows. Paused and unknown devices, and devices expected to be offline, stay grey.

Status changes produce a short pulse on the affected node. Online/offline counts update with the graph refresh and respect the active site/group filters.

## Entity Lists And Bulk Assignment

Use the Devices, Links, and Groups lists to search, hover, select, and toggle visibility. Shift-drag an empty canvas area to box-select devices; ordinary drag still pans. The floating bulk bar assigns the selected devices to a group/VLAN or site, including clearing an assignment. Bulk changes require `topology_write` and are confirmed before submission.

To clear the links from a group of devices — for example when a rack is re-cabled or removed — box-select them and choose **Remove links…** on the bulk bar. Pick **Only links between these devices** to keep their uplinks to the rest of the network, or **Every link to or from these devices** to remove those too; each choice shows how many links it covers, and the affected links are highlighted on the map while the confirm is open. The devices themselves are not changed. Afterwards a **Removed N links** bar offers **Undo**, which re-creates the links with their type, speed, direction and notes (the restored links get new IDs). **Dismiss** or **Esc** closes the bar.

## Devices, Links, And Relationship Editing

Add a device from the topology toolbar to create it and place it immediately. Discovery opens the scan/review flow; import only the reviewed rows. To create a link, choose source and target endpoints, relationship type, direction, optional link speed, and notes. The endpoint picker searches by IP, hostname, or display name and supports keyboard navigation.

To link several devices quickly, turn on **Link mode** in the toolbar (or press **L**). Click a device, then the device to link it to: the link is saved straight away and you stay in Link mode for the next pair. A small popup opens at the cursor where you can set the link speed or type, **Undo** a link made by mistake, or choose **More…** for the full edit form (notes and one-way traffic). The popup never needs to be closed — clicking the next device carries on. To give every new link the same speed or type, set **New links** and **Type** in the bar at the top of the map before you start. NetMap uses them for each link you make and remembers them in this browser until you change them; changing either one in the popup changes it for the next links too. Clicking a group zone links to that group, as in the link form. Two devices that are already linked are not linked twice; the existing link flashes instead. Press **Esc** to close the popup, then to cancel a half-started link, then to leave Link mode. Link mode and Path mode switch each other off, and Link mode is only shown to roles that can edit the topology.

Edit or delete a selected link from the details panel; direction controls determine whether source-to-target, target-to-source, or both states are allowed. Link speed presets are shown in the edge label and influence edge width; speed is presentation metadata, not a bandwidth test.

## Layout Controls And Persistence

Fit frames the current graph, **Reset view** (at the bottom of the Display menu) clears the saved positions and returns the default view, and **Auto-arrange**, in the Display menu, lays out the whole map, or only the group chosen under **Group**, by its links. Auto-arrange and group-shape controls can change saved positions, so save deliberately. Choosing **Grid** for a group that is already in rows straightens the rows and keeps your devices in the order you placed them. **Spacing** spreads the devices out or pulls them in without re-sorting them, and **Per row** fills each row with that number of devices, in the same order, and the last row takes what is left. For one long line, set it to the number of devices in the group. If the new rows would put links across the group's own devices, the group moves above or below its neighbours. If a group still has its automatic layout, Per row lays it out by its links again so the main device stays on top. Auto-arrange, **Reset group** and switching from Radial always lay the group out again by its links. Group layout supports rows or rings, with device spacing and devices-per-row/ring limits. Node size, label size, group-zone opacity, and edge-label size are display preferences; Reset one group restores that group's layout without deleting its devices or links. **Reset to defaults**, also in the Display menu, returns every slider to its default: the selected group's node size, spacing, devices per row or rings and device label size, plus the background and link label sizes, which apply to every group. Group positions and the Grid/Radial choice stay as they are.

The Display menu starts on **All groups**, which changes every group at once; choose a group under **Group**, or click its box on the map, to change only that one. With All groups selected, the shape, sliders, Auto-arrange, **Reset groups** and **Reset to defaults** apply to every visible group; hidden groups keep their settings. A setting that differs between groups reads **Mixed**, and changing it sets every group to the same value while leaving their other settings alone. When groups grow or shrink, the map keeps its arrangement and the groups move so they stay apart. **Undo** appears after each change, whether you changed one group or all of them. All groups is offered when at least two groups are visible.

With **All groups** selected, **Auto-arrange** lays out the whole map by its links and chooses how many devices go in each row. A group whose Per row you set yourself keeps that number; use **Reset to defaults**, or set Per row with All groups selected, to let Auto-arrange choose again. In each group the gateway, router or main switch goes at the top and the devices that hang off it fan out below; devices without links form a compact block underneath, in IP address order, except that a device linked to another group goes at the end of its row, facing that group where possible. Groups fed by another group sit beneath or beside it, none overlap, and links avoid running behind other devices where possible. NetMap uses the gateway address set on the group, or otherwise an address ending in .1, so set the group's gateway if the wrong device leads. Devices you placed by hand are moved too; radial groups keep their rings. The result is saved straight away. **Undo** restores the previous positions and rows until you change the layout again; save a named layout first if you want to keep the old one. Hidden groups stay together and are moved aside only if the new layout would cover them. It works with **Boxes** on or off. With one group selected, Auto-arrange tidies that group where it stands, using its own Spacing and Per row, and leaves the others alone.

The **View** button on the map shows which layout is in use and sorts every device into boxes by **VLAN**, **Location**, **Subnet**, **Device type** or **Health**. Its menu says how many boxes each layout would make. It changes only the map, not the inventory. A device without its own VLAN uses the VLAN of its group, and one without a subnet uses the /24 (IPv4) or /64 (IPv6) of its address. Boxes do not follow later changes by themselves: open **Display**, choose **All groups** and press **Auto-arrange** to sort devices again. Choose **Hierarchy** to get your own map back as it was before, or **Undo** to go back one step.

Untick **Boxes** (beside **Icons** and **Text** at the top of the Display menu) to hide every group and VLAN box and place devices freely. Devices keep their positions and their group membership — filtering, colours and per-group sizing still apply — and links drawn to a group attach to that group's main device while boxes are hidden. Dragging a whole group isn't available while boxes are off. Ticking **Boxes** again wraps each group around wherever its devices now sit; **Auto-arrange** tidies them again. The choice is saved with your layout.

Device labels wrap onto more lines rather than being cut off, so long names stay readable on the map, in the Devices list and in the details panel.

Autosave is debounced while dragging. The server-side `__autosave__` layout wins over local storage when its timestamp is newer, and the initial load is completed before saves are enabled. Named layouts are independent snapshots: create, load, or delete them from the Layouts modal; loading immediately applies and autosaves the canvas state. The autosave layout cannot be shared or deleted.

## Sharing Layouts

Owners can generate a 12-character share code, copy it, revoke it, or import a code. A preview endpoint shows the snapshot before import. Import creates an independent copy for the importing user; a name collision receives an automatic suffix. Revoking a code prevents future imports but does not alter copies already imported.

## Export

The **Export** menu in the toolbar offers three formats. PNG exports a raster image for quick sharing, SVG exports a scalable graph with labels and sanitised custom icon paths, and PDF produces a report-style page. Export the visible/current layout after fitting it; very large graphs may need a smaller selection or adjusted label sizes. Export permissions are separate from write permissions where configured.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| nodes are missing | site/group filter or hidden group | clear filters and use the Groups list's show-all action |
| layout changes do not persist | stale local data or database lock | reload, reset the group, then retry after checking health |
| link cannot be created | endpoint is filtered, duplicate, or direction is invalid | clear filters and select valid distinct endpoints |
| path shows no route | no drawn edge or membership hop connects endpoints | create the missing relationship or select connected endpoints |
| shared layout cannot be imported | code revoked, expired by policy, or mistyped | request a fresh code from the owner |

## Related Pages

- [Inventory](./inventory.md)
- [Device Details](./device-details.md)
- [Share A Topology Layout](../guides/share-topology-layout.md)
- [VLANs And Groups](./vlans.md)

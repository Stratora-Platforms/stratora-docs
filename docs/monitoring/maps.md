---
sidebar_label: Maps
title: Maps
---

# Maps

![Maps page — list view showing network and world maps with element/pin counts, site assignment, and last-modified timestamps](/img/monitoring/maps-list.png)

Stratora provides two types of interactive maps for visualizing your infrastructure:

- **Topology maps** — logical network diagrams showing how devices connect, with live status overlays
- **World maps** — geographic views showing site locations with health status pins

Both map types use the same **three-panel builder pattern** as dashboards: a left sidebar for browsing available items, a center canvas for placement, and a right panel for properties and configuration. Both support edit/view mode separation and can be embedded as panels inside dashboards.

The Maps page also lists **facility maps**: the floor plans of your sites, with live status for the nodes, racks and spaces placed on them. They are built on each site's Facility tab: see [Facility Maps](./facility-maps.md).

---

## The Maps page

**Monitoring → Maps** lists every map you can see.

- **Tabs.** **All**, **Network**, **World** and **Facility**, each with its count. The **Facility** tab and facility maps appear for users who can see floor plans (`facility:view`).
- **Search maps...** filters the list as you type. **All Sites** narrows it to one site's maps.
- **Name** and **Recent** sort the list; click again to reverse the order.
- The **grid** and **list** buttons switch between cards and a table.
- **New Map** offers **Network Map**, **World Map** and, for users with `facility:edit`, **Facility Map**.

Each card shows the map's type badge (**Network**, **World** or **Facility**), its name, its site, how many elements, pins or placed items it has, and when it last changed. Click a card to open the map. For network and world maps, **Edit**, **Rename**, **Duplicate** and **Delete** are on the card and in the list view, for users who may change maps.

### Facility maps

A facility map's card has a **Facility** badge and shows its site, building and floor, how many nodes, racks and spaces are placed on it ("N placed"), and its last change. Clicking it opens the plan on the site's Facility tab, at that floor. **Edit** (with `facility:edit`) opens the plan in the layout editor there. The Maps page has no **Rename**, **Duplicate** or **Delete** for facility maps: plans are replaced and deleted on the site's Facility tab.

**New Map → Facility Map** asks for a site, then opens that site's Facility tab with **Upload a floor plan** open. See [Facility maps on the Maps page](./facility-maps.md#facility-maps-on-the-maps-page).

<!-- SCREENSHOT TODO (maps-facility-tab): Maps page, Facility tab selected, grid view, 1440x900, Halden data. Same shot as on the Facility Maps page. See the shot list in the PR. -->

---

## Topology Maps

A topology map is a visual diagram of your infrastructure — devices, connections, and logical groupings laid out on a canvas with real-time health overlays.

![Topology map — device nodes with health-colored borders, group zones, and connections](/img/monitoring/topology-map.png)

### What's on the Canvas

| Element | Description |
|---------|-------------|
| **Device nodes** | Represent monitored [nodes](../infrastructure/nodes.md) — switches, servers, firewalls, etc. Show real-time health via color-coded borders (green / yellow / orange / red / purple, see below) |
| **Labels** | Text annotations for documenting your diagram |
| **Zones** | Rectangular grouping areas that visually organize related devices (e.g., "Server Room", "DMZ", "Core Network") |
| **Connections** | Lines between devices representing physical or logical links, with optional interface assignment and utilization display |

### Building a Topology Map

1. Navigate to **Monitoring → Maps** and click **New Map → Network Map**. Give it a name (a description and site are optional) and click **Create Network Map**
2. The builder opens with three panels:
   - **Left sidebar** — browse available devices to place on the canvas
   - **Center canvas** — the interactive diagram area with pan and zoom
   - **Right panel** — properties for the selected element (styling, interfaces, position)
3. Drag devices from the sidebar onto the canvas
4. Draw connections by dragging between device handles
5. Add zones and labels as needed
6. Click **Save** to persist the layout

### Device Nodes

Each device node on the map is linked to a monitored node. The node's border color reflects its real-time health status:

- **Green** — healthy
- **Yellow** — warning
- **Orange** — critical
- **Red** — offline
- **Purple** — maintenance
- **Blue** — discovering
- **Grey** — unknown, or no data: the device has no fresh status data. It is never shown as healthy.

Hover over a device to see a card with its status and the fields the Nodes page can show, such as IP address, uptime, response time, last seen, model and OS. Click a device to open the node side panel over the map, with its status, alerts, links and events; **Open node page** in the panel goes to the node's detail page. In the builder (edit mode) a click still opens the node page. See [Facility Maps](./facility-maps.md#the-node-side-panel-elsewhere).

### Zones

Zones are rectangular areas that group related devices. They render behind device nodes and serve both as visual organization and as aggregation boundaries.

- **Customizable appearance** — border style (solid, dashed, dotted), border color, fill color with opacity
- **Label positioning** — top-left, center, or top-right
- **Health tooltip** — hover over a zone to see a summary of device health within it (e.g., "5 devices: 4 healthy, 1 warning")

:::tip
Use zones to represent functional areas of your network — server rooms, VLANs, security zones, or cloud regions. When a device inside a zone goes critical, the zone's tooltip immediately reflects the degraded state.
:::

### Connections

Connections represent links between devices. Select a link in the builder to set:

- **Interface assignment** — bind each end of a connection to a specific network interface (auto-discovered from metrics). The link stores the interface's index as well as its name, so it still matches after the interface is renamed
- **Dash** — solid, dashed or dotted
- **Arrows** — none, at the end, or at both ends
- **Animation** — none, **flow** (moves from source to target; stops while the link is down or its state is unknown) or **status** (moves only while the interface is up)
- **Show utilization** — the link turns to the warning colour from 70% load and the critical colour from 85%, the animation speeds up with load, and the hover card shows the in and out load of each end (from SNMP interface counters)
- **Edge types** — straight, bezier curve, smooth step, or step
- **Bend points** — add manual bend points for cleaner routing (Alt+Click to add, double-click to remove)

These options are kept on save and shown in the builder, the map view and dashboard topology panels. Animation stops when your system asks for reduced motion, and on maps with more than 150 animated links.

#### Link colours

A link's colour is not a status, except where Stratora draws one:

| Link | Drawn |
|------|-------|
| Bound to an interface, interface up | In its own colour: green unless you pick another |
| Bound, interface down | Red |
| Bound, interface administratively down (shut on purpose) | Amber |
| Bound, state unknown or not loaded yet | Faded gray, whatever its own colour, so it never looks up |
| Not bound to an interface | Gray by default, because its state is not known |

Because red, amber, yellow and orange mean down, admin down and the utilization levels, the colour presets leave them out, and the colour field does not accept the down red or the admin-down amber. Binding an interface to a gray link turns it green; unbinding a green link turns it back to gray. A colour you picked yourself is never changed.

### Highlighting devices with a link

Add `?focus=<node ID>` to a site's Topology tab address or a topology map's address to centre the map on that node and ring it. You can list up to 50 node IDs, separated by commas. If the map does not contain some of them, a notice says how many. The Facility side panel's **View in topology** button opens these links for you.

### Edit vs. View Mode

- **Edit mode** (builder) — full drag-and-drop, element creation, connection drawing, property editing, save controls
- **View mode** — read-only diagram with pan/zoom, hover tooltips, and click-to-navigate

If you leave the builder with unsaved changes, **Back** asks before discarding them. Undoing back to the saved map counts as no changes.

---

## World Maps

A world map shows your [sites](../infrastructure/sites.md), maps, and dashboards as pins on a geographic view, with live health status. World maps use dark-themed OpenStreetMap tiles — no external account or API key required.

![World map — geographic site pins on dark-themed OpenStreetMap tiles, with color-coded health status](/img/monitoring/world-map.png)

### Pin Link Types

You can place four kinds of pins on a world map:

| Link Type | Navigates To | Health Color Source |
|-----------|-------------|---------------------|
| **Site** | Site detail page | The site's status, as on the Sites page |
| **Network Map** | Network map view | Health of devices placed on that map |
| **World Map** | Another world map | Worst-state rollup from the linked map (hierarchical) |
| **Dashboard** | Site dashboard | Reachability of the dashboard's associated site |

:::note
The Dashboard link type only shows auto-generated site dashboards — dashboards that are associated with a specific site. Custom dashboards without a site association are not available as pin destinations.
:::

### Health Status

A site pin shows the site's status, the same as the Sites page (see [Site Health](../infrastructure/sites.md#site-health)). The pin's tooltip names the status.

| Color | Meaning |
|-------|---------|
| **Green** | Healthy |
| **Yellow** | Degraded |
| **Orange** | Critical, or a confirmed outage while the other devices have no data |
| **Red** | Offline: every node not in maintenance is down. The pin pulses |
| **Purple** | In maintenance |
| **Gray** | Unknown, no nodes, no monitoring data, or partly reporting |

The map header counts the sites in each state, including the no-data and partly reporting sites.

### Building a World Map

1. Navigate to **Monitoring → Maps** and click **New Map → World Map**. Give it a name (a description and site are optional) and click **Create World Map**
2. The builder opens with three panels:
   - **Left sidebar** — browse sites, network maps, and other world maps available for pinning
   - **Center canvas** — interactive geographic map with pan and zoom
   - **Right panel** — pin properties editor (appears when a pin is selected)
3. Drag items from the sidebar onto the map, or click **Place Pin** to add a pin by clicking the map
4. Select a pin to configure its properties in the right panel
5. Click **Save** to persist, or **View** to switch to view mode

### Pin Placement — Three Methods

When positioning a pin on the map, three input methods are available simultaneously. All three stay in sync — changing one updates the others.

| Method | How It Works |
|--------|-------------|
| **Address search** | Type any address, city, or place name into the search field. An autocomplete dropdown shows up to 5 results (powered by OpenStreetMap Nominatim — all countries supported). Select a result to set the pin coordinates. |
| **Lat/Lng entry** | Type latitude (-90 to 90) and longitude (-180 to 180) directly into the coordinate fields. The pin repositions as you type. |
| **Drag on map** | Drag an existing pin to a new position. The coordinate fields update in real-time. |

### Pin Properties

When a pin is selected, the right panel shows:

- **Label** — custom display name. Shown as bold text in the pin tooltip. Defaults to the linked entity's name.
- **Address Search** — geocoding field to find and set coordinates by place name
- **Latitude / Longitude** — direct coordinate entry
- **Link Type** — Site, Network Map, World Map, or Dashboard
- **Link Target** — dropdown to select the specific entity to link to
- **Health Source** — for Site pins: choose which site drives the pin color. For Dashboard pins: automatically set to the linked dashboard's site (shown as a read-only label).

### Pin Tooltip

Hovering over a pin shows:

- **Custom label** (bold) — the pin's display name
- **Entity name** (muted subtitle) — only shown when the label differs from the linked entity name
- **Node counts** — online/offline breakdown when health data is available
- **Link type indicator** — for network map and world map pins

### Preset Views

The world map includes preset zoom levels for quick navigation:

- World, North America, Europe, Asia Pacific, South America, Africa, Middle East
- US regional views (Northeast, Midwest, West)
- UK & Ireland, DACH (Germany/Austria/Switzerland)

### Drill-Down

Click a pin to navigate to the linked resource — site detail page, network map, nested world map, or site dashboard. This makes world maps a natural entry point for a hierarchical view of your infrastructure — start with a global view, click into a region, then into a specific site or dashboard.

---

## Embedding Maps in Dashboards

Both map types can be embedded as panels in [dashboards](./dashboards.md):

- **Topology Map panel** — displays a saved topology map with live status, pan/zoom, and hover tooltips
- **World Map panel** — displays a saved world map with live pin health and drill-down. Each panel instance remembers its own zoom level and center position independently.

---

## Maps as Live Documentation

Beyond real-time monitoring, maps serve as living documentation of your environment:

- **Topology maps** document logical network architecture — device placement, connectivity, and functional zones
- **World maps** document site locations and the relationships between them
- Both update automatically as device health changes, keeping your documentation current without manual effort

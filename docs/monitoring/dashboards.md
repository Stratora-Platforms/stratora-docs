---
sidebar_label: Dashboards
title: Dashboards
---

# Dashboards

![Per-node dashboard — auto-generated panels for a Windows Server node showing CPU, memory, disk, network throughput, services, and event log panels](/img/monitoring/dashboards-node-overview.png)

Dashboards are the primary way you view and interact with monitoring data in Stratora. Each dashboard is a grid of **panels** — charts, gauges, tables, and specialized visualizations — that display real-time and historical metrics for your infrastructure.

Stratora has two kinds of dashboards:

- **Auto-generated dashboards** — created automatically from a node's device template (shown on the node page's **Performance** tab), and for each site and virtualization platform. These give you instant visibility with panels tailored to the device type.
- **Custom dashboards** — built by you using the drag-and-drop dashboard builder. Combine panels from multiple nodes, embed topology maps, world maps, and rack diagrams — whatever view your team needs.

---

## Dashboard Builder

The dashboard builder uses a three-panel layout:

1. **Left sidebar** — browse nodes and available metrics, then drag them onto the canvas
2. **Center grid** — the dashboard canvas where panels are arranged, resized, and repositioned
3. **Panel settings** — configure the selected panel's data source, thresholds, colors, and display options

![Dashboard builder — three-pane edit mode with the Add Panels sidebar (Shared Components + per-node component categories), center grid, and Save controls](/img/monitoring/dashboard-builder.png)

### Edit vs. View Mode

- **Edit mode** — the full builder interface with drag-and-drop, panel settings, and save controls
- **View mode** — a clean, read-only display of the dashboard with auto-refreshing data (every 10 seconds by default)

Switch between modes using the **Edit** / **View** toggle in the dashboard header.

### Drag-and-Drop

To add a panel:
1. Open the left sidebar and browse available nodes or metrics
2. Drag a metric onto the grid — a preview appears showing where the panel will land
3. Drop to place, then resize by dragging the panel's edges
4. Click the panel to open its settings and customize the visualization

Panels snap to a grid and automatically compact to prevent gaps.

### Combining panels and units

Panels are combined only when their data is in the same unit. Dropping a source whose metric is in other units (for example bytes/s on a bits/s panel, or uptime in seconds on a panel in timeticks) is refused with the reason, in the builder and when you add nodes in a panel's settings. A source in the same unit measured on a different basis is added with a warning that names the bases.

---

## Panel Types

Stratora ships with a wide range of panel types, each designed for a specific kind of data.

### Charts and Graphs

| Panel | Description |
|-------|-------------|
| **Line Chart** | Time-series visualization with multiple series support — the workhorse for CPU, memory, network, and any metric over time |
| **Mirrored Area** | Ingress/egress traffic shown symmetrically above and below the axis — ideal for network interface throughput. A lone sample between gaps draws a dot; a step where only some series have a sample draws a hollow dot and says "partial: n of m series" |
| **Uptime Timeline** | Time-series bar showing up/down periods over the selected range |

### Single Values

| Panel | Description |
|-------|-------------|
| **Stat** | Single numeric value with configurable formatting and threshold-based coloring. State values show a label (for example a UPS's "On mains" / "On battery") instead of 0 or 1 |
| **Gauge** | Percentage display with min/max range and warning/critical threshold arcs |

Stat and Gauge panels show the current value. Under a fixed past time range they say "Current value, not the selected range".
| **Status** | Health indicator showing the current state of a node (healthy, warning, critical, offline) |
| **Up/Down Status** | Each node's status, sorted worst first, with a **History** column: each cell is the worst status the node was recorded with in that part of the range. Time with no record, or when the node was not monitored, is drawn as no data and says why. History reaches back as far as [Data Retention](../administration/data-retention.md) keeps node status history; on a panel of more than 500 nodes, rows past the 500th show no history. When the panel is narrow, the status shows as an icon only |

### Tables and Grids

| Panel | Description |
|-------|-------------|
| **Table** | Tabular data with sorting, filtering, and configurable columns |
| **Port Grid** | Interactive switch port visualization with real-time status and PoE indicators — shows all ports in a physical layout. Each port reads up, down, switched off or unknown, the same as on topology maps and hover cards |
| **Interface Throughput Grid** | Per-interface throughput visualization across all interfaces on a device. A port whose newest sample is more than 5 minutes old shows that sample's time |
| **Top by Response Time** | Ranked list of nodes by response time — useful for identifying slow devices |
| **Incidents Table** | Alert and incident history for the scoped nodes |

### Infrastructure-Specific

| Panel | Description |
|-------|-------------|
| **Windows Services** | Windows service status table with history heatmap showing state changes over time |
| **Storage Grid** | NAS/storage device visualization |
| **Disk Bay** | Physical drive bay layout with temperature, SMART status, and health per disk |
| **SSL Certificate** | Certificate details, issuer, and days-until-expiry countdown |
| **HTTP Status** | HTTP endpoint monitoring with response code and availability |

### Embedded Visualizations

| Panel | Description |
|-------|-------------|
| **Topology Map** | Embeds a saved [topology map](./maps.md#topology-maps) with live device status overlay |
| **World Map** | Embeds a saved [world map](./maps.md#world-maps) with live pin health |
| **Rack** | Embeds one or more [rack diagrams](./racks.md) with live device health |
| **Facility Floor Plan** | Shows one site [floor plan](./facility-maps.md#floor-plans-on-dashboards) with its markers, live status and hover cards. Read-only |

Clicking a node on a topology map, rack or rack topology panel opens the node side panel over the dashboard instead of leaving it; **Open node page** in the panel goes to the node's page. In edit mode a click still opens the node page. See [Facility Maps](./facility-maps.md#the-node-side-panel-elsewhere).

In BMC and RAID status tables, a fault, lost PSU redundancy or a degraded or crashed RAID volume shows in the critical or warning colour; Normal stays plain.

When a chart's refresh fails, it keeps its last data and says "Refresh failed, showing data from" that time until a refresh succeeds.

Utilization bars and colours (Storage Capacity, Top Disk Utilization, Top Resources, Storage Grid, the Proxmox VE usage bars) use the panel's own warning and critical thresholds where it has them, and otherwise 70% (warning) and 85% (critical). vSphere Overcommit uses 80% and 90% unless the panel sets its own.

### Layout

| Panel | Description |
|-------|-------------|
| **Divider** | Visual separator between sections of a dashboard |
| **Spacer** | Whitespace element for layout control |

### Site-Aggregation Panels

These panels aggregate across multiple nodes — typically scoped to a single site — and power the auto-generated site dashboards. They can also be used on custom dashboards.

| Panel | Description |
|-------|-------------|
| **Site Health** | Aggregated site health score with up/down/warning counts |
| **Site Stat** | Single-stat tile for a site-level metric (e.g., nodes online, active alerts) |
| **Health Breakdown** | Donut or bar chart of node health states (healthy / warning / critical / offline) for the scoped site |
| **Device Type Breakdown** | Distribution of nodes by device category (switches, servers, NAS, etc.) |
| **OS Breakdown** | Distribution of nodes by operating system family |
| **Nodes by Site** | Per-site node count rollup — useful on multi-site dashboards |
| **WAN Health** | WAN circuit availability and latency tile — appears on auto-dashboards when the site has WAN-circuit nodes |
| **Top Resources** | Aggregate "top N" view across resources (CPU, memory, latency) for the scoped node set |
| **Top Disk Utilization** | Top N disks by utilization across the scoped node set |
| **Rack Topology** | Aggregate rack view embedded as a dashboard panel (see [Rack Diagrams](./racks.md)) |
| **Check Config** | Built-in synthetic check / config presence panel surfaced on auto-dashboards |
| **World Clock** | Per-location time tile for multi-region dashboards |

---

## Time Range Controls

Every dashboard has a **global time range selector** in the header. When you change the time range, all time-series panels on the dashboard update together.

Available presets range from **5 minutes** to **7 days**. Individual panels can optionally override the global range if needed.

![Time-range picker — dropdown open showing Last 5 minutes / 15 minutes / 1 hour / 6 hours / 24 hours / 7 days / 30 days presets](/img/monitoring/dashboards-time-range-picker.png)

---

## Auto-Generated Dashboards

### Node Dashboards

When a node has a device template assigned, Stratora generates a dashboard tailored to that device type. For example:

- A **Windows Server** node gets CPU/memory gauges, disk usage charts, network throughput, service status, and event log panels
- A **Cisco switch** gets a port grid, CPU gauges, per-interface traffic charts, and interface error graphs
- A **Palo Alto firewall** gets management/data-plane CPU, session gauges, throughput charts, and HA status

These panels appear automatically on the **Performance** tab of the [node page](../infrastructure/node-detail.md). You don't need to configure anything — the template defines the layout.

:::tip
You can add a node's auto-generated panels to a custom dashboard. In the builder, select a node from the sidebar and its template-defined panels become available to drag onto your dashboard.
:::

### Site Dashboards

When you create a site, Stratora automatically generates a fully-configured monitoring dashboard for it. No manual panel configuration required.

**Trigger behavior:**
- Dashboard is created on site creation
- Updates automatically when nodes are added, removed, or have their device type changed
- Regeneration is idempotent — safe to trigger multiple times without creating duplicate panels

**Default panel layout:**

| Row | Panels |
|-----|--------|
| **Key Metrics** | Nodes Online, Nodes Down, Active Alerts, Availability, Avg Response Time |
| **Topology & Status** | Network Topology, Up/Down Status |
| **Health & Breakdown** | Health Breakdown, Device Types, WAN Health *(conditional)* |
| **Performance** | Top by Response Time, Top by CPU, Top by Memory, Top by Disk |
| **Alerts** | Active Alerts detail |

**Conditional panels:**
- **WAN Health** only appears when the site has one or more nodes with `node_type = 'wan_circuit'`
- **Storage Capacity** is available in the component picker for custom dashboards but is not included in the auto-generated template

**Read-only:** Auto-generated site dashboards are read-only and display an "Auto-Generated" badge. Click **Clone & Edit** to create a customizable copy.

![Per-site dashboard — auto-generated overview for a site showing key metrics, topology, health breakdown, and top-by-resource panels](/img/monitoring/dashboards-site-overview.png)

### Virtualization Dashboards

When you onboard a hypervisor, Stratora generates a **per-platform virtualization dashboard** for it automatically — and removes it when you remove the last node of that platform. No configuration required.

**Lifecycle:**
- A platform dashboard is created when the first node of that platform (VMware vSphere, Proxmox VE, or Hyper-V) is onboarded, and removed when the last one is deleted (add-on-import / remove-on-delete).
- Sites that run virtualization also get a **site-level virtualization section** folded into the site view.

**What the panels show:**
- **VMs** with their **run-state** (running / stopped), using the canonical status indicators
- **Hosts** — health, CPU, memory, and (for vSphere) memory overcommit
- **Datastores** — capacity and usage, including **thin-provisioning** headroom
- **vCPU and capacity rollups** across the platform
- A cross-platform **Summary** when a site runs more than one hypervisor platform

The vCenter appliance's own node detail adds the [management-plane rosters](../infrastructure/nodes.md#virtualization-node-detail) (managed hosts, cross-host VMs, datastores). See [Virtualization](../collection/virtualization.md) for onboarding.

---

## Dashboards on a phone

Below 768 px wide, a dashboard shows each panel at full width, one per row, in reading order. Editing stays on the desktop layout, and the saved positions are not changed.

---

## Creating a Custom Dashboard

1. Navigate to **Monitoring → Dashboards** and click **New Dashboard**
2. Give it a name and optional description
3. The builder opens in edit mode — drag panels from the sidebar to build your layout
4. Click **Save** when done

### Cloning

To duplicate an existing dashboard, open it and select **Clone** from the actions menu. This creates a copy you can modify independently.

### Deleting

Open the dashboard and select **Delete** from the actions menu. Only the dashboard's owner or an admin can delete it. Deleted dashboards cannot be recovered.

---

## Visibility and Sharing

Dashboards have two visibility levels:

| Visibility | Who Can See | Who Can Edit |
|------------|-------------|-------------|
| **Personal** | Only the creator | Only the creator |
| **Shared** | All users | The owner and admins |
| **Shared**, with **Allow everyone to edit** | All users | Every admin and operator. Viewers stay read-only |

New dashboards default to personal. To share a dashboard, change its visibility from the dashboard settings or actions menu.

- **Only the owner or an admin** can delete a dashboard, change who it is shared with, or make it the default dashboard. That also applies to a dashboard everyone can edit.
- An editor can change a dashboard's name, description, folder, panels and layout. Auto-generated dashboards are not edited directly: clone them to edit.
- **Edit**, **Delete** and **Change Visibility** appear only for users who are allowed to use them.
- The dashboard page, the dashboard cards and the list show **Created by** (the owner) and **Last edited by**, with the time. The owner never changes when someone else edits the dashboard; a clone belongs to whoever cloned it. A change to sharing doesn't count as an edit.
- **Every saved edit is audited** in the [audit log](../administration/audit-logs.md): renames, folder moves, panel changes and layout saves, including the owner's own. A drag or resize is logged once, when the layout is saved.

### Folders

Organize dashboards into folders for easier navigation. Folders support nesting, so you can create a hierarchy that matches your team structure or infrastructure layout.

### Favorites

Star dashboards you use frequently. Favorites appear in a dedicated section at the top of the dashboard list for quick access.

---

## Dashboard Scoping

Dashboards can be scoped to different levels of your infrastructure:

- **Node-level** — panels showing metrics for a single device (the default for auto-generated dashboards)
- **Site-level** — panels pulling data from multiple nodes at a site, giving you a location-wide view
- **Group-level** — panels filtered to nodes in a [node group](../infrastructure/node-groups.md), useful for function-based views like "All Production Switches"
- **Multi-node** — mix panels from any combination of nodes on a single dashboard for cross-cutting views

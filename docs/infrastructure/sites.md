---
sidebar_label: Sites
title: Sites
---

# Sites

A **site** represents a physical location or logical grouping of infrastructure — a data center, branch office, factory floor, or remote closet. Sites are the top-level organizational unit in Stratora. Every [node](./nodes.md) must belong to a site.

Sites serve three purposes:

1. **Organization** — group nodes by location so operators can quickly scope dashboards, alerts, and views to what matters
2. **Collector assignment** — each site has a preferred collector, so nodes added to a site automatically get polled by the right collector in the right network
3. **Network documentation** — sites contain network definitions (CIDRs, VLANs, gateways) that feed into [IPAM](./ipam.md) and discovery scans

![Sites list — sortable table showing each site's health score, 24h trend, networks, node counts, and preferred collector](/img/infrastructure/sites-overview-list.png)

---

## Creating a Site

Navigate to **Infrastructure → Sites** and click **Add Site**.

| Field | Required | Description |
|-------|----------|-------------|
| Name | Yes | Display name (e.g., "HQ Data Center", "Building 7 MDF") |
| Description | No | Notes about the site |
| Address | No | Physical street address |
| Latitude / Longitude | No | Coordinates for world map positioning |
| Preferred Collector | No | Default collector for nodes at this site |
| Fail over to the server's collector | No | On by default. Turn it off for sites the server cannot reach, such as segmented or OT networks. See [Collector failover](#collector-failover) |

:::tip
If you set a **preferred collector** on the site, new nodes added to that site will automatically be assigned to that collector. This is the easiest way to ensure remote-site nodes are polled by the correct local collector.
:::

---

## Assigning Nodes to Sites

Every node must belong to a site — Stratora does not allow orphaned nodes. You assign a site when:

- **Creating a node manually** — site is a required field
- **Importing from discovery** — nodes are assigned to the site where the scan was run
- **Agent enrollment** — you assign the site when approving the agent

### Moving Nodes Between Sites

To reassign nodes to a different site:

1. Go to **Infrastructure → Nodes**
2. Select one or more nodes using the checkboxes
3. Click **Actions → Move to Site**
4. Choose the target site

This is a bulk operation — you can move up to 500 nodes at once.

:::warning
Moving a node to a site with a different preferred collector will trigger a collector reassignment. The node's metrics will briefly pause while the old collector drops the target and the new collector picks it up (typically within 10–15 seconds).
:::

---

## Site Health

Each site has an aggregated health status derived from its nodes:

| Status | Meaning |
|--------|---------|
| **Healthy** | All nodes at this site are healthy |
| **Degraded** | One or more nodes have warning-level alerts |
| **Critical** | One or more nodes have critical-level alerts or are offline |
| **Maintenance** | The site is in a maintenance window |

The site health view shows a summary with counts of healthy, degraded, critical, and offline nodes. This is available from:

- **Dashboard → Sites overview** — card view with health indicators per site
- **World Map** — if latitude/longitude are set, sites appear on the map with color-coded health
- **Site detail view** — full breakdown of node health within the site

![Site health overview — sortable table showing each site's health score, node counts, and 24h trend](/img/infrastructure/sites-overview-list.png)

---

## Preferred Collector

Each site can have a **preferred collector** — the default collector that polls nodes at that location.

### Why This Matters

In distributed deployments, you typically have one collector per physical site. The preferred collector setting ensures:

- New nodes added to the site are automatically assigned to the correct collector
- Devices imported from a discovery scan at the site are polled by the site's collector. The scan itself runs from the Stratora server, so the server needs network reach to the subnets it scans (see [Discovery Scans](../architecture.md#discovery-scans))
- Operators don't need to manually pick a collector for every node

### Collector failover

When a site's preferred remote collector stops reporting, the site's nodes fail over to the server's own collector and move back once the preferred collector reports again. A site whose preferred collector runs 2.5.3 or later fails over about 3-4 minutes after the collector's last heartbeat; with an older collector it takes about 10-11 minutes. Any outage longer than 3 minutes, including a planned reboot of the collector host, moves the site's nodes to the server's collector and back. See [Collectors → Failover to the server's collector](../collection/collectors.md#failover-to-the-servers-collector).

The site setting **Fail over to the server's collector**, on the **Details** step of the site form, controls this. It is on by default, so existing sites keep failing over.

![Edit site, Details step, with the Fail over to the server's collector setting](/img/infrastructure/site-edit-failover.png)

Turn it off for sites the server cannot reach, such as segmented or OT networks. The server's collector cannot poll such nodes, so after a failover they would raise Node Unreachable alerts. With the setting off:

- The site never fails over. Its nodes stay on the preferred collector through an outage, and have no data while it is down.
- The built-in **Collector Offline** alert covers the outage; the nodes' Node Unreachable alerts are held while it is open. If Collector Offline is disabled, or set to fire first later than 590 seconds, the nodes can raise Node Unreachable after 10 minutes without data.
- Turning the setting off while the site is failed over moves its nodes back to the preferred collector within a minute.

### Setting the Preferred Collector

1. Go to the site's detail view
2. Edit the site and select a collector from the **Preferred Collector** dropdown
3. Save

:::tip
You can override the preferred collector on individual nodes. The site preference is a default, not a hard constraint.
:::

---

## Site Detail Page

Clicking any site opens the site detail page, which provides a complete view of everything at that location across nine tabs.

| Tab | Content |
|-----|---------|
| **Overview** | Health score, 24h health history, site details, IPAM networks, node health breakdown, device type breakdown |
| **Dashboard** | Auto-generated site dashboard with live metrics panels — including a virtualization section when the site runs hypervisors (see [Dashboards](../monitoring/dashboards.md#virtualization-dashboards)) |
| **Nodes** | All nodes at this site — health status, type, IP address, last seen |
| **Topology** | Network topology map scoped to this site |
| **Racks** | Rack diagrams for this site |
| **Facility** | Floor plans with live status for nodes, racks and spaces (see [Facility Maps](../monitoring/facility-maps.md)) |
| **Alerts** | Active and recently resolved alerts for nodes at this site |
| **Reports** | Shortcuts to run site-scoped Site Health and Disk Capacity reports |
| **Photos** | Site photo gallery (see [Site Photos](./site-photos)) |

### Overview tab

![Site detail — Overview tab with health score, 24h health history, IPAM networks, and node/type breakdowns](/img/infrastructure/site-detail-overview.png)

### Nodes tab

![Site detail — Nodes tab listing all devices at this site with health, type, IP, and last-seen](/img/infrastructure/site-detail-nodes.png)

### Topology tab

![Site detail — Topology tab with a site-scoped topology map](/img/infrastructure/site-detail-topology.png)

### Racks tab

![Site detail — Racks tab with rack diagrams for this site](/img/infrastructure/site-detail-racks.png)

### Facility tab

Floor plans for the site's buildings and floors, with its nodes, racks and spaces (rooms, network closets, MDFs, IDFs, server rooms and areas) placed on them and live status. On this tab you:

- upload a floor plan for each floor, as an image or a page of a PDF, and set its scale;
- add spaces, and place nodes, racks and spaces on the plan with **Edit layout**;
- hover a marker for a summary card, or click it for a side panel with its overview, devices, links, environment readings and events;
- replace or delete a plan from the **Plan** menu.

Admins and operators (`facility:edit`) can upload plans and edit the layout; viewers (`facility:view`) see the plans read-only. On a phone you can view plans; editing needs a screen at least 768 px wide.

Each floor plan also appears as a facility map on **Monitoring → Maps**, where **New Map → Facility Map** opens this tab with the floor plan upload for the site you pick. The search box at the top of every page finds the site's floor plans, buildings, floors and spaces, and opens them here. See [Facility Maps](../monitoring/facility-maps.md).

![Site detail — Facility tab with a floor plan and the side panel for a network closet](/img/monitoring/facility-space-overview.png)

### Alerts tab

![Site detail — Alerts tab showing active alerts at this site](/img/infrastructure/site-detail-alerts.png)

### Reports tab

![Site detail — Reports tab with shortcuts to run site-scoped Site Health and Disk Capacity reports](/img/infrastructure/site-detail-reports.png)

### Photos tab

The site's photo gallery. See [Site Photos](./site-photos).

### Networks

The Overview tab shows all IPAM subnets assigned to this site. Click any subnet row to navigate directly to that subnet in the IPAM module.

---

## Filtering by Site

Most views in Stratora support site-based filtering:

- **Node list** — filter by site to see only nodes at a specific location
- **Alerts** — filter alerts by site to focus on a location during an incident
- **Dashboards** — scope dashboard views to a single site
- **IPAM** — view subnets and addresses scoped to a site
- **[Reports](../monitoring/reports/overview.md)** — generate per-site reports for health summaries and compliance

---
sidebar_label: Sites
title: Sites
---

# Sites

A **site** represents a physical location or logical grouping of infrastructure — a data center, branch office, factory floor, or remote closet. Sites are the top-level organizational unit in Stratora. Every [node](./nodes.md) must belong to a site.

Sites serve three purposes:

1. **Organization** — group nodes by location so operators can quickly scope dashboards, alerts, and views to what matters
2. **Collector assignment** — each site has a collector (or an HA pair of collectors), so nodes added to a site automatically get polled by the right collector in the right network
3. **Network documentation** — sites contain network definitions (CIDRs, VLANs, gateways) that feed into [IPAM](./ipam.md) and discovery scans

![Sites list — sortable table showing each site's health score, 24h trend, networks, node counts, and collector](/img/infrastructure/sites-overview-list.png)

The **Collector** column shows the site's collector or HA pair, with a **Failed over** badge while the site runs on its failover partner. Sort by **Health** to put the worst sites first, or by **Score** to put the lowest scores first (sites with no score stay at the end).

---

## Creating a Site

Navigate to **Infrastructure → Sites** and click **Add Site**. Add Site and Edit Site are a four-step wizard: **Details**, **Location**, **Root Devices** and **Review**. Nothing is saved until you click **Save** on Review.

| Step | Fields |
|------|--------|
| **Details** | Name (required, for example "US-NYC-01"), description, and the site's **Collector**. See [Collector](#collector) |
| **Location** | Address and coordinates for the world map, or **Don't show on maps** |
| **Root Devices** | The devices the site depends on. See [Root devices](#root-devices) |
| **Review** | A summary of the site, its root devices, when it will count as unreachable, and whether Site Unreachable alerting is off |

When adding a site the steps open in order; when editing, every step can be opened from the step list.

:::tip
Nodes added to a site are assigned to the site's collector automatically. This is the easiest way to make sure remote-site nodes are polled by the correct local collector.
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
Moving a node to a site with a different collector will trigger a collector reassignment. The node's metrics will briefly pause while the old collector drops the target and the new collector picks it up (typically within 10–15 seconds).
:::

---

## Site Health

Each site has a health status worked out from its nodes. The Sites page, the site page, Home, the dashboard Site Health panel, the health history, the site reports and the world map pins all use the same rule.

| Status | Meaning |
|--------|---------|
| **Healthy** | All nodes at this site are healthy |
| **Degraded** | One or more nodes have warning-level alerts, or a node's state is unknown |
| **Critical** | One or more nodes have critical-level alerts or are offline |
| **Offline** | Every node not in maintenance is offline |
| **Maintenance** | The site is in a maintenance window |
| **Partly reporting** | No node is down, but some nodes have no monitoring data. Shown in gray with its counts, for example "1 up · 2 starting · 9 no data", and a score such as "100% of 1 reporting". Never shown as Healthy |
| **Down, rest no data** | No node is up, at least one is confirmed down and the rest have no data. Shown with its counts in the critical colour, for example "1 down · 5 no data" |
| **No monitoring data** | Stratora can't confirm the state of any node. No score is shown |

A site's status and score count only the nodes whose state is known. Nodes still discovering or stabilizing count as starting, not up. An hour with no data in the health history reads **No Data**. The colours are listed on [Status Colors](../monitoring/status-colors.md).

The site health view shows a summary with counts of healthy, degraded, critical, offline and unknown nodes. This is available from:

- **Home → Sites** — a per-site rollup
- **World Map** — if latitude/longitude are set, sites appear on the map with color-coded health
- **Site detail view** — full breakdown of node health within the site

![Site health overview — sortable table showing each site's health score, node counts, and 24h trend](/img/infrastructure/sites-overview-list.png)

---

<a id="preferred-collector"></a>

## Collector

Each site runs on one **Collector** choice, set on the **Details** step of the site wizard: a single collector, or an [HA pair](../collection/collectors.md) of two remote collectors.

### Why This Matters

In distributed deployments, you typically have one collector per physical site. The site's collector:

- polls the nodes added to the site, so you don't need to pick a collector for every node;
- polls the devices imported from a discovery scan at the site. See [Discovery](../collection/discovery.md) for which collector runs a scan.

<a id="collector-failover"></a>

### If the collector goes offline

For a **single collector**, choose what happens under **If it goes offline**:

- **Move to the server's collector** (the default). The site's nodes move to the Stratora server's own collector when the site's collector has been offline for 3 minutes, and move back once it has stayed back online. The server's collector must be able to reach the site's devices.
- **Stay on this collector**. The site never fails over. Use it for sites the server cannot reach, such as segmented or OT networks. The nodes have no data while the collector is down, and the built-in **Collector Offline** alert covers the outage.

For an **HA pair**, the site runs on the pair's preferred collector and moves to its standby when the preferred one has been offline for 3 minutes. It never moves to the server's collector. It returns to the preferred collector once that collector has stayed back online and its metrics reach the server again.

Failover never goes further than the partner. If both are down, the nodes stay where they are and the Collector Failover alert fires. **How failover works** on the Details step sums this up.

![Edit site, Details step, with the site's collector setting](/img/infrastructure/site-edit-failover.png)

While a site is failed over, the site page names the collector its nodes moved to, and says plainly when both collectors are down. Choosing **Stay** while the site is failed over moves its nodes back to the collector at once, even if it is offline.

:::tip
You can override the collector on individual nodes. The site's collector is a default, not a hard constraint. See [Assign Collector](./nodes.md#assign-collector).
:::

---

## Root devices

Root devices are the devices a site depends on, such as its firewall, router or WAN switch (for example `NYC-MDF-FW01` and `NYC-CORE-SW01`). When every root device at a site is down, the site counts as down and Stratora raises one **Site Unreachable** alert for it. Without root devices, Site Unreachable fires when every monitored device at the site is down. Site Unreachable is on for new installs and off on upgraded installs until an admin enables it under [Alert Configurations](../alerting/alert-configurations.md).

Choose them on the **Root Devices** step of the site wizard:

- search by hostname or IP, and filter **All**, **Suggested** or **Selected**;
- firewalls, routers, WAN circuits and switches named core or WAN are marked **Suggested**, but nothing is ticked for you;
- at a site that hosts a remote collector, each device is tagged **On-site collector** or **Off-site collector**;
- **How alerting works**, at the end of the step, explains what is held and what still notifies.

Each root device change is saved as a node update and recorded in the audit log. You can also tick **Root device for its site** in a node's Edit dialog. Users who cannot edit sites and nodes see the list read-only.

**Prompts.** A new site has no devices yet, so its Root Devices step says to add devices first. When Add Node brings a site to 2 devices, Stratora asks once: **Configure Root Devices** or **Later**. The setup wizard's last step lists each site it created, with **Configure Root Devices** for sites that have at least 2 devices.

**Sites without root devices.** A site with 2 or more devices and no root devices shows a small **No root devices configured** marker on the Sites page and the site page, and Home lists "N sites have no root devices configured" under Recommended actions. To stop a site being flagged, tick **This site doesn't need root devices** on the Root Devices step. This does not change alerting, is recorded in the audit log, and is offered only while no root devices are selected. The site page then shows "Root devices: marked as not needed" with **Undo**.

---

## Site Detail Page

Clicking any site opens the site detail page, which provides a complete view of everything at that location across nine tabs. A **Timeline** link at the end of the tab row opens the Incident Timeline filtered to this site.

| Tab | Content |
|-----|---------|
| **Overview** | Health score, 24h health history, site details (including the collector the site runs on now, and why), IPAM networks, node health breakdown, device type breakdown |
| **Dashboard** | Auto-generated site dashboard with live metrics panels — including a virtualization section when the site runs hypervisors (see [Dashboards](../monitoring/dashboards.md#virtualization-dashboards)) |
| **Nodes** | All nodes at this site — health status, type, IP address, last seen |
| **Topology** | Network topology map scoped to this site |
| **Racks** | Rack diagrams for this site |
| **Facility** | Shown to users who can view facility maps. Floor plans with live status for nodes, racks and spaces (see [Facility Maps](../monitoring/facility-maps.md)) |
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

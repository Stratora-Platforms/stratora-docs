---
sidebar_label: Node Page
title: Node Page
---

# Node Page

Every [node](./nodes.md) has its own page. Open it by clicking the node on the **Nodes** list, in search, on a site's Nodes tab, or with **Open node page** in the node side panel of a map, rack or floor plan.

The page has a header and a row of tabs. The tab you are on is kept in the page address (`?tab=`), so a reload, the browser's Back button and a shared link open the same tab.

---

## Header

The header is the same on every tab:

- the node's name, and a back button to the Nodes list;
- its status, with the reason when the problem is the node's own (for example "SNMP not responding" or "Data stopped from the agent", with since when);
- **Stratora Agent** and **Collector** chips when the node runs the agent or hosts a collector, and the roles the agent detected;
- the IP address, the site (a link), the OS and the node type;
- a second line with the assigned collector and the agent version;
- **Muted** with **Unmute** when someone muted the node by hand;
- **Refresh**, and **Edit** and **Delete** for users who may use them.

---

## Tabs

A node shows only the tabs that apply to it. A tab that applies but needs setup says what is missing, for example "Install the Stratora Agent to monitor this node's services."

| Tab | What it shows | Which nodes |
|-----|---------------|-------------|
| **Overview** | Status strip, System Details, Collection & Agent, Storage, active alerts and a timeline preview | All |
| **Performance** | The node's charts, grouped by Compute, Network & Reachability, Storage and Device-specific | All. A node with no template says to assign one |
| **Services** | Monitored services and their state | Windows and Linux servers |
| **Applications** | Installed software | Windows and Linux servers |
| **Alerts** | The node's alerts | All, for users who can view alerts |
| **Timeline** | The Incident Timeline for this node | All, for users who can view alerts |
| **Inventory** | The node's details in sections, and the hypervisor rosters | All |
| **Topology** | The node's recorded relations | All but checks (HTTP, ping, certificate and port checks) |

The time range is shared by every tab. Change it on one tab (with the time controls, by dragging across a chart, or with **Now**) and the other tabs use it too. Each tab loads its data only while it is open.

### Overview

- **Status strip**: status, active alerts (each open alert counts once) and the node's main metrics with a sparkline. A value older than its freshness window is labelled **Last** with its sample time. Missing data reads **No data**, never 0. A metric that needs the agent on a server without it reads **Needs the agent**.
- **System Details**: hostname, device type, environment, groups and similar fields.
- **Collection & Agent**:
  - **Reachability**: the collector's newest ping.
  - **Data Collection**: Receiving, Delayed, No data or Unknown. "Receiving (ping only)" means the node answers pings but its agent or SNMP data has stopped. The reason is shown, for example "Its credential is disabled, so only ping is polled".
  - **Unreachable Alert**: shown only when a Node Unreachable alert is held back, with the reason, for example "Held: collector alert open" or "Held: waiting for Collector Offline", and a link to the alert that holds it.
  - **Collector** (and **Failover** while the site is failed over), **Agent Version**, **Agent Check-in** and **SNMP** (Responding or Not responding).
- **Storage**: each volume, where its figures come from and when they were sampled.
- **Active Alerts** and an **Incident Timeline** preview.

### Performance

A dashboard of this node's own metrics, built from its device template. Each chart is one metric. An alert on that metric is drawn on its chart, with its thresholds. Gaps in the data stay gaps; nothing is filled in. An offline node keeps its history and its last value with that value's time. Drag across a chart to zoom the time range; the crosshair follows on every chart of the tab.

If the panels cannot be loaded, the tab says "Panels could not be loaded" with the reason and **Retry**.

### Services

The services the agent monitors on this node: service, display name, status, monitoring, open alerts and when it was last observed. A monitored service that stopped reporting stays listed with when it was last seen (up to 30 days back). Users who may edit the node can open **Configure Services**.

### Applications

The software installed on a Windows or Linux server, as the Stratora Agent reports it:

- **Windows**: Programs and Features entries. **Linux**: dpkg or rpm packages.
- Only machine-wide installs. Per-user installs are not collected.
- The agent checks every hour and sends the list when it changed. It also sends it on a set interval: once a day by default. Change the interval under [Settings](../administration/settings.md), with an override per site or node group. A node in several groups uses the shortest group override, else its site's, else the setting.
- The table searches, sorts and pages: name, version, publisher, architecture and install date. It shows when and from where the list was collected, and marks approximate install dates.
- **Scan now** asks the agent to collect the list at once. It needs permission to edit the node. Anyone who can view the node can see the tab.
- The tab says plainly when the agent is too old to report software, has not reported yet, could not read the list, or has not confirmed it recently.

### Alerts

The Alerts page's table for this node: open alerts whatever the time range, and closed alerts in the page's range. Acknowledge, escalate and reset work as on the [Alerts](../alerting/alerts.md) page, with the same permissions. Click an alert to open its details in place.

### Timeline

The Incident Timeline, limited to what Stratora records for this node: its alerts, status changes, maintenance and changes. Zoom and range steps here move the time range of the whole page.

### Inventory

The node's details in sections: Identity, Operating System, Hardware, Network, SNMP, Stratora Agent, Monitoring, and Site and Groups. Each field reads the same as its column on the Nodes page, and a field without a value is left out. Hypervisor nodes also list their rosters here: the guests of a Proxmox VE or Hyper-V host, and the managed hosts, VMs and datastores of a vCenter (see [Virtualization](../collection/virtualization.md)).

### Topology

The node's relations as Stratora records them, drawn around the node in the style of the topology maps, and listed in a searchable table:

- links drawn on [topology maps](../monitoring/maps.md#topology-maps), with their interfaces and live link state;
- the hypervisor the node runs on, and the guests it hosts;
- the other nodes in its rack and in the room or closet that holds it.

A link with no live state reads as unknown, never as up. Rack, room and virtualization relations are drawn as still lines. A guest's power state shows only while the hypervisor's inventory is current; otherwise the tab shows the last reported state with its age, marked stale.

Nothing is guessed: a guest is linked to a monitored node only when both its IP address and its name match. Stratora does not collect LLDP or CDP neighbours, and the tab says so.

---

## Old links

Links to the old single-page node view still work. A link to the panels opens **Performance**, a link to the services opens **Services**, and a link to a hypervisor's guest list opens **Inventory**.

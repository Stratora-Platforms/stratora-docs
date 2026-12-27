---
sidebar_label: Nodes
title: Nodes
---

# Nodes

A **node** is any device Stratora monitors — a Windows server, Linux box, network switch, firewall, NAS, VMware host, or anything reachable by SNMP, an agent, or a ping. Nodes are the core unit of monitoring: every metric, alert, and dashboard panel ties back to a node.

Every node belongs to a [site](./sites.md) and is assigned a device template that determines what gets collected. Nodes can also be organized into [node groups](./node-groups.md) for filtering and management.

---

![Nodes list — sortable table showing name, IP, type, site, health, and last-seen for all monitored nodes](/img/infrastructure/nodes-list.png)

Opened from Home's **Total Nodes** card, the list shows the same approved, active nodes, with the same count ("N active nodes"). The status filter includes **No data**, **Unknown**, **Stabilizing** and **Muted**. When a refresh fails, the list stays on screen and says that it is out of date.

## Node Types

| Type | Protocol | Examples |
|------|----------|---------|
| Windows Server | Agent (Telegraf) | Domain controllers, SQL servers, IIS, Hyper-V hosts |
| Linux Server | Agent (Telegraf) | Web servers, database servers, Docker hosts |
| Network Switch | SNMP | Cisco Catalyst, Cisco SG300/CBS, Ubiquiti UniFi |
| Firewall | SNMP | Palo Alto PA series |
| Storage (NAS/SAN) | SNMP | Synology, QNAP |
| vCenter Server Appliance | vSphere API | VMware vCenter — full inventory + management-plane view |
| VMware Host | SNMP | ESXi hosts — per-host enrichment (memory overcommit + host-alert attribution) |
| Proxmox VE | Proxmox VE API | Proxmox VE hosts and clusters (one cluster-wide token) |
| Wi-Fi Controller / AP | SNMP | Aruba Instant APs |
| HTTP/HTTPS Endpoint | HTTP | Web apps, APIs, public URLs |
| Ping | ICMP | Any IP-reachable device |

:::note Virtualization node types
Onboard hypervisors through the guided add-paths — see [Virtualization](../collection/virtualization.md). **Hyper-V** hosts are **Windows Server** nodes: install the Stratora Agent and it self-reports the Hyper-V role (there is no separate Hyper-V node type). For **vSphere**, onboard the **vCenter Server Appliance** for inventory and add each ESXi host as a **VMware Host** node for host-level alerts and memory overcommit.
:::

---

## Adding Nodes

There are three ways to add nodes to Stratora.

### Manual Creation

Navigate to **Infrastructure → Nodes** and click **Add Node**. You'll need:

- **Name** — display name for the node
- **IP Address** — must be reachable from the assigned collector
- **Node Type** — select from the dropdown (Windows Server, Network Switch, etc.)
- **Site** — every node must be assigned to a site (required)
- **Device Template** — determines what metrics are collected. The template must suit the node type: Stratora refuses, for example, a printer template on a firewall, with a message naming both
- **Credentials** — SNMP community, API keys, or other authentication as required by the template

The node enters **Discovering** status until the first metrics arrive.

### Root devices

In the node's **Edit** dialog, tick **Root device for its site** for the devices a site depends on, such as its firewall, router or WAN switch. When every root device at a site is down, Stratora raises one Site Unreachable alert for the site. You can also choose a site's root devices on the **Root Devices** step of the site's Edit dialog. See [Sites](./sites.md#root-devices).

### Via Discovery Import

Run a [network discovery scan](../collection/discovery.md) against a subnet. Stratora probes each host with ICMP, SNMP, HTTP banners, and other signals to identify device types and auto-match templates. You then review the results and import selected devices as nodes.

During import, Stratora automatically:
- Sets the node type based on fingerprinting results
- Assigns the best-matching device template
- Populates SNMP system fields (sysDescr, sysObjectID, sysName)
- Assigns the node to the site where the discovery was run
- Creates an [IPAM](./ipam.md) address record for the discovered IP

### Via Agent Enrollment

When you install the Stratora Agent on a Windows or Linux server, the agent registers itself with the Stratora server during first startup. The node appears in **Infrastructure → Nodes** with a **Pending** approval status. Once you approve the node, monitoring begins.

See [Enrollment](../collection/enrollment.md) for installation and registration details.

:::tip
Agent-enrolled nodes automatically detect installed roles and services. For example, a Windows server running Active Directory will have LDAP, DNS, and DHCP metrics collected without extra configuration.
:::

---

## Node Page

Click any node to open its page. The page has tabs for Overview, Performance, Services, Applications, Alerts, Timeline, Inventory and Topology; each node shows the tabs that apply to it. See [Node Page](./node-detail.md).

### Key Metrics by Type

| Node Type | Primary Metrics |
|-----------|----------------|
| Windows/Linux Server | CPU (per-core), memory, disk usage/IO, network throughput, services, uptime |
| Network Switch | Port status grid, CPU, per-interface traffic (TX/RX), interface errors |
| Firewall | Management/data-plane CPU, active sessions, throughput, connections/sec, HA state |
| NAS/Storage | Disk health, RAID status, volume capacity, temperature, read/write IO |
| vCenter Server Appliance | Managed hosts, VMs (with run-state), datastores, per-host CPU/memory/network — the management-plane view |
| VMware Host (ESXi) | Host CPU/memory, memory overcommit, VM count, datastore usage, per-vmnic throughput |
| Proxmox VE | Cluster health, guests, storage, capacity |
| Wi-Fi Controller / AP | Connected clients by SSID, radio utilization, AP memory/CPU |
| HTTP/HTTPS | Response time, HTTP status code, availability percentage, SSL certificate expiry |
| Ping | Response time (min/avg/max), packet loss |

### Virtualization node detail

Hypervisor nodes list platform-specific rosters on the **Inventory** tab of their page:

- **vCenter Server Appliance** — a **managed-hosts roster** (each ESXi host with connection state and VM count; hosts you've also onboarded as VMware Host nodes link straight to their own page), a **cross-host VM roster** (every managed VM with run-state, guest OS, and uptime), and a **datastores** table (capacity and thin-provisioning headroom). See [Virtualization](../collection/virtualization.md#vcenter-management-plane-node-view).
- **Proxmox VE and Hyper-V** — guests, storage, and cluster panels for the platform.

VM and host run-state uses the same **canonical at-a-glance status indicators** as everything else in Stratora — a stopped VM reads the same way a down switch does.

---

## Health Status

Every node has a health status that reflects its current state. Status is evaluated automatically by the alert engine on a 10-second cycle.

| Status | Meaning |
|--------|---------|
| **Discovering** | Node was just added — waiting for the first metrics to arrive |
| **Stabilizing** | Node is recovering after a change; its state has not settled yet |
| **Healthy** | Node is reachable and all metrics are within normal thresholds (shown as **Online** in the Nodes list filter) |
| **Degraded** | Node is reachable but one or more metrics have crossed a warning threshold |
| **Critical** | Node is reachable but one or more metrics have crossed a critical threshold |
| **Offline** | The node is unreachable — no ping reply. Detected fast by the Node Unreachable alert (~30 seconds), not a multi-minute staleness window |
| **No data** | Stratora has no fresh data for the node: its collector is not delivering, it waits for a new collector's first data, it has no collector and no agent, or the alert engine is paused. Hover it to see since when. It is never shown as Online |
| **Unknown** | The node's state can't be determined, for example because the metrics database can't be read |
| **Maintenance** | Node is in a scheduled or manual maintenance window (alerts suppressed) |

Maintenance and Stabilizing win over No data. A node with no data is never reported down because of it.

When the problem is the node's own, its status says why in a few words, with since when: for example "SNMP not responding", or "Data stopped from the agent".

**Last seen** is the time of the node's newest real sample. Failed pings don't count.

The colours of these states are listed on [Status Colors](../monitoring/status-colors.md).

:::info
Health status is driven by [alert configurations](../alerting/alert-configurations.md). The highest-severity active alert determines the node's status. If no alerts are firing and the node is reachable, it shows as **Healthy**. Muted alerts still count: muting stops the notifications, but the problem is still there. Test alerts don't change a node's health.
:::

---

## Bulk Actions

Select multiple nodes from the node list to perform bulk operations. Select-all selects only the rows that match the current search and filters, and the "X of N selected" count counts the rows shown. A bulk action tries every selected node: one that fails does not stop the rest, and the dialog gives the reasons in one line.

### Assign to Site

Move selected nodes to a different site. Useful when reorganizing after initial setup or when a new site is created.

- Select nodes → **Actions → Move to Site** → choose target site
- Up to 500 nodes per operation
- Nodes already in the target site are skipped automatically

### Assign Collector

Change which collector polls the selected nodes. When you reassign a collector, the old collector's configuration is regenerated to remove the nodes, and the new collector picks them up on its next config pull (within ~10 seconds).

A collector you set on a node by hand stays set: the site's failover, failback and a change of the site's collector leave the node on it, and the Nodes list marks its collector **Set on device**. If that collector is an HA pair's preferred member, the node follows the pair. Assigning the site's own collector again, removing the collector, moving the node to another site, or deleting or revoking the collector makes the node follow its site again.

### Maintenance Mode

Place selected nodes into maintenance mode to suppress alerts during planned work. See [Maintenance](../alerting/maintenance.md) for details.

---

## Approval Workflow

Nodes registered via agent enrollment arrive with **Pending** approval status. This prevents unknown devices from being monitored automatically.

From the node list or detail view:
- **Approve** — activates monitoring, the collector begins polling
- **Reject** — marks the node as rejected, no monitoring occurs

:::warning
Rejected nodes remain in the database but are excluded from monitoring and dashboards. You can approve a rejected node later if needed.
:::

### Nodes installed with a remote collector

The Collector MSI installs a Stratora Agent alongside the collector. Once that agent has registered, and while the collector waits for approval, that agent's node is decided together with it (Stratora pairs them when both enrolled with the same enrollment token and from the same address): in the pending list the node shows **(with collector *name*)**, and approving or rejecting it also approves or rejects the collector. Only an administrator can decide this pair. The collectors themselves are listed on this page under **Collectors waiting for approval**. See [Approving a Remote Collector](../collection/collectors.md#approving-a-remote-collector).

---

## Node Fields Reference

| Field | Description | Source |
|-------|-------------|--------|
| Name | Display name | Manual or agent hostname |
| IP Address | IPv4 address | Manual or discovery |
| Hostname | Device hostname. A host that registers again with its name in another case (`NYC-CORE-SW01` after `nyc-core-sw01`) finds its existing node | Agent or DNS |
| Node Type | Device category | Manual, discovery, or agent |
| Site | Parent site | Manual (required) |
| Template | Device template | Manual or discovery auto-match |
| Environment | production, staging, or development | Manual (default: production) |
| Node Groups | Color-coded group memberships | Manual |
| OS Name / Version | Operating system | Agent or SNMP sysDescr |
| Manufacturer / Model | Hardware info | Agent (WMI/DMI) or SNMP |
| Serial Number | Device serial | Agent or SNMP |
| SNMP sysObjectID | Vendor enterprise OID | SNMP probe |
| Last Seen | Time of the newest real sample. Failed pings don't count | Automatic |

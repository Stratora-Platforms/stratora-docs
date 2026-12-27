---
sidebar_label: Collector HA Pairs
title: Collector HA Pairs
---

# Collector HA Pairs

An **HA pair** is two approved remote collectors: a **preferred** collector and a **standby**. A site on a pair runs on the preferred collector and moves to the standby when the preferred collector goes offline. It never moves to the Stratora server's collector. Use a pair for sites the server cannot reach, such as segmented or OT networks, where you still want a second collector to take over.

Sites on a single collector keep failing over to the server's collector, or stay on their collector. See [Collectors → Assigning Collectors to Sites](./collectors.md#assigning-collectors-to-sites).

Creating, editing and deleting pairs needs the Admin role.

---

## Before You Start

- Install and approve both collectors. See [Install a Remote Collector](/docs/installation/remote-collector) and [Approving a Remote Collector](./collectors.md#approving-a-remote-collector).
- **The standby must reach the same devices** as the preferred collector: the same subnets, firewall rules and SNMP access.
- The server's own collector cannot be a pair member.

---

## Creating a Pair

The **HA pairs** tab appears on **Collection → Collectors** once two approved remote collectors exist (or a pair does).

1. Open the **HA pairs** tab and create a pair.
2. **Members**: enter a name, then pick the **Preferred** and the **Standby** collector. The wizard notes when a collector is already in another pair or is offline.
3. **Review**: check the members. When you edit a pair that sites already use, it shows how many sites and nodes use it, and warns before saving when the change moves nodes now.

Then open each site that should use the pair and choose the pair as its **Collector**. See [Sites](../infrastructure/sites.md).

Collectors in a pair show an **HA: *pair name*** chip, and each collector's details list its pairs.

A pair that sites use cannot be deleted: the dialog lists those sites. Move them to another collector first.

---

## The HA Pairs Tab

Each pair shows:

| Column | Content |
|---|---|
| Preferred, Standby | Each collector and its status |
| Active | Which member runs the pair's sites now |
| Health | **OK**, **Degraded** (with the reason, for example the standby is offline or not ready) or **Down** |
| Sites, Nodes | How many sites use the pair, and their total nodes: the load the standby takes on |

---

## How Failover Works

- **Failover** starts after the preferred collector has been offline for 3 minutes. A collector counts as offline when its heartbeat and its data have both stopped.
- **Return**: the sites move back once the preferred collector has stayed back online and the server has accepted metrics from it again. Until then the tab says "Returning once the preferred member's metrics land".
- **Flap hold**: a pair that has failed over 3 times within 30 minutes stays on its standby until the preferred collector has been stable for 10 minutes. The tab says when it returns, for example "Returning after 14:28 (flap hold)".
- **No further than the partner**: if the standby is not healthy too (offline, not approved, or its metrics not landing), nothing moves, and the Collector Failover alert says no healthy collector can take over.
- **Scans follow the pair**: scan work queued for a pair's sites moves to the standby after a failover. See [Remote Scanning](./remote-scanning.md).

The site page shows the collector a site runs on now and why, and its failover banner names the collector the nodes moved to. It says plainly when both collectors are down.

---

## Standby Readiness

A standby polls nothing at the pair's sites while the preferred collector runs them. To tell whether it could take over, Stratora checks that the standby:

- checks in and its own metrics reach the server;
- gets answers from each site: once a minute it pings up to 3 devices per site (30 in all) that the preferred collector already monitors. These test pings are kept apart from the devices' own ping data.

If none of a site's sampled devices answers the standby for 5 minutes while they still answer the active collector, the pair reads **Degraded: standby's test pings to a site get no answer**, and the Collector Failover alert raises its "no healthy standby" warning with the reason. During a site outage nothing is blamed on the standby. Before the first test results arrive, or for a site left out by the 30-device limit, the standby is shown as not ready with "reach to these sites is unknown", and no alert fires.

Readiness does not block failover: if the preferred collector goes down, its sites still move to a standby that is online and delivering.

---

## Alerts

The built-in **Collector Failover** alert raises a warning when a pair fails over, a warning while the standby is not healthy, and a critical alert when no healthy collector can take over. On an install upgraded from an earlier release, it notifies nobody until you assign an escalation team to it. See [Collectors → Collector Failover alert](./collectors.md#collector-failover-alert).

**Collector Offline** and **Collector Metrics Stale** still report each member on its own.

## Related

- [Collectors](./collectors.md)
- [Sites](../infrastructure/sites.md)
- [Remote Scanning](./remote-scanning.md)

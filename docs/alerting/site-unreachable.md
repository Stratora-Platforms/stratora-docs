---
sidebar_label: Site Unreachable
title: Site Unreachable
---

# Site Unreachable

When a whole site goes dark, for example because its WAN link or firewall fails, every device there stops answering. **Site Unreachable** is a built-in alert that turns that into **one** notification for the site, instead of one per device.

---

## When It Fires

Site Unreachable fires when, for 2 evaluation cycles (20 seconds):

- every monitored device at the site is down, or
- the site has [root devices](#root-devices) and every root device is down.

A site needs at least 2 counted devices. The alert resolves once the site has not been down for 2 minutes. A site that comes back briefly and drops again within those 2 minutes stays one outage.

A device that still delivers data is never treated as down. If its ping fails but it still sends SNMP, agent, API or WMI data, or passes its HTTP check, it counts as answering. So a site where only ping is blocked is not reported unreachable.

:::info On for new installs, off on upgrades
Site Unreachable is **on** for new installs and **off** on installs upgraded from an earlier release. To turn it on, open **Alerting → Alert Configurations**, find Site Unreachable and enable it. It has **no escalation team** out of the box: assign one, or nothing is sent and device alerts notify exactly as before.
:::

---

## Root Devices

Root devices are the devices a site depends on, such as its firewall, router or WAN switch. With root devices set, Site Unreachable fires as soon as all of them are down, even if other devices at the site have not yet been seen as down.

To set them:

- **Add site** and **Edit site** have a **Root Devices** step (Details, Location, Root Devices, Review). Search by hostname or IP, filter by **All**, **Suggested** or **Selected**, and tick the devices. Firewalls, routers, WAN circuits, and switches named core or WAN are marked **Suggested**, but nothing is ticked for you.
- Or tick **Root device for its site** in a node's Edit dialog.

At a site that hosts a remote collector, each device is tagged **On-site collector** or **Off-site collector**, with a matching filter. One **Save** on the Review step saves the site details and its root devices together. Each change is recorded in the audit log.

For example, at the site `DE-FRA-01` you might mark the firewall `FRA-MDF-FW01` and the core switch `FRA-CORE-SW01` as root devices.

### Prompts and flags

- When Add Node brings a site to 2 devices, Stratora asks once: **Configure Root Devices** or **Later**. The setup wizard's last step lists each site it created, with **Configure Root Devices** for sites that have at least 2 devices.
- Home lists "N sites have no root devices configured" under Recommended actions, and the Sites table and site page show a small **No root devices configured** marker. Sites with fewer than 2 devices are never flagged.
- If a site does not need root devices, tick **This site doesn't need root devices** on the Root Devices step. This stops the flag and does not change alerting. The site page then shows "Root devices: marked as not needed", with **Undo**.

Wherever root devices are explained, Stratora also shows Site Unreachable's state, with **Enable Site Unreachable Alerting** when it is off and **Assign Escalation Team** when it has none, for users who can change it.

Only users who can edit sites and nodes see these prompts and actions.

---

## What Happens to Device Alerts

Device alerts at a site in outage are still **created and kept open**, so node health and site availability are unchanged. What changes is whether they notify.

A device alert is **suppressed** (sends no notification of its own) only when all of these hold:

- its device is down or has no data;
- it goes to the **same escalation team** as Site Unreachable;
- that team is enabled, has at least one enabled channel, and is inside its active hours.

Suppressed alerts are marked **Suppressed by site outage** in the Alerts list and the alert detail, are listed under the site alert as linked alerts, and appear in a **Same site outage** group on the [Incident Timeline](./incident-timeline.md). Home, the site pages and reports count the outage as one alert.

Only alerts a down device raises without delivering data can be suppressed: Node Unreachable, the ping alerts (High Packet Loss, High Latency, High Jitter), Agent Heartbeat Lost, Agent Not Reporting and HTTP Endpoint Down. Interface, CPU, disk and service alerts come from fresh data, so they always notify.

If a condition stops holding during the outage (the team can no longer deliver, a device answers again, or a device moves to another site), its alerts are released and notify at once.

Device alerts that notified **before** the outage was confirmed stop escalating while it lasts and send no resolution notice; the site alert's resolution covers them. If such a device is still down when the outage ends, its escalation resumes where it stopped.

Devices still down 5 minutes after the site recovers notify on their own, with a note naming the outage.

---

## Holds

While Stratora checks whether a whole site is down, down alerts at that site are **held for up to 60 seconds**. If the site is not down, they notify, at most 60 seconds late.

A site is checked (held) when at least half of its monitored devices, any root device, or at least 2 devices within a minute go down. A single device failing is not delayed, except at a site with only 2 monitored devices, or when it is a root device.

---

## Sites With Their Own Collector

At a site polled by its own remote collector, a site link failure cuts the collector off too, so the devices have no data and the outage shows as one **Collector Offline** alert. To get Site Unreachable for such a site, mark root devices that are polled by a collector outside the site.


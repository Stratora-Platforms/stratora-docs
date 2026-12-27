---
sidebar_label: Incident Timeline
title: Incident Timeline
---

# Incident Timeline

The **Incident Timeline** puts alerts, node status, monitoring gaps, events and changes on one time axis, so you can see what happened, in what order, and what else was going on at the time.

---

## Where to Find It

- **Alerting → Incident Timeline**: the whole estate, or the sites you choose.
- A site's **Timeline** tab: opens the Incident Timeline filtered to that site.
- A node's **Timeline** tab: the same lanes for one node. A node's timeline can show up to 90 days.
- An alert's details: a small timeline of the alert's node around the time it fired. **Open in Incident Timeline** opens the full page on the same time, with the alert in focus.

Every role can open the Incident Timeline (it needs the `alert:view` permission). Configuration changes and security events are shown to administrators only.

---

## Reading the Timeline

The page opens on the **last 30 minutes** of a **Last 24 hours** range, and stays **Live**: it refreshes every 30 seconds and follows the current time. The summary row says what the visible window holds, for example "34 alerts · 23 nodes · 7 events · 0 changes".

### Lanes

| Row | What it shows |
|-----|---------------|
| **Alerts** | Each alert as a bar from when it fired to when it closed, with its severity. Muted or suppressed alerts are marked |
| **Nodes** | Each node's status over time |
| **Monitoring** | When Stratora could not monitor devices: collectors offline or not delivering data, failovers to a partner collector, "no healthy collector" periods, sites with no monitoring data, and data that arrived late |
| **Events** | Status changes, collector events, escalations, notifications, system events and (administrators) security events |
| **Changes** | Maintenance windows starting and ending, and (administrators) configuration changes from the audit log |

Use **Lanes** in the header to hide kinds of activity you don't need. Hidden lanes leave the drawing and the summary, but their items stay in the details panels. The **Key** explains every mark and colour, and says what a filter hides.

### Choosing what to show

- **Range**: the time range picker (with Refresh) sets the range, up to 7 days on the Incident Timeline page.
- **Sites**: shows **All sites** by default. Choose one or more sites from a searchable list (only sites you can view). Alerts, node status, maintenance and changes then show those sites and their nodes; collector events show the collectors that serve them; the System lane shows those sites plus server-wide events with no site, such as upgrades and restarts. Security events show with All sites only.
- The choices are kept in the page link, so a reload, the browser's back button and a shared link keep them.

### Moving around

- **Zoom presets** (5m, 15m, 30m, 1h, 6h, 12h, 24h), **+** and **−**, and **‹ ›** to step the range.
- Over the lanes, a vertical wheel or two-finger scroll zooms around the pointer; Ctrl/⌘+wheel or a trackpad pinch zooms anywhere over the lanes; a horizontal swipe or Shift+wheel pans.
- The overview strip under the lanes shows the whole range; drag in it to choose the window.
- Keyboard: the arrow keys move the cursor and step between rows, Shift+arrow moves one bucket, Home and End go to the window's start or end, Enter selects the item at the cursor.

While Live, zooming keeps the window ending at now. Picking an absolute range, stepping, dragging the window away from now or placing a cursor freezes the view in history; **Go live** returns to the live view.

---

## Details Panels

Under the lanes, three panels follow the item you selected (or the item at the cursor):

- **Event Details**: what the item is, when it happened, and its details.
- **Correlated activity**: everything in the item's correlation window. For an alert this runs from 15 minutes before it fired to 5 minutes after it closed; otherwise 15 minutes before to 5 minutes after the cursor.
- **Related infrastructure**: what is related to the selected alert or node, in groups: Possible causes, **Same site outage**, Same node, Same collector, Connected, same rack or same space, Same site, and Changes in the window.

On wide screens the panels sit side by side; you can drag their edges to resize them, and Stratora remembers the sizes in your browser. On phones they stack.

---

## Monitoring Gaps and No Data

The timeline never shows a device as up when Stratora could not see it:

- **No data** (a gray hatch over the last recorded status): the device's collector was offline or not delivering data, so its state is not known. A device confirmed down during that time stays red.
- **No record**: there is no record for that time at all, for example before the install or past the [retention](../administration/data-retention.md) period.
- **Data arrived late**: a collector that lost contact with the server kept its data and sent it later, so those minutes were not monitored live.
- **Late-data check paused**: for a while after a collector's configuration changes, Stratora cannot tell whether its data arrived late, and says so.

:::note The Monitoring row is approximate
It uses each device's current collector assignment, and site gaps come from hourly samples. Breaks of under about 100 seconds are not shown as late data, agent devices are not hatched, and collectors with no ping checks are not checked for late data.
:::

An alert recorded with an impossible time (for example while the server clock was wrong) says that its time is not known.

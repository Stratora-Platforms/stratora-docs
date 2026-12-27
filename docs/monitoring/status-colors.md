---
sidebar_label: Status Colors
title: Status Colors
---

# Status Colors

Stratora uses one set of status colours on every screen: node and site health, alerts, maps, racks, floor plans, dashboards, charts and the Incident Timeline. A colour always means the same state.

## The palette

| State | Colour | Hex | Meaning |
|-------|--------|-----|---------|
| **Healthy** | Green | `#22c55e` | Up and within all thresholds |
| **Degraded** (Warning) | Yellow | `#eab308` | Reachable, but one or more warning thresholds crossed |
| **Critical** | Orange | `#f97316` | Reachable, but in a critical condition |
| **Offline** | Red | `#ef4444` | Unreachable or down |
| **Maintenance** | Purple | `#a855f7` | In a maintenance window; alerting is suppressed |
| **Discovering** | Blue | `#3b82f6` | Newly added; first collection in progress |
| **Stabilizing** | Blue (as Discovering) | `#3b82f6` | Recovering after a change; state not settled yet. The label tells it apart from Discovering |
| **Unknown** | Gray | `#6b7280` | No data to decide the state |

Critical (orange) and Offline (red) are different states. Maintenance is always purple and Discovering always blue.

### No data

A node Stratora has no fresh data for shows **No data** in the Unknown gray, never its last stored status. This happens when its collector is not delivering, when it waits for a new collector's first data, when it has no collector and no agent, or while the alert engine is paused. Maintenance and Stabilizing still win over No data.

### Partly reporting sites

A site with no device down and some devices without data is **partly reporting**. It is drawn in gray with its counts, for example "1 up · 2 starting · 9 no data", and its score reads "100% of 1 reporting". It is never shown as Healthy.

A site where no device is up, at least one is confirmed down and the rest have no data shows its counts in the critical orange, for example "1 down · 5 no data".

### Incident Timeline

On the Incident Timeline, time when Stratora could not monitor a device (its collector offline, for example) is a gray diagonal hatch over the device's last recorded status. Time with no record at all (before the install, or past [data retention](../administration/data-retention.md)) has a finer hatch of its own. Collector outages on the Monitoring row are the only purple hatch.

## Rollup order

When one marker stands for several nodes (a rack, a site pin, a site's history, a timeline band), it shows the worst of their states, in this order (worst first):

1. Offline
2. Critical
3. Degraded
4. Warning
5. Unknown
6. Discovering
7. Stabilizing
8. Maintenance
9. Healthy

No data ranks with Unknown, just below it. Unknown and No data rank above Healthy: a rack with a node that reports no health is never shown as healthy, and time with no record never reads as up. An empty rack is Unknown. Lists that sort by status, such as the Up/Down Status panel, use the same order.

## Alert severities

| Severity | Colour |
|----------|--------|
| **Critical** | Orange |
| **Warning** | Yellow |
| **Info** | Blue |

## Alert states

| State | Shown as |
|-------|----------|
| **Active** | The alert's severity colour |
| **Acknowledged** | Neutral, with an "Acked" label |
| **Muted** or **Suppressed** | Purple, because alerting is paused on purpose |
| **Resolved** / closed | Neutral gray |

## How colour is used

- **Healthy is quiet.** A healthy item has a green dot; its label text stays neutral, with no coloured row or fill.
- **Other states** may use coloured text, a tinted badge or a coloured dot.
- **History is gray.** Resolved and past items are neutral gray, not the colour of the state they once had.
- **Zero is neutral.** A "0" in a Critical column is not orange.
- **Status colours mean status only.** Delete buttons, links and information notices use their own colours. Dashboard utilization bars use threshold colours: warning from 70% and critical from 85%, unless the panel sets its own thresholds.
- **Topology links** have their own rules: a link bound to an interface is green while the interface is up, red while it is down, amber while it is shut on purpose, and faded gray while its state is unknown. See [Maps](./maps.md#link-colours).

## Light and dark themes

Each state keeps its hue in both themes. In the light theme, status text uses a darker shade of the same hue so it stays readable on white; dots, fills and chart lines keep the colours above. In the dark theme, Offline, Maintenance and Unknown text uses a lighter shade so it stays readable on its tinted badge.

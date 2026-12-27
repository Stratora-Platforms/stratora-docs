---
sidebar_label: Site Health Report
sidebar_position: 4
title: Understanding the Site Health Report
---

# Understanding the Site Health Report

The **Site Health Report** provides a comprehensive view of infrastructure reliability over a defined period. It covers uptime, health scores, incident analysis, and trend data across your monitored sites — all formatted as a shareable PDF.

Site Health reports come in two layouts, chosen under **Layout** when you create or edit the report:

- **Detailed site health report**: the sections below, chosen one by one.
- **Monthly service report**: an executive summary and a page for each site that needs attention, over the last 30 days. See [Monthly Service Report](#monthly-service-report).

This page explains what each part of the report contains and how to interpret the data. Every figure follows the rules in the [Metrics Reference](./metrics-reference.md), including [coverage](./metrics-reference.md#coverage): below 95% coverage a site's figures read **Insufficient data**.

---

## Executive Summary

The first page of the report presents a high-level overview of infrastructure health across all included sites.

### Global Metrics

| Metric | Definition |
|--------|-----------|
| **Health Score** | The average percentage of non-maintenance nodes in a healthy state across the reporting period, calculated from hourly snapshots |
| **Uptime** | The percentage of the monitored time each site was up (not offline), with its coverage |
| **Healthy Time** | The percentage of the monitored time **all** nodes at a site were in a healthy status simultaneously |
| **Incidents** | The total number of times a site went offline (with flap debounce applied), beside the number of monitoring gaps |

The global values are weighted by monitored time over the sites with sufficient coverage, and the summary says how many sites had gaps or insufficient data. Per-site breakdowns appear in later sections.

:::info
**Uptime** and **Healthy Time** measure different things. A site can have 99.9% uptime (it was almost never fully offline) but only 85% healthy time (individual nodes had issues, though the site as a whole stayed up). Both metrics are important — uptime tracks availability, healthy time tracks full operational health.
:::

![Site Health Report — executive summary page with health score, uptime, healthy time, incidents, and a per-site overview table](/img/monitoring/reports/report-executive-summary.png)

---

## Health Heatmap

The heatmap provides a visual timeline of site status over the reporting period. Each row represents a site, and each column represents a time interval.

### Color Coding

| Color | Status |
|-------|--------|
| **Green** | Healthy — all nodes operational |
| **Yellow** | Degraded — one or more nodes have warning-level alerts |
| **Orange** | Critical — one or more nodes have critical alerts |
| **Red** | Offline — every node not in maintenance was offline |
| **Purple** | Maintenance — site is in a maintenance window |
| **Light gray, hatched** | No monitoring data — Stratora could not tell the site's state |
| **Gray** | No nodes — the site had no monitored nodes during this interval |

When an interval had more than one state, the cell shows the worst, so an hour that was both critical and offline shows offline. The legend has a separate key for No monitoring data and No nodes.

The heatmap makes it easy to spot patterns — recurring degradation at specific times, prolonged outages, or the impact of maintenance windows.

![Site Health Report — heatmap grid showing per-site health across the report time range](/img/monitoring/reports/report-executive-summary.png)

---

## Uptime & Healthy Time

This section provides a per-site breakdown of availability metrics in a tabular format.

For each site, the report shows:

| Column | Description |
|--------|-------------|
| **Site** | Site name |
| **Uptime %** | Percentage of the monitored time the site was not offline, with its coverage |
| **Healthy Time %** | Percentage of the monitored time all nodes were healthy |
| **Downtime** | Total duration the site was fully offline |
| **Degraded Time** | Total duration one or more nodes were in a non-healthy state |

Sites are sorted by uptime percentage (lowest first) so problem areas are immediately visible.

---

## Incident Analysis

The incident analysis section summarizes offline events across the reporting period.

For each site:

| Column | Description |
|--------|-------------|
| **Site** | Site name |
| **Incidents** | Number of times the site went offline (after flap debounce) |
| **Total Downtime** | Cumulative offline duration |
| **MTTR** | Mean time to recover — average duration from incident start to resolution |
| **Longest Incident** | Duration of the single longest offline event |

:::tip
A high incident count with low MTTR may indicate brief, recurring issues (e.g., flaky connectivity). A low incident count with high MTTR points to fewer but more serious outages. Both patterns warrant different investigation approaches.
:::

### Flap Debounce

To avoid inflating incident counts, recovery needs **two up samples in a row**. A single up hour between offline hours is counted as part of the same incident rather than as separate events.

Outages that include time with no monitoring data say so. An outage whose end or start Stratora could not see is marked **not observed**, and it is not used for MTTR or the longest outage.

---

## Node Breakdown

The node breakdown section dives into per-node detail within each site. This is the most granular section of the report.

For each node:

| Column | Description |
|--------|-------------|
| **Node** | Node name |
| **Health Score** | Time-averaged health percentage for the node |
| **Uptime %** | Percentage of time the node was reachable |
| **Incidents** | Offline transitions for this specific node |
| **Status Distribution** | Percentage of time spent in each status (healthy, warning, critical, offline, maintenance) |

This section is especially useful for identifying specific devices that are dragging down a site's overall health score.

---

## Trend Analysis

The trend analysis section plots health scores over time, showing whether sites are improving, stable, or declining.

Each site's health score is charted across the reporting period in weekly intervals (or daily intervals for 7-day reports). The report highlights:

- **Improving sites** — health score trending upward
- **Declining sites** — health score trending downward
- **Stable sites** — health score consistent throughout the period

This section helps you answer the question: "Are things getting better or worse?"

![Site Health Report — per-site detail page with health trend and per-node status table](/img/monitoring/reports/report-trend-analysis.png)

---

## Cross-Site Comparison

This section ranks all included sites by reliability, giving you a quick view of your best and worst-performing locations.

| Column | Description |
|--------|-------------|
| **Rank** | Position based on composite reliability score |
| **Site** | Site name |
| **Health Score** | Average health percentage |
| **Uptime** | Uptime percentage |
| **Incidents** | Total offline incidents |
| **MTTR** | Mean time to recover |

:::tip
Use the cross-site comparison in client-facing reports to highlight strong-performing sites while identifying locations that need attention. The ranked format makes it easy for non-technical stakeholders to understand relative performance.
:::

![Site Health Report — cross-site comparison table ranking sites by uptime, healthy time, and incidents](/img/monitoring/reports/report-cross-site-comparison.png)

---

## Monthly Service Report

The **Monthly service report** layout covers the last 30 days. It is written for readers outside IT, such as a customer or management.

### Page 1: executive summary

- Site reachability, with its coverage, in plain language.
- The outages and the average outage length (from the first offline sample to recovery).
- Certificates expiring within 30 days.
- Daily site reachability and the time each site was unreachable.
- A **What needs attention** list.
- The monitoring coverage.

A comparison with the previous 30 days is printed only when that period was measured with the same rules and has at least 95% coverage.

### Site appendix

Each site with outages, monitoring gaps or devices needing a look gets its own page, with its outage log, the alerts raised during its outages and its devices' status now.

### Branding

The report prints the customer name ("Prepared for …") and logo set under [Settings > Report Branding](../../administration/settings.md#report-branding) on its first page and in the footer of every page. With none set, it prints no "Prepared for" line and no logo space.

See also [Executive Reports](./executive-reports.md) for the executive summary pages of the other report types.

---
title: Diagnostics
sidebar_label: Diagnostics
sidebar_position: 6
---

# Diagnostics

![Diagnostics — Server / Database / VictoriaMetrics / Collectors / Agents / Alerts / License status cards](/img/administration/diagnostics.png)

The Diagnostics page provides a real-time summary of your Stratora server's health and configuration, and lets you download a support bundle to share with Stratora support when troubleshooting.

## Accessing Diagnostics

Navigate to **Administration > Diagnostics** in the sidebar. This page is visible to admin users only.

## Summary Cards

| Section | Details |
|---|---|
| **Server** | Version, build time, hostname, uptime, Go runtime info |
| **Database** | Connectivity status, latency, connection pool stats, full applied migration history |
| **VictoriaMetrics** | Connectivity status, latency, base URL |
| **Collectors** | Total, online, not checking in, and offline counts. A non-zero **Not checking in** count is highlighted in yellow and says what it counts. |
| **Agents** | Total count and stale count. A non-zero stale count is highlighted in yellow and says what it counts. |
| **Alerts** | Total active alerts and breakdown by state |
| **License** | Edition, active node count vs. limit with usage progress bar (green < 80%, yellow 80–94%, red ≥ 95%), trial status, expiry. |

Collector and agent states come from the same server rule as the **Collectors** and **Registered Components** pages, so all three pages give the same answer for the same collector. A collector waiting for approval, or rejected, counts as offline.

## Downloading a Support Bundle

Click **Download Support Bundle** to generate and download a ZIP file containing a `diagnostic.json` snapshot of all the above data at the time of download.

The filename includes your hostname and timestamp:

```
stratora-diagnostic-<hostname>-<YYYYMMDD-HHMMSS>.zip
```

### What's included

- Server version, Go runtime, uptime
- Database host, name, connectivity, pool stats, full applied migration list
- VictoriaMetrics connectivity and base URL
- All collector statuses and assigned node counts
- All agent statuses and last check-in times
- Alert state summary
- License state
- Configuration posture: which notification channels are enabled (SMTP, Twilio, Slack, Teams)

### What's excluded

No credentials, passwords, API keys, tokens, or secrets of any kind are included in the bundle.

## Providing the Bundle to Support

When opening a support request, attach the `diagnostic.json` file or the full ZIP. This gives the support team an accurate snapshot of your environment without requiring manual information gathering or follow-up questions.

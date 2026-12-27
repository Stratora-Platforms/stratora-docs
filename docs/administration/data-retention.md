---
sidebar_label: Data Retention
title: Data Retention
---

# Data Retention

![Data Retention settings — metric retention period, query inaccessibility, and forced-compaction controls](/img/administration/data-retention.png)

Stratora stores time-series metric data in [VictoriaMetrics](https://victoriametrics.com/). The **data retention** settings control how long this data is kept — balancing storage costs, query performance, and compliance requirements.

The same retention period also applies to other history Stratora keeps. Entries older than it are deleted, within a day, from:

- the [audit log](./audit-logs.md);
- alert event history (the record of each alert firing, being acknowledged, muted and resolving);
- health snapshot history (the recorded node and overall health history, for example the history on Home).

Shortening the retention period removes older entries from all of these, as well as older metrics.

Site availability history, the source of uptime figures in [reports](../monitoring/reports/metrics-reference.md), is not governed by this value. It is kept for **365 days** whatever the retention period, so a longer preset does not keep a longer uptime history.

---

## How Retention Works

Data retention operates at the VictoriaMetrics storage layer using its native `-retentionPeriod` parameter. When you change the retention period:

1. **Immediate query inaccessibility** — data older than the new retention period becomes non-queryable as soon as the change takes effect, that is, once VictoriaMetrics has started with the new retention (see [Changing the Retention Period](#changing-the-retention-period)). Dashboards, reports, and API queries will no longer return data outside the retention window.
2. **Async disk cleanup** — physical deletion from disk happens during VictoriaMetrics' background compaction cycles. This is eventual, not instantaneous.
3. **Optional forced compaction** — you can trigger an immediate compaction to accelerate disk reclamation.

:::info
The query inaccessibility is deterministic and provable — once the new retention period is active, no query can access data outside it. This is important for compliance scenarios where you need to demonstrate that data is no longer accessible after a defined period.
:::

---

## Configuring Retention

Navigate to **Administration → Data Retention** to view and change the retention policy.

### Compliance Presets

Select a preset that matches your regulatory requirements, or choose **Custom** to set a specific number of days.

| Preset | Retention Period | Typical Use Case |
|--------|:----------------:|-----------------|
| **HIPAA** | 6 years (2,190 days) | Healthcare environments subject to HIPAA |
| **SOX** | 7 years (2,555 days) | Financial/public companies subject to Sarbanes-Oxley |
| **NIST / CMMC** | 3 years (1,095 days) | Government contractors, defense supply chain |
| **GDPR** | 2 years (730 days) | EU data protection compliance |
| **PCI DSS** | 1 year (365 days) | Payment card processing environments |
| **Custom** | 30–3,650 days | Any custom period |

The minimum retention period is **30 days**. The maximum is **3,650 days** (10 years).

### Changing the Retention Period

1. Select a compliance preset or enter a custom number of days
2. Click **Save**
3. Stratora saves the policy and writes the new retention into the VictoriaMetrics (metric store) service configuration

VictoriaMetrics applies the new metric retention when it starts. On a standard Stratora server, other Stratora services (the backend and the web server) depend on the StratoraVictoriaMetrics service, so the page does not restart it: restarting it would stop the backend that runs the save. The page then says **Saved — takes effect the next time VictoriaMetrics starts.** The new retention takes effect the next time the metric store starts, for example after a server restart.

To apply it now, the page shows the PowerShell commands to run, with a **Copy** button. Run them in PowerShell opened with **Run as administrator** on the Stratora server. They restart StratoraVictoriaMetrics and the services that depend on it, so metric collection and the web interface pause briefly.

Where no running Stratora service depends on VictoriaMetrics, the page restarts it right away and the new retention takes effect within seconds.

**Current Status** shows the retention VictoriaMetrics is configured with when it differs from the saved policy, for example on a server upgraded from an earlier version whose page was never saved.

### Other history follows this value

The value on this page also sets how long the [audit log](./audit-logs.md#retention), alert event history and health snapshot history are kept. Entries older than it are deleted within a day: the audit log and alert event history at the next daily cleanup, health snapshot history sooner (overall health snapshots hourly, node health snapshots every 5 minutes). Site availability history is kept for 365 days, whatever the value.

- If a save would delete audit entries that the audit log keeps today (because the new value is shorter), the page warns which entries go before you save.
- On a server upgraded to 2.5.3 from an earlier version, the audit log keeps at least 90 days until you next save this page, and the page says so. Earlier versions always kept 90 days of audit log.

---

## Force Compaction

When you **reduce** the retention period, you can optionally trigger an immediate compaction to reclaim disk space faster.

Without forced compaction, VictoriaMetrics will eventually clean up old data during its normal background compaction cycles. Forced compaction accelerates this process by requesting an immediate merge operation.

### How It Works

1. When saving a shorter retention period, check the **Purge immediately** option
2. Stratora waits for VictoriaMetrics to become healthy after its restart
3. A force-merge request is sent to VictoriaMetrics
4. The compaction runs in the background — this may take some time depending on data volume

The forced compaction runs only when the page restarted VictoriaMetrics. When the save only takes effect at the next start (the usual case on a standard server), no compaction is triggered: the page says so, and data outside the new retention window stops being queryable once VictoriaMetrics starts and is removed during its background compaction.

The compaction status is shown on the data retention page:

| Status | Meaning |
|--------|---------|
| **Idle** | No compaction in progress |
| **Running** | Compaction is actively processing |
| **Completed** | Last compaction finished successfully |
| **Failed** | Last compaction encountered an error |

:::warning
Only one compaction can run at a time. If a compaction is already in progress, you'll need to wait for it to complete before triggering another.
:::

---

## Audit Trail

Every retention policy change is recorded in the [audit log](./audit-logs.md):

- **Who** changed the policy
- **Previous** retention period (days)
- **New** retention period (days)
- **Compliance preset** selected
- **Whether VictoriaMetrics was restarted**

If a forced compaction is triggered, a separate audit entry is created for the purge request.

---

## Default Configuration

A fresh Stratora installation defaults to:

- **Preset**: Custom
- **Retention period**: 365 days (1 year)

These defaults apply until an administrator explicitly changes them.

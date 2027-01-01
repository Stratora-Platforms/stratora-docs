---
sidebar_label: Data Retention
title: Data Retention
---

# Data Retention

![Data Retention settings — metric retention period, query inaccessibility, and forced-compaction controls](/img/administration/data-retention.png)

One retention value, set on this page, decides how long Stratora keeps its history: the metrics in [VictoriaMetrics](https://victoriametrics.com/) and every other kind of history listed below. Entries older than it are deleted automatically.

---

## What the Retention Value Removes

Entries older than the retention period are deleted from:

| History | What it is | When it counts from |
|---------|------------|---------------------|
| **Metrics** | Time-series data behind dashboards, the node Performance view, charts and reports | When the value was collected |
| **Audit log** | The [audit log](./audit-logs.md) | When the action happened |
| **Alert events** | Each alert firing, being acknowledged, muted, reset and resolving (shown in the Incident Timeline and alert details) | When the event happened |
| **Closed alerts** | Alerts that are no longer open, with their notification history | When the alert closed |
| **Notification history** | Every email, SMS, webhook and other notification sent | When it was sent (for a notification of a closed alert, when that alert closed) |
| **Maintenance history** | Finished maintenance windows | When the window ended |
| **Maintenance occurrences** | The record of each run of a recurring maintenance window | When the occurrence ended |
| **Home health trends** | The overall health history on Home | When it was recorded |
| **Site availability history** | The site health history behind site availability and report uptime figures | When it was recorded |
| **Node availability history** | Each node's recorded health history | When it was recorded |
| **Generated reports** | Report runs and their PDFs | When the report was generated |
| **Proxmox task history** | Tasks read from Proxmox VE hosts | When Proxmox last listed it |
| **Collector task history** | Finished collector tasks, such as discovery scans | When the task finished |
| **Service log files** | The Stratora server's own log files | When the file was last written |
| **Collector and agent logs** | Log files on collector and Windows agent hosts | When the file was last written |

Never deleted by retention:

- open alerts and their notification history;
- maintenance windows that are still in progress;
- the latest run of each scheduled report (it records that this period's report was sent);
- a log file that a service still has open.

The Linux agent writes its log to the system journal and the Windows agent's Telegraf writes to the Windows Event Log. The operating system keeps those by its own settings.

Shortening the retention period removes older entries from all of these.

---

## How Retention Works

Metrics and the other history are removed in different ways.

**Metrics.** VictoriaMetrics enforces the retention itself:

1. **Query inaccessibility.** Data older than the retention period stops being queryable as soon as VictoriaMetrics runs with the new retention. Dashboards, reports and API queries no longer return it.
2. **Disk cleanup.** Physical deletion from disk happens during VictoriaMetrics' background compaction. This is eventual, not instantaneous.
3. **Optional forced compaction.** You can start a compaction to reclaim disk space sooner (see [Force Compaction](#force-compaction)).

**Everything else.** One daily purge on the Stratora server deletes old entries from every other kind of history. It runs when the server starts and then once a day, using the database's clock. A large purge is done in batches and continues every hour until it is done. Generated reports are deleted a limited number each day, so a long report history is removed over a few days.

**Collector and agent logs.** The server sends the retention value to each collector and agent. Once a day each one deletes its own log files that are older than that. Size-based log rolling still applies as a ceiling.

:::info
The purge never deletes anything while the server's clock check says the time is implausible, or before that check has run after a start (a few minutes). While it holds, the server also sends no retention value to collectors and agents, so they delete nothing either.
:::

---

## What It Applies To

The **What It Applies To** list on the Data Retention page shows each kind of history from the table above with:

- how long it is kept and which setting decides it;
- whether that is in effect;
- the oldest entry kept;
- the last purge.

| State | Meaning |
|-------|---------|
| **In effect** | The saved value is applied: nothing older than it is kept. |
| **Pending** | The value is saved but not applied yet, for example "The next daily purge applies the saved value", or the purge is waiting for the server clock check after a start. |
| **Not in effect** | Entries older than the value are still kept, or no purge has run in the last day. |
| **Purge failed** | The last purge failed. |
| **Not confirmed** | Stratora could not confirm the state, for example because the purge was skipped while the server clock is in doubt, or the record could not be read. |

A line under a row says why it is not simply in effect, for example "Purge skipped: the server clock is in doubt." or "Large purge in progress: … removed so far; it goes on every hour until done."

**Collector and agent hosts** opens a list of each collector and agent host with its own report: **Applied**, **Pending**, **Failed**, **Not reported**, **Older version** (a collector or agent from before 2.6.0, which keeps its log files until it is upgraded) or **System journal (kept by the OS)**.

The **Metrics** row also shows whether the running metrics database uses the saved retention:

| Metrics database state | Meaning |
|------------------------|---------|
| **In effect** | VictoriaMetrics runs with the saved retention. |
| **Waiting for a restart** | The restart that applies it is on its way. |
| **Not in effect** | The restart did not happen, with the reason. |
| **Not confirmed** | The running retention could not be read. |
| **Not applied** | The policy was never saved on this server; VictoriaMetrics keeps the retention the installer set. |

The page reads the retention the running VictoriaMetrics actually uses. It never shows a retention as in effect from the configuration alone.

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

1. Select a compliance preset or enter a custom number of days.
2. Click **Save Changes**.

If the new value is shorter, the page first says which history a save deletes ("Saving deletes … older than N days").

Saving restarts the metrics database (VictoriaMetrics) together with the Stratora services that depend on it, so the new retention takes effect. The web interface is unavailable for about a minute while it restarts. The page then shows whether the new retention is in effect, still waiting for the restart, or not in effect. The restart writes its own log, `logs\vm-restart-task.log` in the install folder.

- A restart never starts while an install or upgrade is running. It waits for it to finish; if it is still running after an hour, nothing is restarted and the page says so.
- A second save while a restart is on its way joins that restart, which applies the newest value.
- When the server starts and VictoriaMetrics does not have the saved retention (for example after a reinstall over kept data), Stratora applies it with a restart, up to three times for each saved value. The page says when no more attempts are made.

The other history follows the new value at the next daily purge.

- On a server upgraded to 2.5.3 or later from an earlier version, the audit log keeps at least 90 days until you next save this page, and the page says so. Earlier versions always kept 90 days of audit log.

---

## Force Compaction

When you **reduce** the retention period, you can optionally trigger an immediate compaction to reclaim disk space faster.

Without forced compaction, VictoriaMetrics will eventually clean up old data during its normal background compaction cycles. Forced compaction accelerates this process by requesting an immediate merge operation.

### How It Works

1. When saving a shorter retention period, check **Purge historical data immediately**.
2. Stratora waits until VictoriaMetrics runs with the new retention.
3. A force-merge request is sent to VictoriaMetrics.
4. The compaction runs in the background. It may take several minutes, depending on data volume.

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

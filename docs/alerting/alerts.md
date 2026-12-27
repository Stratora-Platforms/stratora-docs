---
sidebar_label: Alerts
title: Alerts
---

# Alerts

![Alerts list — active alerts with severity, escalation team, node, condition, age, and acknowledge/escalate actions](/img/alerting/alerts-active-list.png)

An **alert** is a notification that something needs attention — a threshold has been crossed, a service has stopped, or a node has gone offline. Alerts are created automatically by the [alert evaluator](./alert-configurations.md) and flow through the escalation system to notify the right people.

---

## Alert Lifecycle

Every alert is either open (active) or closed:

```mermaid
stateDiagram-v2
    [*] --> Active: Condition detected
    Active --> Active: Severity changes (warning ↔ critical)
    Active --> Resolved: Condition clears for 20s
    Active --> Reset: Reset by a person
    Active --> Closed: Closed for another reason
    Active --> Active: Acknowledged (stays active)
    Active --> Active: Muted (stays active)
```

| State | Meaning |
|-------|---------|
| **Active** | The condition is currently occurring — the alert is visible and may be generating notifications |
| **Resolved** | Stratora saw the condition clear, and closed the alert |
| **Reset** | A person closed the alert with [Reset](#reset) and Stratora checked it again |
| **Closed** | The alert closed without its condition being seen to clear, for example because its definition was disabled or its node is no longer monitored. The alert says why |

"Acknowledged" and "muted" are **flags** on an active alert, not separate states. An alert can be active, acknowledged and muted at the same time.

### Close notices

A **RESOLVED** notification means Stratora saw the condition clear. Any other close sends a **CLOSED** notice on every channel that was paged, saying why, for example:

- "Reset by *user*; re-checking"
- "Closed: definition '*name*' disabled by *user*" (or deleted)
- "Maintenance ended; alert re-opened"
- "Closed: *node* is no longer monitored (*why*)"
- "Closed: no longer applies (*why*)"

Email uses its own `alert_closed` [template](../integrations/email-templates.md) for these (subject `[CLOSED] …`), so a customized `alert_resolved` template is kept for real resolutions. Webhook payloads keep the `alert_resolved` type and add `close_reason`, `close_provenance` and `close_message`. Report figures for time to resolve count only real resolutions.

![Alert detail modal — full dispatch history with email, SMS, voice, and webhook channels alongside the lifecycle and related alerts](/img/alerting/alert-detail-modal.png)

The Alerts page lists the newest activity first. Open alerts come first; inside the open and resolved groups, alerts are ordered by their latest event (when they fired, or when they resolved), so an alert that resolved a moment ago is near the top even if it fired long ago.

The cards at the top of the page filter the list: **Active**, **Acknowledged**, **Muted**, **Nobody notified** and **Closed**. Closed lists every closed alert, with a badge that says Resolved, Reset or Closed. The Muted card also counts alerts held by a team's active hours or by a [site outage](./site-unreachable.md). From a node's **View All Alerts**, the list and the card counts cover only that node.

![Alerts list filtered to Resolved — historical alerts with severity, node, condition, age, and resolution timestamp](/img/alerting/alerts-list-resolved.png)

An alert whose recorded trigger time is impossible (later than the server's current time, or before 2000, which can happen when the server clock was wrong) shows a marker on its Triggered time, and its duration shows "—" with the reason.

### Who is notified

The **Status** column shows whether anyone is or will be notified about each alert:

- A badge where nobody is notified or a hold applies, for example **Not routed**, **Muted**, **Held until 6:00 PM** or **Nothing sent**.
- Quiet text while an escalation is under way, for example "Step 2 due 2:17 PM".

The tooltip says when the alert will notify, or that it won't. The **Nobody notified** card lists active alerts that have no escalation team, whose escalation ended with nothing sent, or that are held with no end. Alerts in maintenance, under a site outage or muted by a mute schedule are left out, because they are quiet on purpose.

### Alert details

Click an alert to open its details:

- **Notifications**: a one-line summary of who is or will be notified, with each notification below it. Each email, Slack, Teams and webhook row says whether it is queued, retrying (with the next attempt time), delivered or given up (with the reason). Attempts and the last error are behind an expander.
- **Linked alerts**: alerts for the same condition on the node, and alerts in the same site outage, each with the reason it is linked. The first 10 show; more load on request.
- **Lifecycle**: when the alert fired, changed, was suppressed or released, and closed.
- **Incident Timeline**: a small timeline of the alert's node around the time it fired, with the alert in focus. **Open in Incident Timeline** opens the full [Incident Timeline](./incident-timeline.md) on the same time.

### Test alerts

Test alerts appear in the alerts list with a **TEST** badge. They auto-resolve five minutes after firing and are excluded from device counts, health summaries, and licensing. A test alert is sent even when its node is in a maintenance window: maintenance and mutes do not hold it, so you can test routing at any time. To send a test alert, see [Sending a test alert](./alert-configurations.md#sending-a-test-alert) in the **Alert configurations** topic.

---

## Reset

**Reset** closes an open alert by hand and has Stratora check its condition again. Use it when you have fixed something and want the alert cleared now, or when you want to know whether a problem is still there.

- Reset one alert from its details, or click **Reset N open** on the Alerts page to reset the open alerts shown (after filters and search). You can add a comment.
- The alert closes as **Reset by** *you*, never as Resolved. Its escalation stops.
- On the next evaluation cycle, Stratora checks the condition again. If the problem is still there, a new alert fires and notifies as usual, marked as fired again after the reset. If it has cleared, nothing more happens.
- Maintenance windows and node, group and site mutes still apply to the new alert. A mute set on the old alert itself ends with that alert.
- If the alert paged anyone, they get a "Reset by *user*; re-checking" close notice on every channel that was paged.
- A reset is not counted as a resolve in report response times.

Reset needs the Operator or Admin role. It is refused, with the reason, while the alert engine cannot evaluate (for example while it cannot read metrics), and each alert can be reset at most once a minute. Every reset is in the audit log, on the Incident Timeline, and forwarded to syslog destinations as `alert.reset`. The API is `POST /api/v1/alerts/{id}/reset` and `POST /api/v1/alerts/bulk/reset`.

---

## Alert Types

| Type | Trigger |
|------|---------|
| **Threshold Exceeded** | A metric crosses a warning or critical threshold defined in an [alert configuration](./alert-configurations.md) |
| **Service Stopped** | A monitored Windows or Linux service has stopped running |
| **Node Unreachable** | Ping fails (100% packet loss) and no other data arrives from the node. See [below](#node-unreachable--detection) |
| **Agent Heartbeat** | An agent has not checked in within 30 seconds (3 missed heartbeats) |
| **Interface Alert** | Interface errors or discards on a network interface are above threshold. The **Interface Down** (link state) alert is not available in this release |
| **Site Unreachable** | Every monitored device at a site, or every root device, is down. See [Site Unreachable](./site-unreachable.md) |

---

## Severity

| Severity | Meaning |
|----------|---------|
| **Warning** | A metric has crossed the warning threshold — investigate soon |
| **Critical** | A metric has crossed the critical threshold — immediate attention needed |

Production alerts use Warning or Critical. An "Info" severity exists internally (for example, in voice test announcements) but is not produced by any production alert configuration today.

Severity can **change** during an alert's lifetime. If a metric crosses the warning threshold and then continues rising past the critical threshold, the existing alert's severity is upgraded from warning to critical without creating a duplicate. If the metric later retreats below the critical threshold while still above warning, the same alert is de-escalated back to warning. Severity changes update the active alert in place — they never create a duplicate.

---

## Evaluation Cycle

The alert evaluator runs every **10 seconds**. Each cycle:

1. Checks all enabled [alert configurations](./alert-configurations.md) against current metric data
2. **New condition detected** — creates an alert with the appropriate severity
3. **Existing alert, condition persists** — no action (alert stays active)
4. **Existing alert, severity changed** — updates the alert's severity
5. **Existing alert, condition cleared** — waits for the 20-second grace period, then resolves
6. **Node health updated** — recalculates and updates the health status on any node whose alerts changed

:::info Alerts are preserved during a metrics-source outage
Resolution requires **confirmed** normal data — never just missing data. If the metrics source itself becomes unreachable (a collector or VictoriaMetrics outage), an empty query result means "no data," not "condition cleared," so Stratora **does not resolve** existing alerts for that cycle — it preserves them until real data confirms the condition has actually cleared. You won't lose sight of a filling datastore or a degraded array because a collector briefly blinked. New conditions and severity changes still evaluate normally; only resolution is held.
:::

### Deduplication

Each alert has a unique **alert key** that prevents duplicates. Only one active alert can exist per node for a given alert key. If the evaluator detects the same condition that already has an active alert, it skips creation.

Alert key examples:
- `service:DHCPServer` — the DHCP service on a specific node
- `cpu_usage_percent` — CPU threshold on a specific node
- `disk_usage_percent:C:` — disk space on a specific volume

---

## Alert Lifecycle Timing

This section documents the expected detection and recovery latencies for Stratora alerts.

### Timing Summary

| Alert Type | Detection | Recovery (Stratora) | Recovery (Total) |
|------------|-----------|---------------------|------------------|
| Node Unreachable | 20–30s | ~40s after node is reachable | 45–100s depending on boot speed |
| High Packet Loss | ~60s of sustained loss | ~80s after loss returns to 0% | ~80–110s |
| Agent Heartbeat | 30s (3 missed heartbeats) | Immediate on next heartbeat | ~10s |
| Service Stopped | 10–20s | 10–20s after service restarts | 10–20s |

### Node Unreachable — Detection

Typical detection latency is **20–30 seconds** from the moment a node becomes unreachable.

The ping fast-path evaluates every 10 seconds. Each sample sends 3 ICMP packets to the target node. A single evaluation cycle showing 100% packet loss triggers detection immediately — no streak or consecutive-failure requirement. A ping the collector cannot send at all (no route to the node's address, or its name does not resolve) counts as unanswered.

Node Unreachable fires only when ping fails **and** no data arrives from the node. A device that blocks ping but still delivers SNMP, agent or API data, or passes its HTTP check, does not raise Node Unreachable; its packet loss is reported by the ping alerts (High Packet Loss, latency) instead. On the poll where ping first fails, before new data has landed, Node Unreachable can still open; it then resolves when the device's next data arrives. If ping was already blocked when a device stops, Node Unreachable fires once its data is overdue.

The 20–30s range comes from timing alignment: the worst case is a node going down immediately after an evaluation cycle completes, requiring a full 10s wait for the next cycle, plus up to 10s for Telegraf to collect and flush the ping data.

Graceful shutdowns (OS-initiated) may respond to some ICMP packets during the shutdown sequence, adding a few seconds compared to hard failures like power loss or NIC disconnection.

### Node Unreachable — Recovery

After a node becomes genuinely reachable again, Stratora's contribution to recovery latency is approximately **40 seconds**:

- **~30 seconds** — recovery streak: 3 consecutive ping evaluation cycles must show less than 100% packet loss. This prevents false resolutions from brief network blips or intermittent partial responses on a node that is still offline.
- **~10 seconds** — one additional evaluation cycle for hysteresis confirmation

Unlike other alert types, node reachability alerts do not use an additional grace period — the recovery streak itself provides the stability window. This keeps recovery as fast as possible while still preventing alert flapping.

If a node is intentionally offline (powered down, decommissioned, or under maintenance), you can [mute the node](./maintenance.md) to suppress ongoing alerts and notifications.

**Total recovery time** depends on the node's boot speed:

| Scenario | Typical Total Recovery |
|----------|----------------------|
| Physical server or fast-boot VM | 45–55s |
| Standard VM (full OS + network stack init) | 60–100s |
| Slow boot (disk checks, large service inventory) | 90–120s |

### High Packet Loss (Threshold Alert)

The "High Packet Loss" alert uses a **60-second rolling average** (`avg_over_time`) to evaluate packet loss against configured thresholds (default: 5% warning, 20% critical).

**Detection:** Fires after ~60 seconds of sustained packet loss above the threshold. The rolling average smooths out transient single-sample spikes.

**Recovery:** After packet loss returns to 0%, the 60-second window must decay (old high-loss samples age out), then the 20-second grace period must elapse. Expect **80–110 seconds** from loss recovery to alert resolution.

This alert is a secondary signal. The **Node Unreachable** alert (20–30s detection) is the primary fast-path indicator for complete connectivity loss. The packet loss alert covers partial degradation scenarios where the node is still partially reachable.

### Ping Sample Methodology

Stratora pings each monitored node with **3 ICMP packets every 10 seconds**. Packet loss per sample is reported as 0%, 33.3%, 66.7%, or 100%. A single dropped packet out of three registers as 33.3% loss, not a binary up/down determination. This design prevents false positives from transient single-packet drops that are common on congested networks, while still detecting genuine connectivity issues within a single evaluation cycle.

---

## Alert Grouping

Related alerts are grouped into **incidents** using a condition group. When multiple alert configurations fire for the same underlying condition on a node (e.g., both a built-in and a custom CPU threshold), they share the same group ID.

The grouped alerts view in **Alerting → Alerts** collapses these into a single incident row, showing:
- The condition type (e.g., "High CPU Usage")
- All associated alert configurations
- The highest severity in the group
- The linked escalation team

---

## Acknowledgment

Acknowledging an alert signals that someone is aware of the issue and working on it. Acknowledgment is a metadata flag — it does **not** resolve or silence the alert.

To acknowledge an alert:
1. Open **Alerting → Alerts**
2. Click on the alert or alert group
3. Click **Acknowledge** and optionally add a comment

You can also bulk-acknowledge all alerts in a condition group at once.

Acknowledged alerts:
- Remain **active** until the condition clears
- Still show in the alerts list (with an "acknowledged" badge)
- Continue to show on node health status
- Trigger acknowledgment notifications to the escalation team (if configured)
- **Stop escalating** — the engine excludes acknowledged alerts from further step advancement, repeats, and resolution-time channel fan-out until the alert resolves or is un-acknowledged

---

## Muting

Muting an alert suppresses its notifications without resolving it. This is useful when you're aware of an issue but don't want repeated notifications while you work on it.

Mute an individual alert with a duration:
- **30 minutes**, **1 hour**, **6 hours**, **24 hours**, or **Until resolved**

Muted alerts:
- Remain **active** and visible in the UI
- Are skipped by the [escalation engine](./escalation-teams.md) — no notifications sent
- Automatically unmute when the duration expires (or when the alert resolves)

:::tip
For broader suppression — silencing all alerts on a node, site, or group during planned work — use [maintenance windows](./maintenance.md) instead of per-alert muting.
:::

### How Stratora Suppresses Notifications

Stratora has several ways of holding back notifications. They behave differently — knowing which one is silencing a given alert helps explain "why didn't this fire?" The alert's **Status** badge and its **Notifications** summary name the one that applies.

| Mechanism | Scope | What it suppresses | Where it's configured |
|-----------|-------|--------------------|-----------------------|
| **Mute** | Per-alert (manual) or per node/group/site (manual mute or scheduled maintenance window) | Notification dispatch — alert stays visible in the alerts list with a muted badge | This page (per-alert mute) and [Maintenance](./maintenance.md) (manual mute, scheduled window) |
| **Recurring schedule** | Per node/group/site/global | Both notification dispatch *and* alert creation — covered alerts are silently dropped during the window | [Maintenance — Recurring Schedules](./maintenance.md#recurring-schedules) |
| **Active hours** | Per escalation team | Notification dispatch — alerts assigned to a team outside its active hours are tracked but not paged; they page once the window opens | [Escalation Teams — Schedules](./escalation-teams.md#schedules) |
| **Site outage** | Per site | Notification dispatch for down devices at a site whose Site Unreachable alert is open, when both go to the same team — the alerts stay open, marked "Suppressed by site outage" | [Site Unreachable](./site-unreachable.md) |
| **Held behind Node Unreachable** | Per node | Agent Heartbeat Lost and packet loss alerts on a node whose Node Unreachable alert is open and can page someone — shown as "held, inhibited" | [Escalation Teams — Symptom Suppression](./escalation-teams.md#symptom-suppression-inhibition) |

---

## Node Health Status

The alert evaluator determines each node's health status based on its active alerts. The highest-severity condition wins:

| Active Alerts | Node Health Status |
|---------------|-------------------|
| Any reachability alert (unreachable or heartbeat) | **Offline** |
| Any critical alert (no reachability issue) | **Critical** |
| Any warning alert (no critical or reachability) | **Warning** |
| No active alerts, node is reachable | **Healthy** |

Reachability takes precedence because metrics can't be meaningfully evaluated on an unreachable node.

See [Nodes — Health Status](../infrastructure/nodes.md#health-status) for the full status list including Discovering and Maintenance.

---

## Alert Summary

The dashboard HUD displays a real-time summary of the alert landscape:

- **Critical alerts** — count of active critical-severity alerts
- **Warning alerts** — count of active warning-severity alerts
- **Offline nodes** — nodes with active reachability alerts
- **Maintenance nodes** — nodes currently in a maintenance window
- **Healthy nodes** — nodes with no active alerts

The alert count also breaks down into acknowledged and muted counts for quick triage.

---

## DNS Resolution Alerts

Stratora checks DNS resolution for all monitored nodes every 5 minutes. An alert fires when a node's hostname cannot be resolved via DNS, and clears automatically within 5 minutes of a valid DNS entry being created.

:::info
After adding a DNS A record or PTR record for a node, allow up to 5 minutes for the alert to clear. No manual action is required in Stratora.
:::

Nodes that genuinely have no DNS record will continue to show an active DNS resolution alert until a record is created. This is expected behavior for network devices (switches, APs, firewalls) that are not registered in DNS.

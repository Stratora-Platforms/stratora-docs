---
sidebar_label: Maintenance
title: Maintenance
---

# Maintenance

Stratora suppresses alert notifications during planned work — patching, reboots, migrations, and other activities that would otherwise trigger a flood of alerts. **Maintenance has two distinct mechanisms**, exposed in the UI as separate tabs:

| Mechanism | Tab | Use For |
|-----------|-----|---------|
| **Manual mutes and scheduled maintenance windows** | **Active** + **Scheduled** | One-time or short-lived suppression — patch nights, ad-hoc reboots, hardware swaps. Under a manual mute, alerts are created and shown with a muted badge; under a scheduled window, new alerts are not created. |
| **Recurring schedules** | **Recurring** | Automated, timezone-aware repeating suppression — nightly batch windows, weekly cleanup jobs. Alerts on covered nodes are silently dropped during the window, with no alert artifact left to review afterward. |

These mechanisms behave differently in important ways — most notably in whether alerts are created during the window and what happens to them after it. The sections below describe each path; the [comparison table](#mechanism-comparison) at the end summarizes the differences.

---

## Maintenance Tabs

The Maintenance page surfaces four tabs that map to the lifecycle stages of a maintenance window.

### Active

![Maintenance — Active tab with currently-in-progress windows](/img/alerting/maintenance-active.png)

### Scheduled

![Maintenance — Scheduled tab with future windows queued to start](/img/alerting/maintenance-scheduled.png)

### Recurring

![Maintenance — Recurring tab with repeating schedules (weekly / daily / cron pattern)](/img/alerting/maintenance-recurring.png)

### History

![Maintenance — History tab with past maintenance windows and start/end timestamps](/img/alerting/maintenance-history.png)

---

## Manual Mutes and Scheduled Maintenance Windows

Use these for one-shot suppression. A manual mute keeps every alert for review afterward; a scheduled window holds new alerts back entirely.

### Manual Mute

An immediate, ad-hoc mute for when you need to silence alerts right now. Navigate to a node, node group, or site and click **Mute**.

| Field | Required | Description |
|-------|----------|-------------|
| Duration | No | How long to mute (leave empty for indefinite — until manually ended) |
| Reason | No | Why the mute was applied |

Manual mutes start immediately and don't require a name or schedule.

### Scheduled Maintenance Window

A planned maintenance event with a defined start time. Navigate to **Alerting > Maintenance** and click **New Maintenance Window**.

| Field | Required | Description |
|-------|----------|-------------|
| Name | Yes | Display name (e.g., "February Patch Tuesday", "UPS battery replacement") |
| Scope | Yes | What to mute — a node, node group, or site |
| Start Time | Yes | When the window begins (can be in the future) |
| End Time | No | When the window ends (leave empty for indefinite) |
| Reason | No | Description of the maintenance activity |

![Scheduled maintenance window creation modal](/img/alerting/maintenance-scheduled-window.png)

:::tip
For automated, timezone-aware maintenance that repeats, use [Recurring Schedules](#recurring-schedules) instead.
:::

### Quick Mute

For fast, one-click muting, every node has a **Mute** action available from:
- The node detail view
- The node list (right-click or actions menu)
- The alerts view

Quick mute creates a manual mute with optional duration and reason. No name or schedule required.

You can also **bulk mute** multiple nodes at once by selecting them in the node list and choosing **Actions → Mute**.

### Repeating maintenance

A scheduled maintenance window does not repeat: it is active only between its start and end time. For maintenance that repeats (for example every Tuesday night, or the same day each month), use [Recurring Schedules](#recurring-schedules). They behave differently from scheduled windows, not just through a different UI.

### How Mutes and Windows Suppress Alerts

During a manual mute or a scheduled maintenance window, the alert evaluator still runs its normal 10-second cycle. The two differ in what they do with alerts:

**Manual mute.** When the evaluator detects a condition on a muted node:

1. The alert is **created** with its normal severity and details
2. The alert is **marked as muted** and linked to the mute
3. The [escalation engine](./escalation-teams.md) **skips the muted alert** — no notifications are sent

The alert stays in the alerts list with a muted badge, so you can see what happened while the node was muted.

**Scheduled maintenance window.** While the window is active:

- **New conditions do not create alerts.** The evaluator detects them and records them as suppressed on the window (they show on the Incident Timeline), but does not create an alert and sends nothing.
- **Alerts already open when the window starts are suppressed.** They stay open but send nothing, and their escalation stops.

:::tip
Nodes in maintenance display a **Maintenance** health status badge. This makes it clear in dashboards and node lists that alerts are being suppressed intentionally.
:::

### Ending Manual Mutes and Scheduled Windows

Manual mutes and scheduled maintenance windows end automatically when their end time is reached. The system checks for expired windows every **1 minute** and:

1. Closes the mute or maintenance window
2. Records the end time and reason ("auto-ended") in the maintenance history
3. Releases the alerts:
   - **Manual mute:** the muted alerts are unmuted. If the condition is still there, notifications start again from the current escalation step; if it cleared, the alert resolves as usual.
   - **Scheduled window:** each alert it suppressed is **closed** ("Maintenance ended"). On the next cycle Stratora checks again: if the problem is still there, a new alert opens and notifies through its own escalation team. Anyone paged about the old alert before the window gets a "Maintenance ended; alert re-opened" close notice, never a RESOLVED one.

A node covered by another active window or mute stays suppressed until the last one ends. If you also muted an alert yourself, your own mute is kept when a window or mute schedule ends; the alert stays muted until you unmute it or your mute runs out.

You can also end a window early by clicking **End Now** from its detail view. Moving a running window's start into the future ends it at once (its alerts are released); if the window notifies on exit, contacts get the "ended" notice at the move, with the time and duration up to it.

For indefinite mutes (no end time), you must end them manually.

---

## Recurring Schedules

Recurring schedules let you define time windows that repeat on a regular cadence — daily, weekly, monthly, or a custom pattern. They are managed from the **Recurring** tab on the Maintenance page.

### How Recurring Schedules Suppress Alerts

This mechanism is **not** a mute. It suppresses alerts the same way a scheduled maintenance window does:

- **New alerts are silently dropped.** During an active recurring window, the alert evaluator detects conditions on covered nodes but does not create an alert. There is no alert artifact to review afterward, no entry in the alerts list, and the suppressed alert count is not incremented (because no alert exists to count).
- **Alerts already firing when the window opens are suppressed and their escalations cancelled.** When a recurring window becomes active, any active alerts on covered nodes are suppressed, and any in-flight escalations are cancelled. They disappear from the default alerts dashboard.
- **No notifications dispatch on any channel.**

When the recurring window ends:

- Suppressed alerts are **closed** ("Maintenance ended") — they do not return to active. If the underlying condition is still firing, the next evaluator cycle creates a fresh alert from scratch and starts a new escalation.
- New alerts begin generating normally on the next evaluator cycle.

:::info How recurring schedules differ from manual mutes and scheduled maintenance windows
Recurring schedules suppress alerts the same way scheduled maintenance windows do: no new alerts during the window, and open alerts are suppressed and closed when it ends. The difference is that they repeat, on a timezone-aware schedule. Manual mutes are the only mechanism that creates alerts (marked muted) during the window, so use a manual mute when you want every alert kept for review afterward.
:::

![Recurring maintenance schedule wizard, step 3 (Schedule)](/img/alerting/maintenance-recurring-wizard.png)

### Creating a Recurring Schedule

Navigate to **Alerting > Maintenance > Recurring** tab and click **Add Recurring Schedule**. The wizard walks you through five steps:

#### Step 1 — Details

Give the schedule a name and optional description. Use the **Enabled** toggle to activate or pause the schedule without deleting it.

#### Step 2 — Scope

Choose which nodes this window applies to:

| Scope | Coverage |
|-------|----------|
| **Global** | All nodes in your environment |
| **Site** | All nodes assigned to a specific site |
| **Node Group** | All nodes in a specific group or tag |
| **Node** | One or more specific nodes |

For node scope, use the transfer list to move nodes from Available to Selected. You can search within either column and add or remove nodes at any time by editing the schedule.

#### Step 3 — Schedule

Configure when the window recurs:

**Recurrence presets**
- **Daily** — every day
- **Weekdays** — Monday through Friday
- **Weekends** — Saturday and Sunday
- **Weekly** — one or more specific days of the week
- **Monthly** — one specific day of the month (1-31)
- **Custom** — any combination of days

**Timing**
- Select your **timezone** — Stratora evaluates the window in the timezone you choose, so a 2:00 AM window always fires at 2:00 AM local time regardless of daylight saving changes.
- Set a **start time** and either an **end time** or a **duration**.
- Overnight windows are supported — a window starting at 11:00 PM and ending at 2:00 AM will correctly span midnight.

The preview at the bottom of the step shows a plain-English summary of your configuration as you build it.

#### Step 4 — Notifications

Stratora can notify your team when a maintenance window starts and ends, so on-call engineers know alert suppression is active.

- **Notify on start** — sends a notification when the window becomes active
- **Notify on end** — sends a notification when monitoring resumes
- Select which **channels** to use: Email, Slack, Teams, or Webhook

Only channels you have configured in [External Notifications](../integrations/external-notifications.md) appear.

#### Step 5 — Review

Confirm your settings and click **Save Schedule**. The schedule appears in the Recurring tab and takes effect immediately if the current time falls within an active window.

### Managing Recurring Schedules

From the Recurring tab you can:
- **Enable/disable** a schedule with the toggle in the Enabled column
- **Edit** any schedule to change scope, timing, or notifications
- **Delete** a schedule to remove it permanently

The **Active Now** badge in the table shows which schedules currently have an open window. The **Next Window** column shows when the next occurrence starts.

### Conflict Resolution

If a node matches more than one active schedule simultaneously, suppression wins — the node's alerts are suppressed as long as any matching schedule is active.

Recurring schedules and one-time maintenance windows work independently. A node is suppressed if it is covered by either a recurring schedule or a one-time window that is currently active.

### Timezone Guidance

Always set the timezone to match the location or team responsible for the maintenance window — not necessarily the server's timezone. Stratora stores all window times in the selected timezone and handles daylight saving transitions automatically.

If you manage sites across multiple regions, create separate schedules per timezone rather than trying to offset times manually.

---

## Common to Both Mechanisms

The following behaviors apply to manual mutes, scheduled maintenance windows, and recurring schedules alike.

### Scoping

Every maintenance window or manual mute targets a specific scope.

| Scope | Effect |
|-------|--------|
| **Node** | Suppresses alerts on a single node |
| **Node Group** | Suppresses alerts on all nodes in the [group](../infrastructure/node-groups.md) |
| **Site** | Suppresses alerts on all nodes in the [site](../infrastructure/sites.md) |

Recurring schedules add a fourth option:

| Scope | Effect |
|-------|--------|
| **Global** | Suppresses alerts on every node in the environment |

#### Scope Inheritance

Mutes cascade down through the hierarchy. When a site is muted, every node in that site is effectively muted — even if the node doesn't have its own direct mute.

The system checks for muting in this order:
1. **Direct node mute** — is the specific node muted?
2. **Node group mute** — is the node a member of a muted group?
3. **Site mute** — does the node belong to a muted site?

If any level matches, the node's alerts are suppressed. The mute source (direct, node group, or site) is displayed in the UI so you can see why a node is muted.

### Maintenance History

Every maintenance event is recorded in the **maintenance history** for auditing and review.

Each history entry includes:

| Field | Description |
|-------|-------------|
| Scope | What was muted (node, group, or site name) |
| Type | Manual mute or scheduled maintenance |
| Reason | The stated reason for maintenance |
| Started At | When the window became active |
| Ended At | When the window closed |
| Ended By | Who ended it (or "auto-ended" if it expired) |
| Alerts Suppressed | Count of alerts that were silenced during the window |

View maintenance history from **Alerting → Maintenance → History**.

### Maintenance in Node Views

When a node is in maintenance (directly or via group/site inheritance), the node detail view shows:

- **Maintenance badge** on the health status
- **Mute source** — whether the mute is direct, from a node group, or from a site
- **Mute source name** — the group or site name if inherited
- **Mute type** — manual or scheduled maintenance
- **Ends at** — when the mute expires (or "indefinite")

---

## Mechanism Comparison

| Behavior | Manual Mute | Scheduled Maintenance Window | Recurring Schedule |
|----------|-------------|------------------------------|--------------------|
| New alert during the window | Created, marked muted | Not created; recorded as suppressed | Not created |
| Visible in alerts list during window | Yes (with muted badge) | No (only alerts already open, as suppressed) | No (only alerts already open, as suppressed) |
| Alerts already firing at window open | Stay active, marked muted | Suppressed; escalations stopped | Suppressed; escalations stopped |
| Notifications during window | Suppressed | Suppressed | Suppressed |
| At window close — alerts | Unmuted; resume escalation from current step | Closed ("Maintenance ended"); a new alert opens on the next cycle if the problem continues | Closed ("Maintenance ended"); a new alert opens on the next cycle if the problem continues |
| Repeats | No | No | Yes |
| Best for | Quick silencing where you want every alert kept for review | One-time planned work | Repeating administrative windows |

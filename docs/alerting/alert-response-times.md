---
title: Alert Response Times
sidebar_label: Response Times
---

# Alert Response Times

Stratora's alerting pipeline has well-defined latency characteristics at each stage. This page documents expected detection, notification delivery, and action-response times so operators can set accurate expectations for their environment.

## Node Unreachable (Fast-Path)

The Node Unreachable alert detects total connectivity loss as quickly as one evaluation cycle — a single 100% packet-loss sample fires the alert.

| Event | Expected Time |
|-------|--------------|
| Detection | 20–30 seconds |
| Recovery (Stratora contribution) | ~40 seconds after node is genuinely reachable again |
| Recovery (Total, depending on boot speed) | 45–100 seconds |

The 20–30s range is timing alignment: worst case is a node going down immediately after an evaluation cycle completes, requiring a full 10s wait for the next cycle plus up to 10s for Telegraf to collect and flush the ping data.

Reachability fast-path alerts (Node Unreachable, Agent Heartbeat Lost, Collector Offline) skip the standard 20-second resolution grace period because they already require a multi-cycle recovery streak before considering the node back. See [Alert Configurations — Evaluation](./alert-configurations.md#evaluation) for details.

A device that blocks ping but still delivers other data (SNMP, agent, API, or a passing HTTP check) does not raise Node Unreachable; see [Alerts — Node Unreachable detection](./alerts.md#node-unreachable--detection). For a device whose ping is already blocked, Node Unreachable fires once its other data is overdue, so detection follows that data's collection interval instead.

## High Packet Loss (Threshold Alert)

The High Packet Loss alert uses a rolling-average packet-loss percentage over a sliding window. It is a secondary signal for partial degradation — the Node Unreachable alert above is the primary indicator for complete connectivity loss.

| Event | Expected Time |
|-------|--------------|
| Detection (sustained packet loss) | ~60 seconds |
| Recovery detection (from stable ping) | 80–110 seconds |
| Recovery detection (from power-on) | ~120–150 seconds (boot + window decay + grace alignment) |

**Detection requires sustained loss.** A single dropped packet will not trigger an alert. Loss must exceed the configured threshold (default: 5% warning, 20% critical) over the full evaluation window (default: 60 seconds).

The 20-second resolution grace period applies to packet-loss threshold alerts and most other configurations.

## Alert Evaluation

Alert rules are evaluated on a configurable interval (default: 10 seconds). After a node transitions to offline/degraded, the alert rule evaluator must complete its next cycle before the alert fires and enters the notification pipeline.

## Notification Delivery

Notification delivery time depends on the channel:

| Channel | Typical Delivery |
|---------|-----------------|
| Email | 5-30 seconds (dependent on mail relay) |
| Slack | 1-5 seconds |
| Microsoft Teams | 1-5 seconds |
| Webhook | 1-3 seconds |
| SMS (Twilio - bidirectional) | 5-15 seconds |
| SMS (Twilio - polling mode) | 15-45 seconds (dependent on poll interval) |
| Voice (Twilio) | 10-30 seconds (call setup) |

## ACK / Escalate Response (SMS Polling Mode)

In deployments that accept no inbound connections from the internet, Stratora uses Twilio Sync polling to receive ACK and ESCALATE replies sent via SMS. The poll interval is configurable (default: 15 seconds).

| Action | Response Latency (polling mode) |
|--------|---------------------------------|
| ACK via SMS reply | Up to 1x poll interval (default: 15s or less) |
| ESCALATE via SMS reply | Up to 1x poll interval (default: 15s or less) |

In **bidirectional mode** (internet-accessible deployments), Twilio delivers inbound SMS replies directly to Stratora via webhook. ACK/Escalate response latency drops to approximately 1-3 seconds.

## End-to-End Example

For a node that goes offline:

1. **0s** - Node stops responding to ICMP ping
2. **~50s** - Loss threshold exceeded; node marked offline
3. **~60s** - Alert rule fires on next evaluation cycle
4. **~61-65s** - Slack/Teams notification delivered
5. **~70-90s** - Email delivered (mail relay dependent)
6. **~75-80s** - SMS delivered (Twilio bidirectional)
7. **~80-95s** - SMS delivered (Twilio polling mode)

> **Note:** The end-to-end times above reflect typical conditions. High-latency mail relays, Twilio rate limits, or large escalation team fan-out may add additional seconds.

## Holds That Can Delay a Notification

- **Possible site outage.** When at least half of a site's monitored devices, any root device, or at least 2 devices within a minute go down, Stratora holds the down alerts at that site for up to 60 seconds while it checks whether the whole site is down. If it is not, they notify, at most 60 seconds late. See [Site Unreachable](./site-unreachable.md#holds).
- **Collector applying a new config.** When a collector goes silent while it applies a new configuration, its devices' alerts wait for Collector Offline for as long as that alert is held (at most 3 minutes after the delivery). The node page shows "Held: waiting for Collector Offline".

## Response Times in Reports

Report figures for time to acknowledge and time to resolve count only alerts that really resolved:

- A [Reset](./alerts.md#reset) or another close without the condition clearing is not counted as a resolve.
- An alert whose recorded times are impossible (for example recorded while the server clock was wrong) is left out of the averages, and the report says how many it left out. It still counts in the totals.

## Tuning

The ping detection window and thresholds are configurable. Defaults are tuned to balance sensitivity against spurious alert suppression:

| Parameter | Default | Notes |
|-----------|---------|-------|
| Loss evaluation window | 60 seconds | Shorter = faster detection, more sensitive to transient loss |
| Alert threshold (warning) | 5% | |
| Alert threshold (critical) | 20% | |
| Twilio poll interval | 15 seconds | Polling mode only |

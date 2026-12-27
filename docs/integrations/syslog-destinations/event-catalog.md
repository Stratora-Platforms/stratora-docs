---
sidebar_label: Event catalog
title: Event Catalog
sidebar_position: 3
---

# Event Catalog

This is the complete list of events Stratora records and can forward to a [syslog destination](./index.md). Every event has:

- a stable **event type** (e.g. `alert.fired`) — match on it for specific events;
- a **wire MSGID** — what lands in the syslog `MSGID` field. Audit events use the bare action (`create`, `login`, …) so existing receiver rules keep matching; every other event uses its dotted type;
- a **category** (the seven sections below) — the unit a [destination filter](./configuration.md#step-4--filtering) matches on; and
- a **syslog severity** — also filterable, and carried in the PRI of every forwarded message.

Use the category and severity columns to build receiver-side routing rules, and the [per-destination filter](./configuration.md#step-4--filtering) to forward only what each destination needs.

:::note
This catalog is generated from Stratora's event registry and reflects the current release.
:::

## Severity scale

Syslog severity is **lower = more severe**. A destination's minimum-severity
filter forwards an event when its severity value is **at or below** the threshold.

| Value | Name | Used for |
|---|---|---|
| 2 | critical | A fired critical alert |
| 3 | error | Notification/escalation delivery failures, a node going offline |
| 4 | warning | Security negatives, destructive ops, downgrades, filter/credential changes, evaluator skip onset, a node going critical, a collector losing contact, a site failing over |
| 5 | notice | Configuration CRUD, login/logout, alert resolve/ack, a node going to warning, a collector back in contact, a site moving back to its collector |
| 6 | informational | Delivery attempts/success, escalation steps, system start/stop/upgrade, a node becoming healthy |

A `✓` in the **Dynamic** column means the severity can be raised from the
payload at emit time (an `alert.fired` follows the alert's own severity; a
role-changing user update escalates to warning; a version downgrade escalates to
warning; a `node.health_changed` follows the node's new status; a
`collector.failover` is warning when a site moves to the server's collector and
notice when it moves back).

## Security

| Event type | MSGID (wire) | Severity | Dynamic | Description |
|---|---|---|---|---|
| `agent.hostname_refused` | `agent.hostname_refused` | 4 (warning) |  | Agent heartbeat reported a hostname another node already has; the rename was refused and the node kept its hostname |
| `agent.ingest_refused` | `agent.ingest_refused` | 4 (warning) |  | Metric write refused (403) from an agent that is not linked to a node (registration never completed or was refused, or its node was deleted); at most once per agent every 10 minutes, suppressed count in details |
| `audit.decrypt` | `decrypt` | 4 (warning) |  | Audit log action 'decrypt' |
| `audit.login` | `login` | 5 (notice) |  | Audit log action 'login' |
| `audit.login_failed` | `login_failed` | 4 (warning) |  | Audit log action 'login_failed' |
| `audit.logout` | `logout` | 5 (notice) |  | Audit log action 'logout' |
| `audit.reveal` | `reveal` | 4 (warning) |  | Audit log action 'reveal' |
| `audit.revoke` | `revoke` | 5 (notice) |  | Audit log action 'revoke' |
| `audit.rotate` | `rotate` | 5 (notice) |  | Audit log action 'rotate' |
| `auth.denied` | `auth.denied` | 4 (warning) |  | Authorization denied (403), aggregated per user+route per minute |
| `auth.webhook_rejected` | `auth.webhook_rejected` | 4 (warning) |  | Inbound webhook signature validation failed (path, source IP, reason) — surfaces a misconfigured external_url instead of a silent 403 |
| `enrollment.failed` | `enrollment.failed` | 4 (warning) |  | Component enrollment rejected (bad/expired token) |
| `license.blocked` | `license.blocked` | 4 (warning) |  | Node addition blocked by the license gate |

## Configuration

| Event type | MSGID (wire) | Severity | Dynamic | Description |
|---|---|---|---|---|
| `audit.acme_renewal` | `acme_renewal` | 5 (notice) |  | Audit log action 'acme_renewal' |
| `audit.approve` | `approve` | 5 (notice) |  | Audit log action 'approve' |
| `audit.assign` | `assign` | 5 (notice) |  | Audit log action 'assign' |
| `audit.attach` | `attach` | 5 (notice) |  | Audit log action 'attach' |
| `audit.bulk_upsert` | `bulk_upsert` | 5 (notice) |  | Audit log action 'bulk_upsert' |
| `audit.create` | `create` | 5 (notice) |  | Audit log action 'create' |
| `audit.delete` | `delete` | 5 (notice) |  | Audit log action 'delete' |
| `audit.delete_blocked` | `delete_blocked` | 5 (notice) |  | Audit log action 'delete_blocked' |
| `audit.detach` | `detach` | 5 (notice) |  | Audit log action 'detach' |
| `audit.disable` | `disable` | 5 (notice) |  | Audit log action 'disable' |
| `audit.download` | `download` | 5 (notice) |  | Audit log action 'download' |
| `audit.enable` | `enable` | 5 (notice) |  | Audit log action 'enable' |
| `audit.import` | `import` | 5 (notice) |  | Audit log action 'import' |
| `audit.merge` | `merge` | 5 (notice) |  | Audit log action 'merge' |
| `audit.refresh_dns` | `refresh_dns` | 5 (notice) |  | Audit log action 'refresh_dns' |
| `audit.regenerate` | `regenerate` | 5 (notice) |  | Audit log action 'regenerate' |
| `audit.reject` | `reject` | 5 (notice) |  | Audit log action 'reject' |
| `audit.reload` | `reload` | 5 (notice) |  | Audit log action 'reload' |
| `audit.rewrap` | `rewrap` | 5 (notice) |  | Audit log action 'rewrap' |
| `audit.run` | `run` | 5 (notice) |  | Audit log action 'run' |
| `audit.syslog_destination_create` | `syslog_destination_create` | 4 (warning) |  | Audit log action 'syslog_destination_create' |
| `audit.syslog_destination_delete` | `syslog_destination_delete` | 4 (warning) |  | Audit log action 'syslog_destination_delete' |
| `audit.syslog_destination_disable` | `syslog_destination_disable` | 4 (warning) |  | Audit log action 'syslog_destination_disable' |
| `audit.syslog_destination_enable` | `syslog_destination_enable` | 4 (warning) |  | Audit log action 'syslog_destination_enable' |
| `audit.syslog_destination_test` | `syslog_destination_test` | 4 (warning) |  | Audit log action 'syslog_destination_test' |
| `audit.syslog_destination_update` | `syslog_destination_update` | 4 (warning) |  | Audit log action 'syslog_destination_update' |
| `audit.unassign` | `unassign` | 5 (notice) |  | Audit log action 'unassign' |
| `audit.update` | `update` | 5 (notice) | ✓ | Audit log action 'update' |

## Alert

| Event type | MSGID (wire) | Severity | Dynamic | Description |
|---|---|---|---|---|
| `alert.acknowledged` | `alert.acknowledged` | 5 (notice) |  | Alert acknowledged (actor_channel = ui/api/email_token/sms/voice) |
| `alert.escalation_team_changed` | `alert.escalation_team_changed` | 5 (notice) |  | An open alert moved to the escalation team its definition now has (reason definition_team_changed; from_team_id, null when it had none, to_team_id and provenance \{kind, actor, user_id, mechanism\} in details). Written by a definition save (mechanism definition_update) and by the startup pass that gives alerts with no team their definition's team (definition_team_sweep). Its escalation with the old team is stopped (escalation.stopped) and the new team's starts at step 1; an acknowledged alert is not moved |
| `alert.fired` | `alert.fired` | 4 (warning) | ✓ | Alert instance fired (severity follows the alert: crit=2, warning=4, info=6) |
| `alert.muted` | `alert.muted` | 5 (notice) |  | Alert muted: by a person, or by a mute schedule covering it (details.reason mute_schedule_started, mute_schedule_id, provenance) |
| `alert.reset` | `alert.reset` | 5 (notice) |  | Alert reset by a person (Reset to green): closed without its problem being seen to clear, and evaluated again on the next cycle. details.reason manual_reset, provenance \{kind, actor, user_id, mechanism alert_reset or alert_bulk_reset, channel ui or api\}, the optional comment and prev_state. If the problem is still there, a new alert fires with fired_after_reset and reset_alert_id in its alert.fired details |
| `alert.resolved` | `alert.resolved` | 5 (notice) |  | Alert resolved (auto or manual; actor in envelope). details.trigger says why; a resolve by the alert lifecycle also carries details.reason (definition_disabled, definition_deleted, or node_not_monitored or no_longer_applies with provenance.detail) and details.provenance \{kind, actor, user_id, mechanism\}; an enum alert's resolve carries details.recovery \{status read\|unreadable, value, label, reason, readAt, source\}, its value when it resolved |
| `alert.severity_changed` | `alert.severity_changed` | 5 (notice) |  | Alert severity transitioned (from/to in details) |
| `alert.suppressed` | `alert.suppressed` | 5 (notice) |  | An alert was suppressed: its node entered a maintenance window, or its site is in outage (reason site_outage, correlation_id = the Site Unreachable alert) |
| `alert.unmuted` | `alert.unmuted` | 5 (notice) |  | Alert unmuted: by a person, or when its mute ended (details.reason mute_expired, mute_schedule_ended or mute_schedule_expired, with provenance) |
| `alert.unsuppressed` | `alert.unsuppressed` | 5 (notice) |  | An alert left the suppressed state: its maintenance window ended, its site outage ended or was not confirmed (reason site_outage_ended or site_confirm_hold_expired), or it was closed because its definition was disabled or deleted (reason definition_disabled or definition_deleted, with provenance) |
| `audit.acknowledge` | `acknowledge` | 5 (notice) |  | Audit log action 'acknowledge' |
| `audit.escalate` | `escalate` | 5 (notice) |  | Audit log action 'escalate' |
| `audit.mute` | `mute` | 5 (notice) |  | Audit log action 'mute' |
| `audit.reset` | `reset` | 5 (notice) |  | Audit log action 'reset' |
| `audit.unmute` | `unmute` | 5 (notice) |  | Audit log action 'unmute' |

## Escalation

| Event type | MSGID (wire) | Severity | Dynamic | Description |
|---|---|---|---|---|
| `escalation.dispatch_resolved` | `escalation.dispatch_resolved` | 6 (informational) |  | Escalation dispatch recipient set resolved |
| `escalation.dispatch_skipped` | `escalation.dispatch_skipped` | 4 (warning) |  | Escalation dispatch skipped a recipient (diagnosis in envelope; also rotation_contact_load_failed). A channel that reached nobody carries reason no_recipients, provider_disabled, rotation_empty or rotation_unreadable |
| `escalation.exhausted` | `escalation.exhausted` | 3 (error) |  | Escalation reached its final step with no acknowledgement (terminal) |
| `escalation.resumed` | `escalation.resumed` | 6 (informational) |  | An escalation stopped by a site outage resumed where it stopped: the device was still down when the outage ended (reason site_outage_released; step in details). It ends again with exactly one exhausted\|stopped |
| `escalation.step_advanced` | `escalation.step_advanced` | 6 (informational) |  | Escalation advanced to a step (reason: initial, timeout, manual, or repeat) |
| `escalation.step_unsent` | `escalation.step_unsent` | 4 (warning) |  | No channel of an escalation step reached anyone: each had no recipients, its provider off, or an empty on-call rotation (step, channels, reasons in details: no_recipients, provider_disabled, rotation_empty, rotation_unreadable). Each such channel also has a skipped notification row with that give_up_reason and an escalation.dispatch_skipped event; the escalation still moves to its next step |
| `escalation.stopped` | `escalation.stopped` | 6 (informational) |  | Active escalation stopped before exhaustion (reason: acknowledged, resolved, suppressed, site_outage, manual_reset for a Reset, or definition_team_changed when the alert moved to its definition's new team; actor/channel/contact in details; a close by the alert lifecycle adds cause, e.g. definition_disabled, and provenance) — terminal unless escalation.resumed follows |

## Notification

| Event type | MSGID (wire) | Severity | Dynamic | Description |
|---|---|---|---|---|
| `notification.accepted` | `notification.accepted` | 6 (informational) |  | Notification accepted by the provider/relay (SMTP relay-accepted = final; Twilio API-accepted with SID = intermediate, delivery confirmed later) |
| `notification.attempt` | `notification.attempt` | 6 (informational) |  | Notification delivery attempt (per recipient/channel; attempt_number in details) |
| `notification.delivered` | `notification.delivered` | 6 (informational) |  | Provider-confirmed notification delivery (HTTP 2xx for webhook/Slack/Teams; Twilio terminal 'delivered') |
| `notification.failed` | `notification.failed` | 3 (error) |  | Notification delivery failed (provider error / HTTP status in details; outcome=failed\|undelivered\|exhausted) |

## System

| Event type | MSGID (wire) | Severity | Dynamic | Description |
|---|---|---|---|---|
| `audit.migrate` | `migrate` | 6 (informational) |  | Audit log action 'migrate' |
| `audit.purge` | `purge` | 4 (warning) |  | Audit log action 'purge' |
| `audit.retention_purged` | `audit.retention_purged` | 4 (warning) |  | Audit/event retention purge ran (deleted count in details) |
| `collector.comm_lost` | `collector.comm_lost` | 4 (warning) |  | A collector stopped heartbeating for its offline threshold (3 minutes; 10 minutes for collectors older than 2.5.3), whether or not a Collector Offline alert is enabled. Once per outage; collector and last heartbeat in details |
| `collector.comm_restored` | `collector.comm_restored` | 5 (notice) |  | An approved collector that had lost contact heartbeated again. down_seconds is the whole silence, from the last heartbeat before the loss (last_heartbeat_before_loss_at) to this heartbeat; lost_at is when the loss was recorded |
| `collector.config_apply_ended` | `collector.config_apply_ended` | 5 (notice) | ✓ | The end of a config-apply hold. Outcome: applied, validation_failed, rolled_back or apply_failed (the collector's deploy report; apply_failed: the config could not be written or prepared for Telegraf), acknowledged_by_poll (a poll with the delivered config's hash), back_in_contact (it checked in and sent no deploy report within 30 s), or cap_exceeded (still silent at the 3-minute cap; Collector Offline evaluates as normal). Raised to warning=4 for validation_failed, rolled_back, apply_failed and cap_exceeded. Once per apply; the collector, the episode's delivered_at, back_at (its first check-in), silent_seconds (delivery to first check-in) and the outcome in details, with apply_error (the collector's error) for apply_failed |
| `collector.config_apply_hold` | `collector.config_apply_hold` | 5 (notice) |  | A collector went silent while applying a config the server had just delivered (collectors older than 2.5.3 do not check in while they restart Telegraf), so its Collector Offline alert is held until the collector reports, at most 3 minutes after the delivery. Not for a redelivery of a config whose last apply failed, and at most once per collector in 15 minutes. Once per apply; the collector, delivered_at, hold_until and the reason in details |
| `collector.data_late` | `collector.data_late` | 5 (notice) |  | A collector's Telegraf delivered buffered metrics late: the ingest proxy accepted ping samples older than the collector's normal delivery delay by more than 60 seconds, so those minutes were not monitored live. Recorded only for a backlog: more distinct ping samples per series than one per that series' ping interval (the interval the config the collector applied pings it at: 10 seconds, 30 for a WAN circuit's device template) of the time they arrived over, by at least three, spanning at least 20 seconds more than that time; while the server does not know the config a collector runs (a change not reported applied, a rollback, no record), late-data detection is paused for that collector (collector.late_check_paused, until collector.late_check_resumed) and its late samples are not counted; they are recorded as collector.late_not_checked only when they look like a replay whatever the config. So an outage under about 100 seconds, replayed at once, is not recorded (about 3 minutes for a collector that pings only every 30 seconds); a backlog sent slower than about 1.5 times real time may be marked only in part, or not at all, and the last sample or two of a drain may not be marked; and under the generated Telegraf timing (2-second collection and flush jitter) a clock being stepped, slewed or corrected in stages is not recorded. A collector with no ping checks (SNMP or HTTP only, or ping disabled) is not covered; under heavy load some batches are not checked. One event per episode (its late batches until 2 minutes pass without one, at most 15 minutes). Details: the collector, the late sample time ranges (from/to and ranges), first and last receipt, batch and sample counts, the longest delay beyond the collector's normal delay (max_excess_delay_seconds), the threshold, caught_up and ended: caught_up (a later batch showed the collector back at its normal delay), stopped (its batches stopped before one showed it caught up), split (closed at the 15-minute limit) or range_cap (closed at 20 separate late stretches; for both, the rest is a new episode, recorded only if it is a backlog on its own), or shutdown (the server stopped first); batches_not_checked (batches not checked under heavy load while it was open; late data may be missing); ping_intervals (the intervals the samples were counted at, with their source, applied_config, and how many series had each) and applied_config_hash (the config they were read from). No cause is claimed |
| `collector.failover` | `collector.failover` | 5 (notice) | ✓ | A site's monitoring moved between collectors: back to its preferred collector (notice=5), or to its failover partner (the server's collector, or the standby of its collector HA pair) when the active collector is offline or not approved (raised to warning=4). From/to collector, node counts, and for an HA pair pair_id, pair_name and member_role in details |
| `collector.failover_blocked` | `collector.failover_blocked` | 3 (error) |  | A site's or collector HA pair's active collector is offline or not approved and no healthy failover partner is left, so its nodes stayed where they are (nothing moves to the server's collector unless it is the configured partner). Once per episode; the collectors, the partner's problem and the affected sites in details |
| `collector.failover_unblocked` | `collector.failover_unblocked` | 5 (notice) |  | The end of a "no healthy partner" episode of a site or collector HA pair: it is no longer blocked from failing over (a member is healthy again, or the site or pair changed). Once per episode; the pair or site, its sites and when the episode began (blocked_at) in details |
| `collector.late_check_paused` | `collector.late_check_paused` | 5 (notice) |  | Late-data detection paused for a collector: from this time (the server's receipt clock), the server cannot check whether the collector's ping data arrives late, because it does not know the ping intervals of the config the collector runs. Data that arrived late in this time is not marked late. Detection pauses while the collector's config is unconfirmed: it has not reported applying the config last delivered to it (reason config_not_applied), it rolled it back or failed to validate it (config_rolled_back, until its config next changes), the server has no record of a delivery to it (no_apply_record, as after the upgrade that added the record, until the collector restarts or is sent a config), no config was generated for it (no_config), the server could not read the collector's config (interval_read_failed), or the config has no ping interval for its pinged devices (interval_unknown). Recorded when the state begins, for a collector sending ping data, from the decision the server makes at most once a minute; it says what the server knew, not that any data was late or live. Every config change records a brief pause, from the delivery until the collector reports it applied: about a minute, about 2 minutes for a burst of changes. The timeline draws only pauses of 2 minutes or more (and any still open) and counts the shorter ones (short_pause_count); the event list returns every record. Details: the collector, the reason, at, basis receipt_time and the applied config hash. Ends with collector.late_check_resumed |
| `collector.late_check_resumed` | `collector.late_check_resumed` | 6 (informational) |  | A late-data detection pause for a collector ended (see collector.late_check_paused). Details: the collector, the reason it was paused for, paused_at and at (the server's receipt clock) and ended: checkable (the server knows the collector's config again), reason_changed (still paused, for another reason: a new pause begins), shutdown (the server stopped), collector_quiet (the collector sent no ping data for hours) or server_restart (written when the server starts, for a pause its previous run left open after a crash; the collector's next ping data decides again) |
| `collector.late_not_checked` | `collector.late_not_checked` | 5 (notice) |  | A collector's Telegraf delivered ping samples whose timestamps were more than 60 seconds older than its normal delivery delay, as a replay of buffered data brings them, but whether that was a buffered backlog or the collector's clock being corrected could not be tested, because the server did not know the ping intervals of the config the collector runs. So the samples are not recorded as late data, and those minutes are neither shown as late nor known to be monitored live. Recorded only when the samples would be a backlog even at the longest ping interval a generated config writes (30 seconds) and one batch brought at least six of one series' samples spanning at least 40 seconds of sample time less its largest gap (about 50 seconds at the 10-second interval); a clock correction is not recorded. So on a collector sending more than about 150 metrics per 10 seconds (Telegraf writes at most 1,000 per batch), or for a slow drain, it does not fire; the paused period (collector.late_check_paused) says the check was off then. Reasons: the collector has not reported applying the config last delivered to it (config_not_applied), rolled it back or failed to validate it (config_rolled_back), the server has no record of a delivery to it (no_apply_record, as after the upgrade that added the record until the collector reports its running config or is sent a new one), no config was generated (no_config), the server could not read its applied config (interval_read_failed), or the applied config has no ping interval for the series (interval_unknown). Once per episode. Details: the collector, the reason, the sample time ranges (basis sample_timestamps: the collector's clock, not receipt time), first and last receipt, batch, late and unchecked sample counts and the applied config hash |
| `evaluator.cycle_skip_ended` | `evaluator.cycle_skip_ended` | 5 (notice) |  | Alert evaluator resumed (skipped-cycle count and duration in details) |
| `evaluator.cycle_skip_started` | `evaluator.cycle_skip_started` | 4 (warning) |  | Alert evaluator began skipping cycles (metric source unavailable) |
| `system.certificate_renewal` | `system.certificate_renewal` | 5 (notice) | ✓ | The server's own record about its certificates and their automatic renewal, with no person involved: renewal setup checked at startup (event acme_renewal_migration), a scheduled renewal run (acme_renewal_internal, acme_renewal_history), the renewal machinery's folders, scripts and deploys (other acme_* events), and Stratora's self-signed server certificate renewed or confirmed as served (default_certificate_renewed, default_certificate_served). details.event says which; outcome, domain and errors in details. A person's certificate request or renewal setting stays audit.acme_renewal or audit.update. The audit row keeps action acme_renewal (or update for the self-signed certificate) on resource type settings. Raised to warning=4 when the record says a renewal failed, is held or paused, or found something it does not trust (a failure, held, rolled-back or refused outcome, an untrusted file, folder or settings, the clock check pausing renewals, DNS-01 renewals that cannot run) |
| `system.cursor_reset` | `system.cursor_reset` | 4 (warning) |  | Syslog destination cursor was beyond the transaction horizon (dump/restore) and was reset to head |
| `system.definition_close_swept` | `system.definition_close_swept` | 5 (notice) |  | The maintenance sweep closed open alerts a disabled or deleted alert definition still had: its own close did not finish, or an earlier version disabled it without closing them (one per definition per pass; definition_id, definition_type, reason definition_disabled or definition_deleted, closed, provenance in details). Each alert also gets alert.resolved or alert.unsuppressed; no close notice is sent for them |
| `system.install_check` | `system.install_check` | 4 (warning) |  | The server's startup check of its install folder found that standard users may be able to add or change files Stratora runs as SYSTEM (event install_folder_untrusted; folder, findings and fix in details). Written when the findings change, not at every start; the fix is a Repair from Apps & features. The audit row keeps action run on resource type system |
| `system.notification_backfill` | `system.notification_backfill` | 5 (notice) |  | The notification sweep settled pending notification history rows left by earlier versions (older than a day, no queue row) as failed with give-up reason abandoned, in one summary instead of one notification.failed each (settled, older_than_hours, give_up_reason, provenance in details) |
| `system.server_down` | `system.server_down` | 5 (notice) |  | Server was not running (from/to/reason in details: planned, upgrade or crash), recorded at startup |
| `system.shutdown` | `system.shutdown` | 6 (informational) |  | Server graceful shutdown |
| `system.upgraded` | `system.upgraded` | 6 (informational) | ✓ | Server version changed since last run (from/to/direction in details; downgrade raised to warning=4) |

## Node

| Event type | MSGID (wire) | Severity | Dynamic | Description |
|---|---|---|---|---|
| `node.health_changed` | `node.health_changed` | 6 (informational) | ✓ | A node's health status changed (from/to in details, and cause when an action caused it, e.g. manual_reset after a Reset; severity follows the new status: offline=3, critical=4, warning=5, otherwise 6) |


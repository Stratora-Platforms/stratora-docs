---
sidebar_label: Collectors
title: Collectors
---

# Collectors

![Collectors page — status cards, Monitoring coverage and the failover map of the server, its collectors and their sites](/img/collection/collectors.png)

A **collector** is the component that polls your infrastructure and sends metrics back to the Stratora server. Collectors use an embedded [Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) instance for metric collection — the Stratora server generates Telegraf configurations from your device templates and delivers them to each collector automatically.

---

## Architecture

### Local Collector

Every Stratora server includes a **local collector** that runs on the same machine as the backend. This handles monitoring for devices reachable from the server's network — typically the primary data center or management VLAN.

The local collector requires no extra installation. It's deployed as part of the standard Stratora server setup, and it is approved at install, so it starts monitoring straight away.

### Remote Collectors

For devices in networks not reachable from the server — branch offices, factory floors, isolated OT segments — you deploy a **remote collector**. Each remote collector:

- Runs at the remote site as a Windows service
- Polls local devices via SNMP, ICMP, and other protocols
- Sends all collected metrics back to the Stratora server over HTTPS
- Waits for an administrator's approval after it enrolls (see [Approving a Remote Collector](#approving-a-remote-collector))
- Once approved, pulls its configuration from the server every 10 seconds
- Runs [network scans](./remote-scanning.md) for its sites, when scans are allowed on it

You can deploy as many remote collectors as your environment needs. Each one operates independently — if the WAN link to the server goes down, collectors buffer metrics in memory during temporary connectivity interruptions. For brief outages, metrics are retained and delivered when connectivity resumes. During extended outages or restarts, in-memory buffers may be exhausted, resulting in partial metric gaps.

---

## The Collectors Page

**Collection → Collectors** opens on four status cards, the **Monitoring coverage** bar and the **failover map**.

### Status cards

**Total**, **Online**, **Degraded** and **Offline** count your collectors. Each card shows the last 24 hours as a sparkline, with the change since then. Click a card to list and map only the collectors it counts; click **Total** to show them all. The filter is part of the page address (for example `/collectors?status=offline`), so you can bookmark it. Home's collectors line opens the same filtered list.

Total includes the Stratora server's own collector. A collector waiting for approval, or rejected, counts as offline.

### Failover map

The map shows where your monitoring data flows: the Stratora server at the top, your collectors under it (the two members of an [HA pair](./collector-ha-pairs.md) side by side), and each collector's sites under it.

- A moving line means data is flowing on it. A standby is linked but still.
- Sites that fall back to the Stratora server have a faint dotted line to it, which moves only while they actually run there.
- Sites with no failover end in an amber marker.
- Config and ingest warnings, such as "No metrics received" or "Config rolled back", show as a marker on the collector, with the text on hover.

Hover a collector to pick out its lines and sites; click it to open its details. The map pans and zooms like the topology maps, and stacks into one column on a phone. On large estates it is grouped into sections by the collectors' **Location**, and sections with nothing to check start folded.

### Monitoring coverage

Above the map, **Monitoring coverage** shows how many of your sites have failover protection: HA protected, server fallback, unprotected, and on the Stratora server. A short line says when some are not protected as configured right now, for example a pair that has failed over or a standby that is not ready. Click a count to highlight those collectors on the map; click it again or press Esc to clear. **Exceptions only** shows just what needs a look.

If nothing monitors some sites (their collector is down and nothing took over), the map and the coverage say so with an "N sites not monitored" button.

### Table view

Switch to the table view for a list with these columns: Name, Failover, Hostname, IP Address, Location, Status, Warnings, Uptime, Metrics and Nodes. Version, Config Hash, Config and Telegraf can be turned on. The **Failover** column sums up each collector's protection in a few words, such as "HA: PEK-COL-02 ready", "Failed over to PEK-COL-02", "Fallback: Stratora server" or "No failover (3 sites)", with the detail on hover.

Once you have two approved remote collectors, a **HA pairs** tab appears next to **Collectors**. See [Collector HA Pairs](./collector-ha-pairs.md).

---

## Deploying a Remote Collector

The fastest way to deploy a collector is from the **Deploy Collector** modal in the UI. Navigate to **Collection → Collectors** and click the **Deploy Collector** button. The modal provides two modes:

- **Silent Install** — generates a ready-to-run `msiexec` command with your server URL, enrollment token and collector name filled in. Copy and run it on the target server from a Command Prompt opened with **Run as administrator**. The collector enrolls under the name you typed. A value the installer would refuse (a double quote, a percent sign, a backslash, a tab or line break, or `$` in the name) is flagged, and no command is offered until you fix it. The installer has no site setting: once the collector is approved, choose it as the site's collector in the [site's settings](../infrastructure/sites.md).
- **Interactive Install** — download the MSI and run it manually. The modal shows your server URL for reference.

The MSI can also be downloaded directly at `/api/v1/downloads/collector/windows`.

For the full steps (prerequisites, every installer property, custom folders, upgrade, repair and uninstall), see [Install a Remote Collector](/docs/installation/remote-collector).

### MSI Installer

Remote collectors are installed via an MSI package. During installation you provide:

| Parameter | Required | Description |
|-----------|----------|-------------|
| `SERVER_URL` | Yes | Your Stratora server URL (e.g., `https://stratora.halden.example`) |
| `ENROLLMENT_TOKEN` | Yes | An [enrollment token](./enrollment.md) generated in the Stratora UI |
| `COLLECTOR_NAME` | No | Optional display name for the collector |

### Interactive Install

Run the MSI and enter the server URL and enrollment token when prompted.

### Silent Install

For automated deployments (PDQ Deploy, SCCM, Intune, GPO):

```cmd
msiexec /i StratoraCollector.msi /qn SERVER_URL="https://stratora.halden.example" ENROLLMENT_TOKEN="enroll_xxxxx"
```

| Flag | Effect |
|------|--------|
| `/qn` | Fully silent (no UI) |
| `/qb` | Basic UI (progress bar only) |
| `/l*v C:\temp\install.log` | Verbose logging to file |

:::tip
Each Remote Collector install uses **two** uses of its enrollment token: one for the collector and one for the agent installed with it. Create a multi-use token with at least two uses per collector and a short expiration window, and copy the whole token, including the part after `.sha256:`. See [Enrollment](./enrollment.md) for details.
:::

### What Gets Installed

The installer creates:
- **StratoraCollector** — Windows service that manages the collector lifecycle
- **stratora-collector-telegraf** — Windows service running the embedded Telegraf instance
- A system tray indicator showing collector status
- Configuration file storing the collector's identity and API key

On first startup, the collector registers with the server using the enrollment token and receives a unique API key. See [Enrollment](./enrollment.md) for how this works.

---

## Approving a Remote Collector

A remote collector that enrolls with an enrollment token you created waits for approval. Until an administrator approves it, the collector sends no data and receives no configuration.

To approve it:

1. Open **Infrastructure → Nodes**. When collectors are waiting, a banner at the top of Stratora also tells administrators and links to this list.
2. Under **Collectors waiting for approval**, find the collector. Each one is shown with the node of the agent installed with it.
3. Click **Approve** or **Reject**.

You can also approve or reject a pending collector on **Collection → Collectors**: collectors waiting for approval are listed above the map with **Approve** and **Reject**, whatever status filter is on.

**The collector and its agent are decided together.** The Collector MSI also installs a Stratora Agent on the same computer, so the collector's own host is monitored. Once that agent has registered, approving the collector also approves that agent's node, and rejecting the collector rejects that node, so you don't have to decide the pair twice. Stratora pairs them only when the collector and the agent enrolled with the same enrollment token and from the same address, as they do when the Collector MSI installs both; otherwise each is approved on its own. In the pending node list, that node shows **(with collector *name*)**, and approving or rejecting it there decides both. A node or collector that has already been approved or rejected is not changed by its partner's decision.

**Approving a collector needs an administrator.** Only the Admin role can approve or reject collectors, and that includes the node of a collector's agent. Operators and viewers can see the list of pending collectors and their nodes, but cannot approve or reject them.

**While it waits, the collector keeps running.** It checks with the server about once a minute, and picks up its configuration within about a minute of being approved. You don't need to restart or reinstall it.

:::note Upgrades
Collectors that were already enrolled before you upgraded the server stay approved. Only collectors that enroll after the upgrade wait for approval. The server's own local collector is approved at install.
:::

---

## Configuration Delivery

Collectors don't need manual configuration. The Stratora server generates each collector's Telegraf config automatically based on the nodes assigned to it.

### How It Works

1. You assign nodes to a collector (directly or through the [site's collector](#assigning-collectors-to-sites))
2. The server renders Telegraf configuration from each node's device template, injecting the node's IP, credentials, and collection interval
3. The collector polls for config changes every 10 seconds
4. When a change is detected, the collector applies it with a safe deployment pipeline

### Safe Config Deployment

Config updates go through a validation-and-rollback pipeline:

1. **Write** — new config written to a staging file
2. **Validate** — `telegraf --test` verifies the config parses correctly
3. **Backup** — current running config backed up
4. **Promote** — staging config becomes active
5. **Restart** — Telegraf service restarted with the new config
6. **Verify** — collector confirms Telegraf is running after 10 seconds
7. **Rollback** — if Telegraf crashes, the backup config is restored and a failure is reported

:::info
Config delivery uses hash-based change detection. If nothing changed since the last poll, the server returns a `304 Not Modified` and the collector skips the update entirely.
:::

### Dirty Flag and Debounce

Changes that affect a collector's config (node edits, credential changes, template updates) set a **dirty flag** on the collector. A 5-second debounce window batches rapid changes — so editing five nodes in quick succession produces one config regeneration, not five.

**Dirty flag triggers:**
- Node created, updated, deleted, or reassigned
- Credential attached, detached, or modified
- Device template reloaded
- Server restart (all online collectors marked dirty)

---

## Collector Health

Each collector reports its health to the server, including:

- **Status** — online, degraded or offline (see below)
- **Telegraf running** — whether the Telegraf process is active
- **Config version** — which config hash is currently loaded
- **Metrics flowing** — whether metrics are actively being sent
- **Resource usage** — CPU, memory, and disk utilization of the collector host
- **Error count** — accumulated errors for troubleshooting

View collector health from **Collection → Collectors** or from the site detail view.

A collector counts as **offline** only when its heartbeat and its data have both stopped. Two in-between states show as Degraded:

| Shown as | Meaning |
|---|---|
| **Not checking in (metrics still arriving)** | The collector service stopped checking in, but its Telegraf still delivers metrics. The service may be stopped or unable to reach the server. It is not failed over. |
| **Online, metrics not landing** | The collector checks in, but none of its metrics has reached the server for over 3 minutes, or Collector Metrics Stale is open for it. It is never drawn as delivering, and as a standby it is not ready. |

Collector Metrics Stale checks every approved collector, including an idle one such as an HA standby with no devices of its own, because every collector also sends its own system metrics.

### Abandoned installs

An approved collector that was approved more than 24 hours ago and never checked in, or checked in only in the first 10 minutes after setup and has been silent since, shows an **Abandoned install?** badge on the Collectors page and in **Collection → Enrollment → Registered Components**, where you can revoke it in one click. It still counts as offline until you revoke it.

### Service restarts

If the collector service fails, it exits with an error code, so Windows restarts it after 30, 60 and 120 seconds. A normal stop, a host shutdown and a refused enrollment token exit cleanly and are not restarted.

When Telegraf does not stop within 10 seconds (for example during a config deploy while SNMP devices don't answer), the collector ends the Telegraf process. It writes an Information event to the Application log first (source `Stratora`, event ID 4251) saying why, so the System event 7034 that follows can be matched to an intended stop.

### Deleting a collector

Deleting a collector closes its open alerts (Collector Offline, Collector Metrics Stale, Collector Failover) as "no longer applies (collector deleted)".

### Out of date collectors

A collector that runs an older version than the server ships shows an **Out of date** badge on **Collection → Collectors**, and the page shows how many are out of date under the total. To list only those, choose **Out of date** in the version filter, or open `/collectors?version=outdated`. Upgrade them after each server upgrade; see [Upgrading Stratora](../administration/upgrading-stratora.md). A collector that hasn't reported a version yet, or that runs a development build, is not counted as out of date.

### Renaming a collector

Administrators can rename a collector: on **Collection → Collectors**, select one collector and choose **Rename**. The dialog shows the collector's host name next to the name. A name the server refuses (longer than 128 characters, or with a control character, a double quote, a backslash or `$`) is shown under the field. Other users don't see the **Rename** button.

![Rename collector dialog with the collector's host name and the new name](/img/collection/collectors-rename.png)

---

## Assigning Collectors to Sites

Each [site](../infrastructure/sites.md) has one **Collector** setting: a single collector or an [HA pair](./collector-ha-pairs.md). When you add a node to a site, it is assigned to the collector the site runs on. This is the recommended approach for multi-site deployments: one collector (or one pair) per site, with the assignment handled automatically.

You can also override the collector on individual nodes; a collector you set by hand on a node is kept.

A site on a single collector has an **If it goes offline** choice:

- **Move to the server's collector** (the default): the site's nodes fail over to the Stratora server's own collector, as described below.
- **Stay on this collector**: the nodes stay where they are. Use this for sites the server cannot reach, such as segmented or OT networks, or pick an HA pair.

The site page shows the collector the site runs on now and why, and the Sites list's **Collector** column shows a **Failed over** badge while a site runs on its failover partner.

### Failover to the server's collector

When a site's remote collector goes offline, and the site is set to move, its nodes move to the server's own collector, so they stay monitored if the server can reach them. They move back once the collector has stayed back online.

- **Remote collectors on 2.5.3 or later** fail over after 3 minutes offline, so the nodes move about 3-4 minutes after the last heartbeat. If one remote collector serves two or more sites, it takes about 5-6 minutes.
- **Remote collectors on 2.5.2 or earlier** keep the old timing until they are upgraded: their sites fail over about 10-11 minutes after the last heartbeat.
- Any outage of a collector longer than 3 minutes, **including a planned reboot or upgrade of its host**, moves its sites to the partner and back afterwards.
- Nodes move only to a partner that is approved, online and whose metrics are landing. If the server's collector is not, nothing moves, and the Collector Failover alert says no healthy partner is left.
- A collector whose service stopped while its Telegraf still delivers data is not failed over.

### Collector Failover alert

The built-in **Collector Failover** alert raises:

- a warning when a collector's sites move to their failover partner (one alert per collector or HA pair, however many sites move; it resolves 10 minutes after they are back);
- a warning while an HA pair's standby is not healthy;
- a critical alert when no healthy partner is left.

It is enabled on every install. On an install upgraded from an earlier release, it has no escalation team, so it shows in Stratora but notifies nobody until you assign a team to it under alert definitions. See [Alert Configurations](../alerting/alert-configurations.md).

---

## Scans

Network scans run on collectors: the server's own collector, or the collector a site runs on. Each collector's details have a **Scans** section where an administrator turns scans on or off, sets the scan rate and lists scan networks. See [Remote Scanning](./remote-scanning.md).

---

## Telegraf Integration

Collectors use Telegraf as their collection engine. Stratora manages Telegraf entirely — you never need to edit Telegraf configs by hand. The server:

- Generates input plugins based on device templates (SNMP, ping, vSphere API, Proxmox VE API, HTTP checks)
- Configures the output plugin to send metrics to the Stratora ingest endpoint with the collector's API key
- Injects node-level tags (node ID, node name) so every metric is traceable back to its source
- Sets collection intervals per target (10 seconds default, 60 seconds for NAS devices, 300 seconds for vCenter)

---
sidebar_label: Agents
title: Agents
sidebar_position: 1
---

# Agents

![Agents list — deployed Linux and Windows agents with health, version, host, and last-checkin](/img/collection/agents.png)

The **Stratora Agent** is a lightweight service installed on your monitored endpoints (Windows and Linux servers). It collects system metrics — CPU, memory, disk, network, and running services — and reports them back to the Stratora server. Agents use an embedded Telegraf instance for metric collection and communicate with the server over HTTPS.

Unlike SNMP-based monitoring (which is polled by a [collector](./collectors.md)), agents **push** metrics from the host itself. This gives you deeper OS-level visibility and works well for servers behind firewalls or in network segments where inbound SNMP polling isn't practical.

---

## Supported Platforms

| Platform | Installer | Supported | Tested with 2.5.3 |
|----------|-----------|-------------|-------------------|
| Windows Server / Desktop | MSI (x64) | Windows Server 2016, 2019, 2022, 2025; Windows 10, 11 (64-bit) | Windows Server 2022 |
| Debian / Ubuntu | `.deb` | amd64 with systemd | Debian 12, Ubuntu 24.04 LTS |
| RHEL family | `.rpm` | amd64 with systemd | Rocky Linux 8 (SELinux enforcing) |

Windows Server 2016, 2019, 2022 and 2025 (64-bit) are supported, and so are 64-bit Windows 10 and 11. This release was tested on Windows Server 2022. Linux distributions other than those listed were not tested with this release. Step-by-step install, upgrade and uninstall guides: [Windows Agent](/docs/installation/windows-agent) and [Linux Agent](/docs/installation/linux-agent). The Stratora server and every Remote Collector already include an agent, so you don't install one there.

Per-platform prerequisites — firewall rules, supported distributions, and what to enable before deploying the agent — are documented in [Windows hosts](/docs/prerequisites/windows-hosts) and [Linux hosts](/docs/prerequisites/linux-hosts).

:::caution Before deploying — check per-host prerequisites
The default Windows Server firewall blocks inbound ICMP Echo Request, which makes monitored hosts appear unreachable on the Nodes list even when the agent is healthy. Enable the rule per [Windows hosts → ICMP Echo Request](/docs/prerequisites/windows-hosts#network--icmp-echo-request-for-reachability-checks) before deploying agents to a Windows fleet. Linux hosts typically allow ICMP by default — see [Linux hosts](/docs/prerequisites/linux-hosts#network--icmp-echo-request-for-reachability-checks) if you've hardened `firewalld`, `ufw`, or `iptables`.
:::

---

## Deploying Agents

Navigate to **Collection → Agents** to access the deployment page. The page provides platform-specific install commands with your server URL pre-filled.

### Before You Start

You'll need an **enrollment token** — this is the temporary credential the agent uses to register with the server. You can select an existing token or generate a new one directly from the Agents page. See [Enrollment](./enrollment.md) for details on token types and security.

Optionally, select a **target site** to assign agents to a specific site on first registration.

### Windows — Silent Install

For automated deployments (GPO, SCCM, Intune, PDQ Deploy, Ansible):

1. Download the MSI from the Agents page or use the download URL: `/api/v1/downloads/agent/windows`
2. Run the generated silent install command:

```cmd
msiexec /i StratoraAgent.msi /qn SERVERURL="https://stratora.halden.example" ENROLLTOKEN="enroll_xxxxx" SITE="US-NYC-01"
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `SERVERURL` | Yes | Your Stratora server URL |
| `ENROLLTOKEN` | Yes | Enrollment token from the Agents page |
| `SITE` | No | Target site name for auto-assignment |

| Flag | Effect |
|------|--------|
| `/qn` | Fully silent (no UI) |
| `/qb` | Basic UI (progress bar only) |
| `/l*v C:\temp\install.log` | Verbose logging to file |

The Agents page generates this command with your values pre-filled — just copy and run.

### Windows — Interactive Install

1. Download the MSI from the Agents page
2. Run the installer
3. The setup wizard prompts for your server URL and enrollment token

### Linux — Debian / Ubuntu

1. Download or curl the `.deb` package:

```bash
curl -sko /tmp/stratora-agent.deb https://stratora.halden.example/api/v1/downloads/agent/linux-deb
sudo dpkg -i /tmp/stratora-agent.deb
```

2. Create the agent configuration file (owned by the `stratora` user, mode `0600`), write the configuration and start the service:

```bash
sudo install -m 0600 -o stratora -g stratora /dev/null /etc/stratora/agent.json && sudo tee /etc/stratora/agent.json > /dev/null << 'EOF'
{ "server_url": "https://stratora.halden.example", "enrollment_token": "enroll_xxxxx", "site_name": "US-NYC-01" }
EOF
sudo systemctl enable --now stratora-agent
```

### Linux — RHEL / Rocky / Alma

1. Download or curl the `.rpm` package:

```bash
curl -sko /tmp/stratora-agent.rpm https://stratora.halden.example/api/v1/downloads/agent/linux-rpm
sudo rpm -i /tmp/stratora-agent.rpm
```

2. Create the agent configuration file (owned by the `stratora` user, mode `0600`), write the configuration and start the service:

```bash
sudo install -m 0600 -o stratora -g stratora /dev/null /etc/stratora/agent.json && sudo tee /etc/stratora/agent.json > /dev/null << 'EOF'
{ "server_url": "https://stratora.halden.example", "enrollment_token": "enroll_xxxxx", "site_name": "US-NYC-01" }
EOF
sudo systemctl enable --now stratora-agent
```

:::tip
The Agents page generates these commands with your server URL and selected token pre-filled. Use the copy button to grab the exact commands for your environment.
:::

---

## Verifying Enrollment

After installation, the agent registers with the server within seconds. To confirm:

1. Navigate to **Infrastructure → Nodes** — the agent's host should appear with status **Healthy**
2. Check the node's detail page for incoming metrics (CPU, memory, disk)

If the agent doesn't appear, check:
- Network connectivity from the host to the Stratora server (HTTPS, port 443)
- That the enrollment token hasn't expired or been exhausted
- Agent service status: `sc query StratoraAgent` (Windows) or `systemctl status stratora-agent` (Linux)

---

## What Gets Installed

### Windows

- **StratoraAgent** — Windows service managing the agent lifecycle (register/heartbeat, hostname detection, role detection, Telegraf config generation)
- **stratora-agent-telegraf** — Windows service running the embedded Telegraf instance that collects and ships metrics
- **stratora-tray.exe** — system-wide tray indicator (launched at logon for every interactive user) that shows agent connection status and links to logs
- Installed to `C:\Program Files\Stratora\`, with the configuration (`config.json`) in that folder
- Agent log at `C:\Program Files\Stratora\logs\agent.log` (when it reaches 10 MB it is renamed to `agent.<date>-<time>.log` and a new one starts). An agent installed in a custom folder writes its log to the `logs` folder of that install folder.
- Telegraf log at `agent-telegraf.log` in the same `logs` folder (admin-only, rotated at 10 MB with 5 archives). Input errors such as a missing counter show here.
- `C:\ProgramData\Stratora\`: the agent writes only its status file, `agent-status.json`, there. The installer also creates a `C:\ProgramData\Stratora\logs` folder, but the agent does not write its log there.

### Linux

- **stratora-agent** — systemd service at `/opt/stratora/bin/stratora-agent`, running as the `stratora` user
- Embedded Telegraf managed as a subprocess (linked to the system package's `telegraf` binary at install time if available)
- Configuration at `/etc/stratora/agent.json` (owner `stratora`, mode `0600`; the agent and the package keep it that way)
- State at `/var/lib/stratora/`
- Logs via journald: `journalctl -u stratora-agent -f`
- `/opt/stratora/dmi-serial`: the host's serial numbers, copied there by a root step at install, upgrade and each service start, because only root can read them from the firmware tables. Only root can write the file; the agent, running as `stratora`, can only read it. Removing the package deletes it.

---

## Collected Metrics

Both platforms ship metrics every 10 seconds using an embedded Telegraf instance that writes to the Stratora ingest proxy in InfluxDB line protocol (Linux) or Prometheus remote-write (Windows). The metrics list below reflects what is actually configured in the agent's bundled `telegraf-agent.conf`.

### Windows

Collected via Windows Performance Counters (`win_perf_counters`) plus the cross-platform `mem`, `disk`, and `system` inputs:

| Category | Source | Metrics |
|----------|--------|---------|
| CPU | `Processor` (`_Total`) | `% Processor Time`, `% Idle Time`, `% User Time`, `% Privileged Time`, `% Interrupt Time` |
| Memory | `Memory` + `inputs.mem` | Available Bytes, Committed Bytes, Cache Bytes, Pool paged/non-paged, Pages/sec, Page Faults/sec, plus `mem_total` / `mem_used_percent` |
| Disk (logical) | `LogicalDisk` (all) | % Free Space, Free Megabytes, % Disk Time, Read/Write Bytes/sec, Reads/Writes per sec |
| Network | `Network Interface` (all) | Bytes Sent/Received per sec, Packets Sent/Received per sec, inbound/outbound errors |
| System | `System` + `inputs.system` | Context Switches/sec, System Calls/sec, Processor Queue Length, System Up Time |
| Services | `inputs.win_services` | State of all installed Windows services |
| Network adapters | Agent | Each adapter's link and admin state (up, down, disabled), type and speed. A topology link drawn to a Windows host's adapter shows whether it is up. Hidden adapters are left out. |

The agent reads the OS name and version, manufacturer, model and serial number directly from Windows, so they are filled in whether or not WMIC is installed.

**Role-aware counters** are collected automatically when the matching role is installed on the host (missing counter objects are silently skipped by Telegraf):

- **Active Directory Domain Services** (NTDS) — LDAP throughput and bind rates, DRA replication traffic, DS directory reads/writes, authentication bind rates
- **DNS Server** — query rates by protocol, recursive query metrics, dynamic update activity, zone transfer events, caching memory
- **DHCP Server** — packet and message-type rates (Discovers/Offers/Requests/Acks/Nacks), queue lengths, avg ms per packet
- **SQL Server** (MSSQLSERVER) — General Statistics, SQL Statistics, Buffer Manager, Memory Manager, Locks, Databases, Wait Statistics
- **IIS** (W3SVC) — Web Service connection and request rates, Web Service Cache hits/misses, App Pool WAS state, W3SVC_W3WP worker metrics
- **Hyper-V** (vmms) — Hypervisor logical processors, VM health summary, dynamic memory pressure, virtual storage I/O, virtual network throughput

### Linux

Collected via the standard cross-platform Telegraf inputs:

| Input | Metrics |
|-------|---------|
| `inputs.cpu` | Per-core and total CPU utilization (`percpu = true`, `totalcpu = true`) |
| `inputs.mem` | Total, used, available, buffers, cached memory |
| `inputs.swap` | Swap total / used / free |
| `inputs.disk` | Per-mount usage %, total/used/free, inodes (tmpfs / devtmpfs / overlay filesystems ignored) |
| `inputs.diskio` | Per-device IOPS, read/write bytes, io_time |
| `inputs.net` | Per-interface bytes/packets in/out, errors, drops |
| `inputs.system` | Hostname, uptime, 1/5/15-minute load averages, logged-in users |
| `inputs.processes` | Total processes by state (running, sleeping, zombie, etc.) |
| `inputs.kernel` | Context switches, interrupts, forks |
| `inputs.linux_sysctl_fs` | `file-nr`, `inode-nr` from `/proc/sys/fs` |
| `inputs.systemd_units` | Active / inactive / failed state of all systemd service units |

All metrics are tagged with `node_id`, `hostname`, `vendor`, `os`, and `site` so they join cleanly to the same panels used by collector-based nodes.

### Installed Applications

The agent also reports the software installed machine-wide on the host: **Programs and Features** entries on Windows, `dpkg` or `rpm` packages on Linux. Per-user installs are not collected.

- The agent checks every hour and sends the list only when it changed.
- It also sends the list on a set interval: once a day by default. Change it under **Settings → Installed applications**, with an override per site or node group. A node uses its groups' override (the shortest, when it is in several), else its site's, else the setting.
- The list shows on the node's **Applications** tab. **Scan now** there asks the agent to collect it at once; that needs permission to edit the node. Anyone who can view the node can see the list.
- The tab says when the agent is too old to report, has not reported yet, or could not read the list.

### Agent Metrics Not Received

If the agent keeps checking in but none of its metrics reaches the server for 3 minutes (for example its Telegraf service stopped), the built-in **Agent Metrics Not Received** alert fires, and the node shows Warning (Degraded); after 10 minutes it is critical. It resolves when metrics arrive again. A maintenance window on the node suppresses it. It notifies nobody until you attach an escalation team to it under alert definitions.

The Linux agent reports a missing Telegraf, or one that fails to start, once, as metrics collection unavailable. It starts Telegraf as soon as one is installed, without an agent restart.

---

## Network Requirements

The agent is strictly push-only — it establishes outbound connections to the Stratora server and never listens for inbound traffic.

| Direction | Protocol | Port | Purpose |
|-----------|----------|------|---------|
| Agent → Stratora server | HTTPS | 443 | Enrollment, heartbeat, config pull, metric ingest |
| Inbound to agent host | — | — | **None required.** The agent does not listen on any port. |

**DNS:** The agent must be able to resolve the Stratora server FQDN configured in `server_url`. If DNS is unavailable, use a literal IP address.

**TLS:** HTTPS is mandatory, and both the Windows and the Linux agent always verify the server's certificate; this can't be turned off. They trust the server through its server trust key, whose pin is part of the enrollment token (`enroll_<secret>.sha256:<pin>`), so a self-signed server certificate works from the first connection. Copy the whole token. The Linux agent ignores an `insecure_skip_verify` setting from earlier versions, with a warning. See [SSL / TLS Certificates](../administration/ssl-tls-certificates.md#how-collectors-and-agents-trust-the-server).

**HTTP/HTTPS proxy:** The current agent HTTP client is configured with an explicit `http.Transport` that does **not** honor `HTTP_PROXY` / `HTTPS_PROXY` environment variables. Deploying behind a forward proxy is not supported in this release — the agent host must have direct outbound HTTPS reachability to the Stratora server.

---

## Updating the Agent

For the full upgrade procedure and the upgrade order (server first, then every collector and agent), see [Upgrading Stratora](../administration/upgrading-stratora.md).

Agents upgrade in-place. Configuration, the enrolled component ID, and the component API key are preserved across upgrades, so **an upgraded agent does not re-enroll** and keeps its existing node record.

### Windows

Download `StratoraAgent.msi` from your upgraded server (**Collection → Agents**, or `/api/v1/downloads/agent/windows`) and run it. The command line below is the simpler way: the interactive installer asks for a server URL and an enrollment token even on an upgrade, although the upgrade keeps the agent's enrollment and does not use them. The installer removes the older version inside the same installation and only then installs the new files. If the upgrade fails or is cancelled, Windows Installer puts the older version back. The `stratora-agent-telegraf` service is stopped and restarted as part of the upgrade, so there is a brief gap in that host's metrics.

```cmd
msiexec /i StratoraAgent.msi /qn
```

The upgrade keeps the agent's `config.json` and its install folder, including a custom one.

### Linux

Download the new package from your upgraded server and install it directly over the old one:

```bash
# Debian / Ubuntu
curl -sko /tmp/stratora-agent.deb https://stratora.halden.example/api/v1/downloads/agent/linux-deb
sudo dpkg -i /tmp/stratora-agent.deb

# RHEL / Rocky / Alma
curl -sko /tmp/stratora-agent.rpm https://stratora.halden.example/api/v1/downloads/agent/linux-rpm
sudo rpm -U /tmp/stratora-agent.rpm
```

The packages keep `/etc/stratora/agent.json` in place and restart the agent on the new version by themselves. The `.deb` also starts an enrolled agent that an older package stopped during the upgrade, and leaves a stopped agent off when it is masked, or when you disabled it before an upgrade from 2.5.3 or later (an upgrade from 2.5.1 or 2.5.2 enables the service again). The `.rpm` restarts a running agent and enables the service. See [Upgrading Stratora](../administration/upgrading-stratora.md#linux-agent-debian--ubuntu-deb) for the details.

### After upgrade

Verify the new version on the node detail page — the agent reports its version and build time on every heartbeat, so the updated value appears within ~10 seconds.

---

## Agent vs. Collector

| | Agent | Collector |
|---|-------|-----------|
| **Installed on** | Each monitored endpoint | One per remote site/network segment |
| **Collects from** | The local host only | All assigned nodes via SNMP/ICMP |
| **Direction** | Push (agent → server) | Pull (collector polls devices) |
| **Use case** | Windows/Linux servers | Network switches, routers, firewalls, NAS, UPS |
| **Metrics** | OS-level (CPU, memory, disk, services) | Protocol-dependent (SNMP OIDs, ping, HTTP) |

Most environments use both: agents on servers, collectors for network infrastructure.

---

## Hostname Resolution

The Stratora Linux agent reports the fully qualified domain name (FQDN) of the host when possible, rather than the short hostname.

On each heartbeat, the agent:
1. Reads the OS hostname via `gethostname(2)`
2. Performs a forward DNS lookup to resolve the hostname to an IP address (preferring IPv4)
3. Performs a reverse DNS lookup on that IP to retrieve the FQDN
4. Reports the FQDN if one is found; falls back to the short hostname if DNS is not configured or no PTR record exists

For FQDN reporting to work, your DNS server must have:
- An **A record** mapping the hostname to its IP address
- A **PTR record** mapping the IP address back to the FQDN

Nodes without PTR records will continue to report their short hostname until a PTR record is added. The hostname updates automatically on the next heartbeat — no agent restart or redeployment required.

---

## API Key Rotation

An administrator can rotate an agent's API key in **Collection → Enrollment → Registered Components** with **Rotate API Key**. The agent keeps working: it fetches its new key at its next heartbeat, saves it and confirms it.

- The component shows **Key rotation pending** until the agent confirms, then **Key rotated** for a day. After the confirm, the old key no longer works.
- Each key is used once. A reuse of the old key after the rotation revokes the agent, and so does a rotation not confirmed within 15 minutes of the agent fetching its key.
- A pending rotation can be cancelled. If the agent has already fetched its new key, cancelling revokes it and it must be re-enrolled.
- Agents need 2.6.0 or later. An older agent keeps its current key, and the rotation stays pending until you upgrade the agent or cancel the rotation.

Rotation is routine hygiene. **If a key may have leaked, revoke the agent and re-enroll it.**

Collector keys are rotated as before: the current key stops working and the collector must be reconfigured.

### Windows tray status

When the server refuses the agent's key, the Windows tray says why, for example **Stopped: API key revoked, re-enroll**, instead of "Disconnected". The message stays until the agent is re-enrolled.

### Refused enrollment

If an agent is installed with an ordinary token on a host that is already enrolled, the server refuses it. The Windows and Linux agents log the refusal and what to do, keep running and ask again every 5 minutes with the same token, which is not used up. They enroll by themselves once an administrator fixes it in Stratora, or right away after a re-enroll with a token that allows replacing the existing agent. An invalid, expired or used-up token still stops the agent.

---

## Hostname and Display Name

For agent-monitored nodes, the hostname and display name are set by the agent and reflect the server's actual identity. These fields are read-only in the Stratora UI.

To change how a node appears, update the hostname on the server itself (`hostnamectl set-hostname`) or update the PTR record in DNS. Stratora will reflect the change within 10 seconds (one heartbeat cycle).

---

## Server Renames and Agent Re-enrollment

When a monitored server is renamed, the Stratora agent continues reporting under the original node record using its stored node ID. Routine hostname changes are reflected automatically via the agent's heartbeat — no action is required in this case.

Re-enrollment on the **same hostname** is also clean: the existing node and component records are updated in place and a new API key is issued (see [Enrollment → Re-Enrollment](./enrollment.md#re-enrollment)). You can reimage a server and reinstall the agent without creating a duplicate, with an enrollment token created with **Allow replacing an existing component**; an ordinary token is refused for a hostname that is already enrolled.

The **only** scenario that produces a duplicate node entry is when the agent configuration is wiped **and** the host's hostname has changed between the original enrollment and the re-enrollment (for example, an OS reinstall on a renamed server). In that case, Stratora has no way to correlate the new hostname with the old node, so it creates a fresh node under the new hostname.

**To resolve this:**

1. Uninstall the Stratora agent from the server
2. In Stratora, navigate to **Infrastructure → Nodes** and delete the old node entry
3. Redeploy the agent — it will register cleanly under the new hostname

:::note
This limitation applies only when the agent is fully reinstalled on a server whose hostname has changed since the original enrollment. Normal hostname changes on a running agent are handled automatically.
:::

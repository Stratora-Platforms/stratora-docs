---
title: Getting Started
sidebar_label: Getting Started
sidebar_position: 20
---

# Getting Started with Stratora

This guide walks you through installing Stratora and setting up monitoring for your infrastructure. The built-in Setup Wizard handles most of the configuration automatically — you'll go from installation to live dashboards in under 10 minutes.

Already running Stratora? See [Upgrading Stratora](/docs/administration/upgrading-stratora) for the in-place upgrade procedure.

## Prerequisites

Before installing, you'll need:

- **Windows Server** with 4 CPU cores, 16 GB RAM, and 200 GB of disk. Windows Server 2016, 2019, 2022 and 2025 (64-bit) are supported. This release was tested on Windows Server 2022.
- **Outbound HTTPS** from each monitored host to this server
- **SNMP credentials** for any network devices you plan to monitor
- **Local administrator** privileges to run the installer

Need network port specifics, host firewall rules, or device-side SNMP configuration? See the full [Prerequisites](/docs/prerequisites/overview). For every installer option, the install folder rules, repair and uninstall, see [Install the Stratora Server](/docs/installation/server).

## Installation

### 1. Download and Install

Download the latest Stratora MSI installer from the latest release here: https://github.com/Stratora-Platforms/stratora-releases/releases. The release page lists a single `Stratora-Server-X.Y.Z.msi` asset — the Agent and Collector installers are bundled inside this Server MSI and do not need to be downloaded separately. Run the installer on your designated monitoring server:

```
msiexec /i Stratora-Server-X.Y.Z.msi /qn
```

Replace `X.Y.Z` with the version you downloaded. Add `INSTALLFOLDER="D:\Stratora"` to install somewhere other than the default `C:\Program Files\Stratora`; the installer refuses some folders, listed in [Install the Stratora Server](/docs/installation/server#choose-the-install-folder). The installer configures all required Stratora services automatically.

### 2. Verify Services

![Verify Services](/img/getting-started/services.png)

After installation, confirm all Stratora services are running. The collector and agent services appear a minute or two after the installer finishes, because the server installs its own collector and agent in the background:

- **Stratora Backend API** — core API and web interface
- **Stratora VictoriaMetrics** — time-series storage
- **Stratora Collector** — SNMP polling and metrics relay
- **Stratora Collector Telegraf** — polls SNMP/ICMP/HTTP targets
- **Stratora Web Server** — NGINX reverse proxy serving the UI
- **Stratora PostgreSQL Database** — database server
- **Stratora Agent Telegraf** — local system metrics (on the Stratora server itself)
- **Stratora Monitoring Agent** — collects system metrics and reports to Stratora

### 3. Access the Web Interface

Stratora has no default password. When the backend first starts, it creates a one-time password for the `admin` account in `data\initial-admin-password.txt` in the install folder, readable only by administrators. On the server, read it from PowerShell opened with **Run as administrator**:

```powershell
Get-Content "C:\Program Files\Stratora\data\initial-admin-password.txt"
```

Then open a browser at `https://your-server-hostname` and sign in as `admin` with that password. You are asked to set your own password straight away, and the file is then deleted.

## Setup Wizard

> **In the next few minutes, you will:**
> - Discover devices across your network automatically
> - Have dashboards, topology maps, and health scoring generated instantly
> - See alerts on the Alerts page as soon as built-in alert rules fire
> - Go from zero to full infrastructure visibility — without manual configuration

On a fresh install, the Setup Wizard opens by itself once, right after you set your password. It guides you through 10 steps — most of which Stratora completes automatically on your behalf. By the end, your network is discovered, devices are imported with templates pre-assigned, dashboards are live, and the built-in alert rules are evaluating. Notifications (email, Teams, Slack, SMS or voice) start once you assign an escalation team to each alert you want them for; see [After Setup](#turn-on-notifications).

The wizard is re-runnable and additive. You can close it at any time (your progress is saved), and relaunch it from the Home page. On an upgraded server it never opens by itself; use the banner on Home to start or continue it. Running it again won't duplicate existing configuration — it detects what's already set up and lets you add more.

### Step 1: Welcome

![Setup Wizard — Step 1: Welcome](/img/wizard/SCR-20260412-nizg.png)

The welcome screen outlines what the wizard will configure. Click **Get Started** to begin.

### Step 2: License

![Setup Wizard — Step 2: License](/img/wizard/SCR-20260412-njcc.png)

Stratora runs in Community edition by default, which supports up to 100 monitored devices. If you have a Pro or Enterprise license, upload it here to unlock your licensed device limit and features:

1. Click **Upload License**
2. Select your `.lic` file
3. The edition and device limit update immediately

The device headroom bar shows how many of your licensed slots are in use. Node limits are enforced only on actively monitored devices — discovered but unimported devices don't count.

### Step 3: Server (FQDN & Certificate)

![Setup Wizard — Step 3: Server](/img/wizard/SCR-20260412-njfd.png)

Enter the **Server Address**: the FQDN your users will use to reach Stratora, for example `monitor.halden.example`. It should match a DNS record pointing to this server. Stratora checks the name as you type and says whether it resolves to this server. The check is advice: if the name doesn't resolve, or resolves to another address, you can still continue.

This address is the one Stratora uses everywhere: links in email, Slack and Teams notifications, and Twilio SMS replies. If you use Twilio SMS replies, update the webhook URL in the Twilio console after you change it.

**Certificate options:**
- **DNS-01** *(selected by default)* — Automated Let's Encrypt certificate via DNS verification. Works behind a firewall. Select your DNS provider, enter its credentials and your Let's Encrypt email, then click **Issue Certificate**. See [SSL/TLS Certificates](/docs/administration/ssl-tls-certificates) for the providers.
- **HTTP-01** — Let's Encrypt via HTTP challenge on port 80. Requires port 80 to be reachable from the internet.
- **Self-Signed** — Keeps the self-signed certificate created at install, and adds the server address to it. Browsers still warn, because it is not from a trusted certificate authority. You can move to a trusted certificate later on the SSL/TLS Certificates page.

If issuing a Let's Encrypt certificate fails, **Use self-signed and continue** lets you finish the wizard and try again later.

### Step 4: Sites

![Setup Wizard — Step 4: Sites](/img/wizard/SCR-20260412-njhh.png)

Sites represent your physical locations — data centers, branch offices, factory floors, or client environments. Every monitored device belongs to a site.

1. Enter a **Site Name** (e.g., "US-NYC-01", "DE-FRA-01")
2. Add a **location**: look up the address, click the map or enter coordinates. Or tick **Don't show on maps** for a site that should not appear on world maps.
3. Click **Add** to create the site
4. Create at least one site to continue (you can add more later)

Sites created here automatically get dashboards, topology maps, and health scoring. No manual dashboard setup required.

### Step 5: Credentials

![Setup Wizard — Step 5: Credentials](/img/wizard/SCR-20260412-njmm.png)

Provide your SNMP credentials so Stratora can automatically identify, fingerprint, and classify every device on your network. These are stored in an encrypted credential vault.

**For SNMP v2c:**
- Enter the community string (e.g., `public` for read-only)

**For SNMP v3:**
- Enter the username, security level, and authentication/privacy protocols and passwords

You can add multiple credentials — during discovery, Stratora tries each credential sequentially per device and uses the first one that succeeds.

This step is skippable if you plan to monitor agent-based devices only.

### Step 6: Agents

![Setup Wizard — Step 6: Agents (Windows)](/img/getting-started/setup-wizard-step-6-agents-windows.png)

Deploy Stratora agents to Windows and Linux servers for deep OS-level monitoring (CPU, memory, disk, services, processes).

1. Click **Generate Enrollment Token** to create an enrollment token (or **Reveal** / **New** when one exists). Only users who can manage enrollment tokens, that is administrators, see these buttons; others are asked to get a token from an administrator
2. Optionally select a **Site** to auto-assign enrolled agents
3. Follow the on-screen instructions — the wizard generates the install commands for you and provides direct download links for the installer packages
4. Deploy to your servers using the provided commands, or distribute the installers via GPO, SCCM, Intune, Ansible, or any other deployment tool

**Linux tab:**

![Setup Wizard — Step 6: Agents (Linux)](/img/getting-started/setup-wizard-step-6-agents-linux.png)

**Agents enroll automatically.** Each new agent's node then waits for approval under **Infrastructure → Nodes**, and its metrics appear within about a minute of the approval. Copy each enrollment token whole, including the part after `.sha256:`. This step is skippable — you can deploy agents later. Full steps: [Windows Agent](/docs/installation/windows-agent) and [Linux Agent](/docs/installation/linux-agent).

### Step 7: Network (IPAM Subnets)

![Setup Wizard — Step 7: Network](/img/wizard/SCR-20260412-nkhs.png)

Define the IP ranges to scan. Stratora will do the rest — scanning every address, identifying live hosts, and classifying devices automatically. These are used for discovery scanning and IPAM tracking.

1. Enter a **CIDR** (e.g., `10.41.10.0/24`)
2. Assign a **Site**
3. Optionally add a **Name / Description**, **Gateway**, and **VLAN ID**
4. Click **Add Subnet**

Add all subnets you want to scan. The discovery step will use these as scan targets.

This step is skippable if you only plan to monitor agent-based devices.

### Step 8: Discovery

![Setup Wizard — Step 8: Discovery](/img/wizard/SCR-20260412-nkjl.png)

This is where Stratora scans your network and finds devices automatically.

**Configure:** Your subnets from Step 7 are pre-selected, and so are the SNMP credentials set as the default for scans. Adjust if needed, then click **Start Scan**. Stratora handles everything from here. Without SNMP credentials, devices are discovered by ping and open ports only.

The scan runs on the server's own collector (see [Discovery](/docs/collection/discovery)).

**Scan:** Stratora scans all IP addresses in your selected subnets using ICMP ping, TCP port probing, and SNMP queries. Devices appear in the results table as they're discovered. Within under a minute, discovered devices begin appearing in real time as the scan progresses. The scan typically takes 5–10 minutes for a few /24 subnets.

Each discovered device is classified automatically:
- **High confidence** — SNMP-responding devices with full identification (firewalls, switches, APs, NAS, servers)
- **Medium confidence** — Devices with a hostname or open ports but no SNMP
- **Low confidence** — ICMP-only responses (often proxy ARP phantoms from firewalls)

**After the scan completes:**

![Setup Wizard — Step 8: Discovery (Import)](/img/wizard/SCR-20260412-nlpb.png)

**Import:** Review the results. Devices are pre-selected based on confidence level. Click **Import Devices to Monitoring** to add them. Imported devices are immediately assigned monitoring templates, dashboards, and default alert rules based on their device type — no manual configuration required.

- **Hypervisors.** Proxmox VE and VMware vCenter are monitored over their API. Select or create the API credential for each one and validate it before you import.
- **Windows and Linux servers** found by the scan need the Stratora Agent; the step says how many and points you to the Agents step.
- **The Stratora server's own address** is marked and cannot be imported as a device: the server already monitors itself through its own agent.

This step is skippable if you prefer to add devices manually.

### Step 9: Alerts & Escalation

![Setup Wizard — Step 9: Alerts & Contacts](/img/wizard/SCR-20260412-nlsa.png)

Start by adding your notification contacts — the people who should receive alerts when something goes wrong. Enter a **Name**, **Email**, and optionally a **Phone** number (in international format) for each contact; the phone number is used for SMS and voice calls. You can add contacts individually with **Add Contact**, use a **Template**, or bulk-import via **Import CSV**.

Once your contacts are added, click **Continue to Escalation Team** to open the escalation team builder:

**Team Details:** Name your team (e.g., "Network Operations", "IT On-Call").

**Schedule:** Choose how the team operates:
- **Always Active** — Notifications fire 24/7 to configured channels
- **Time-Based** — Notifications only during specified hours and days
- **On-Call Rotation** — Notifications route to whoever is currently on-call. Define your rotation roster (team members in order), rotation period (e.g., 7 days), and handoff time.

**Notification Steps:** Configure escalation tiers:
- **Step 1 (Immediate):** Notify via email, SMS, voice call, Slack, Teams, or webhook. A channel can go to the contacts you select alone; you don't need to type extra addresses. A contact without that channel's destination (for example no phone number for SMS) is skipped
- **Step 2 (after delay):** Escalate to additional contacts if unacknowledged
- Add as many steps as needed

For rotation teams, escalation steps can target rotation positions:
- **On-Call #1** is whoever is currently on-call right now.
- **On-Call #2** is whoever is next in line after the rotation handoff.

These targets are evaluated at alert time, so the same step always notifies the right person as the rotation cycles. See [Escalation Teams → On-Call Rotation](./alerting/escalation-teams.md#on-call-rotation) for details.

**Settings:** Configure repeat cycle behavior for unacknowledged alerts.

**Review:** Confirm the configuration and create the team.

This step is skippable — you can configure escalation teams later from **Alerting → Escalation Teams**.

This step creates the team but does not assign it to any alert. The built-in alert rules are enabled and show on the **Alerts** page when they fire, but nobody is notified until an escalation team is assigned to them (see [Turn on notifications](#turn-on-notifications)).

### Step 10: Summary

![Setup Wizard — Step 10: Summary](/img/wizard/SCR-20260412-nluq.png)

The summary shows your configured environment at a glance: sites, credentials, subnets, monitored devices, and alert rules. If you skipped any steps, it lists them with links to the pages where you can finish them at any time.

**Root devices.** For each site the wizard created, the summary offers **Configure Root Devices**. Root devices are the firewalls, routers and WAN gateways that Stratora uses to tell whether a site is reachable. With them set, a site-wide outage raises one **Site Unreachable** alert instead of one alert per device. A site needs at least 2 devices first; until then the summary says **Add devices first (at least 2)**. You can also set root devices later in the site's Edit dialog. Site Unreachable is on for new installs and, like every alert, notifies only once an escalation team is assigned to it.

Click **Go to Dashboard** — your infrastructure is now live.

## After Setup

At this point, your infrastructure is live. Stratora has discovered your devices, generated site dashboards and topology maps, assigned monitoring templates, and enabled the built-in alert rules — all automatically. No manual dashboards, alert rules, or templates were required to reach this point. What follows is a brief orientation to what you now have.

### Turn on notifications

The built-in alert rules are enabled, and their alerts appear on the **Alerts** page, but no one is notified yet. To get notifications, open **Alerting → Alert Configurations** and assign an [escalation team](./alerting/escalation-teams.md) to each alert you want notifications for. See [Escalation Team Assignment](./alerting/alert-configurations.md#escalation-team-assignment).

### Home Dashboard

Your [Home page](/docs/monitoring/home) now shows your environment at a glance: the health score and a world map of your sites, infrastructure counters, a **Needs Attention** card with active alerts and recommended actions, node status, sites, and the resources over their alert thresholds.

### Site Dashboards

Each site gets an auto-seeded dashboard with panels for node health, service status, and network topology. Navigate to a site to see its dedicated view.

### Adding More Devices

As your environment grows:

- **Re-run the wizard** from the Home page to add more sites, subnets, or credentials
- **Run discovery scans** from **Collection → Discovery Jobs** for ad-hoc network scanning
- **Schedule recurring scans** from **Infrastructure → IPAM** to automatically detect new devices
- **Deploy agents** to additional servers using an enrollment token from **Collection → Enrollment**
- **Deploy remote collectors** for networks the server can't reach — see [Remote Collector](/docs/installation/remote-collector)
- **Onboard hypervisors** (VMware vSphere/vCenter, Proxmox VE, Hyper-V) via the guided add-paths — see [Virtualization](/docs/collection/virtualization)

### Monitoring Configuration

Stratora auto-assigns monitoring templates based on device type. To customize:

- **Dashboard templates** — Edit auto-created dashboards or build custom ones
- **Alert rules** — Modify default thresholds in **Alerting → Alert Configurations**
- **Escalation policies** — Add teams, adjust delays, and configure on-call schedules in **Alerting → Escalation Teams**

## Manual Setup (Without Wizard)

If you prefer to configure everything manually or skipped the wizard:

1. **Create sites** in **Infrastructure → Sites**
2. **Add SNMP credentials** in **Collection → Credentials**
3. **Define subnets** in **Infrastructure → IPAM**
4. **Run a discovery scan** in **Collection → Discovery Jobs** — select subnets and credentials, start the scan, then import discovered devices
5. **Deploy agents** using enrollment tokens from **Collection → Enrollment** (install commands are also available from **Collection → Agents**)
6. **Create escalation teams** in **Alerting → Escalation Teams**
7. **Configure alert rules** in **Alerting → Alert Configurations**, and assign an escalation team to each alert you want notifications for

All of these capabilities are the same ones the wizard orchestrates — the wizard just sequences them for a streamlined first-run experience.

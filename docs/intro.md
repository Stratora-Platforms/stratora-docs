---
title: Introduction
sidebar_label: Introduction
sidebar_position: 10
---

# Introduction

## What Stratora is

Stratora is an on-premises infrastructure monitoring platform built for the operators who keep IT and OT environments running — with built-in alerting, escalation, and visualization. We built Stratora because we lived through the pain of fragmented monitoring stacks, noisy alerts, and dashboards that look impressive but answer nothing when things break. We focus on clarity over clutter, signal over noise, and speed over complexity. Built for the person on call at 2AM — not the person presenting dashboards in a meeting.

## What it's for

Modern infrastructure moves fast — faster than legacy tools were ever designed to handle. Metrics, alerts, topology, and inventory shouldn't live in silos, and neither should the teams responsible for uptime. The result, today, is a stack of partial tools held together by tribal knowledge: a thing that polls switches, another thing that watches servers, a separate alerting layer that's never quite tuned, and dashboards that need a specialist to build and a meeting to interpret.

Stratora is for the operators carrying that weight — network teams, systems teams, and the MSPs who carry both for their customers. It's at home in IT environments and segmented OT zones alike, including manufacturing networks where the people responsible for uptime can't accept a cloud-only monitoring tool that needs constant internet reachability. One platform, one place to see what's happening, understand why it's happening, and act before users ever notice.

Stratora deploys on-premises. It scales from a single environment to a fleet of segmented sites without forcing you to redesign your network or hand your data to a vendor cloud.

## How it works

Stratora is built around three components: a central **Server** that hosts the UI, the alerting engine, the time-series store, and the metadata database; lightweight **Agents** that push system metrics from each monitored Windows or Linux host over HTTPS; and **Collectors** that poll network devices and forward results to the Server. Collectors can run alongside the Server or be deployed remotely into segmented IT and OT zones. Your monitoring data stays on your network: agents and collectors report only to your own Server, and nothing is sent to a vendor cloud. The Server connects out only for the features that need it, such as the notification channels you set up, world map tiles and the check for new Stratora releases. For a deeper look at how the pieces fit together — including ports, protocols, and authentication — see [Architecture](/docs/architecture).

The Server and the Remote Collector run on Windows Server 2016, 2019, 2022 and 2025 (64-bit). The Remote Collector and the Windows Agent also run on 64-bit Windows 10 and 11. This release was tested on Windows Server 2022. Step-by-step guides: [Stratora Server](/docs/installation/server), [Remote Collector](/docs/installation/remote-collector), [Windows Agent](/docs/installation/windows-agent) and [Linux Agent](/docs/installation/linux-agent).

## What ships today

Stratora is operational on day one. It unifies collection, visualization, alerting, on-call coordination, integrations, infrastructure inventory, and access control into a single platform — eliminating the need to assemble separate tools. From detection to escalation to resolution, Stratora handles the full lifecycle of infrastructure operations in one system.

### Monitoring and collection

What Stratora watches and how it gets the data.

- Multi-protocol coverage: SNMP (v2c and v3), ICMP, the Stratora Agent for Windows and Linux, the vSphere API for VMware vCenter and ESXi, and the Proxmox VE API
- Auto-discovery: scan your network by ICMP, TCP, and SNMP; fingerprint devices by sysObjectID against the [template library](/docs/prerequisites/snmp-devices); bulk-import the results — see [Discovery](/docs/collection/discovery). Scans run on a collector: the server's own collector, or the collector at the site being scanned, so subnets that only a remote collector can reach can be scanned too
- Built-in device templates for major switch, firewall, access-point, NAS, and virtualization vendors, plus generic templates for ping, HTTP/HTTPS endpoints, and WAN circuits. [Supported Devices](/docs/supported-devices) shows how each device is recognized and its [validation level](/docs/supported-devices#validation-levels): **Real-world validated** (tested on a real device), **Simulated** (tested against a recorded SNMP dataset, no physical device) or **Code only** (built from the vendor's MIB documentation and covered by automated tests, not checked against a real device or a recording of one)
- **Power and environment** templates for UPSs (RFC 1628 UPS-MIB, APC Smart-UPS, Eaton UPS), rack PDUs (APC Rack PDU, Eaton ePDU, Raritan PX, ServerTech Sentry4) and environmental sensors (ENTITY-SENSOR-MIB, APC NetBotz 750/755, Vertiv Geist Watchdog), with built-in alerts for UPS on battery, low battery, low runtime and overload, PDU overload, and temperature and humidity out of range. They are **Code only**: built from the vendor and standard MIBs and tested against simulated devices built from those MIBs, not on real hardware — see [Power and environment templates](/docs/monitoring/facility-maps#power-and-environment-templates)
- **Virtualization monitoring** across VMware vSphere/vCenter, Proxmox VE, and Microsoft Hyper-V — hypervisors are detected and onboarded through the guided add-paths (setup wizard, IPAM subnet scan, or network discovery, each binding a stored credential), and every platform gets an auto-generated dashboard of hosts, VMs with run-state, datastores, and capacity — see [Virtualization](/docs/collection/virtualization)
- Lightweight [Agents](/docs/collection/agents) for Windows (Windows Server 2016, 2019, 2022 and 2025, and Windows 10 and 11, 64-bit; this release was tested on Windows Server 2022) and Linux (`.deb` for Debian and Ubuntu, `.rpm` for RHEL-family distributions; this release was tested on Rocky Linux 8, Debian 12 and Ubuntu 24.04 LTS), with token enrollment and admin approval of each new node
- [Remote Collectors](/docs/collection/collectors) wait for an administrator's [approval](/docs/collection/collectors#approving-a-remote-collector) before they receive configuration or send data. Each site runs on one collector or on an **HA pair** of two remote collectors. When a site's collector stops reporting, its nodes [fail over](/docs/infrastructure/sites#collector-failover) to the pair's standby collector, or to the server's collector, and move back when it returns. A site the server cannot reach, such as a segmented or OT network, can stay on its own collector instead
- A centralized [credentials vault](/docs/collection/credentials) for SNMP, SSH, WMI, vSphere, Proxmox VE, and S3/Azure credentials — AES-256-GCM at rest, with key-rotation support

### Visualization and dashboards

Stratora generates the visualizations you need without forcing you to build them from scratch — and keeps them current as your infrastructure changes.

- The [Home dashboard](/docs/monitoring/home) — your daily-driver overview, with the platform's health score and a world map of your sites, a Needs Attention card that triages active alerts, recommended next actions, per-site breakdowns, and the resources currently over their alert thresholds.
- Every node has its own page with tabs for its overview, performance charts, alerts, timeline and inventory, and, where they apply, services, installed applications and topology relations.
- Per-node and per-site [dashboards](/docs/monitoring/dashboards) are generated automatically from the templates assigned to each device. No dashboard building required, and they stay in sync as nodes are added, removed, or change state.
- [Network topology maps](/docs/monitoring/maps) start with an auto-populated layout — every node already placed on the canvas, sorted into dynamic zones by type (network switches, access points, Windows servers, Linux servers, and so on). You can drill into any node directly from the map, watch status update in real time, and customize the layout with real connections labeled by the monitored interface. Your customizations persist; the underlying zone and status data keeps updating beneath them.
- [Rack diagrams](/docs/monitoring/racks) show your devices in their physical U-slot positions, with health-state coloring per slot. You place each device once; when you delete a device from Stratora, it drops off the diagram automatically rather than lingering as a ghost entry.
- A world map view shows your sites geographically, color-coded by site health. Sites you've defined appear on the map automatically once they have coordinates set; sites you remove disappear from the map without leaving stale markers.
- [Facility maps](/docs/monitoring/facility-maps) put your own floor plans on each site's [Facility tab](/docs/infrastructure/sites#facility-tab). Upload a plan for each floor, add buildings, floors and spaces (rooms, network closets, MDFs, IDFs, server rooms and areas), place nodes, racks and spaces on it, and see their live status, refreshed every 30 seconds. Select a marker for a side panel with its status, alerts, power and environment readings, and events. Viewers see plans read-only, and a plan can also be a read-only dashboard panel.
- The [Maps page](/docs/monitoring/maps#the-maps-page) lists network, world and facility maps under **All**, **Network**, **World** and **Facility** tabs, with search, a site filter and sorting. **New Map → Facility Map** asks for a site and opens its floor plan upload — see [Facility maps on the Maps page](/docs/monitoring/facility-maps#facility-maps-on-the-maps-page).
- [Search](/docs/monitoring/search) in the top bar (**Ctrl+K**) finds nodes, sites, maps, facility maps, buildings, floors and spaces, dashboards, alerts, IPAM records, people and settings from any page. Each user sees only results for pages they may open, and results show names and labels only.

### Incident response and on-call orchestration

Alerting that ships ready to use. No empty rule engine to populate before the first alert fires: built-in alerts are enabled from the start and show on the Alerts page. Notifications start once you assign an [escalation team](/docs/alerting/escalation-teams) to each alert.

- A tested library of [built-in alerts](/docs/alerting/alert-configurations) — reachability, CPU, memory, disk, interface errors, certificate expiry, agent heartbeat lost, collector offline — plus custom alert definitions when you need them. Each alert evaluates on the devices that supply its metric; see [device coverage](/docs/prerequisites/snmp-devices#what-the-built-in-alerts-cover) for which families that is
- **Site Unreachable**: a whole-site outage sends one notification instead of one per device. Mark each site's root devices (its firewall, router or WAN switch) to tell a site outage from a single device failing
- The **Incident Timeline** under Alerting puts alerts, node status, monitoring gaps, events and configuration changes on one time axis, for one site or all of them
- **Reset** closes an alert by hand, with an optional comment. Stratora checks the condition again at once and raises a new alert if the problem is still there
- [Escalation teams](/docs/alerting/escalation-teams) with three schedule types: Always Active for 24/7 coverage, Time-Based for active-hours rotations, and On-Call Rotation that cycles through team members on a configured cadence
- Per-rotation-member [contact channels](/docs/alerting/contacts) — each on-call engineer carries their own email, SMS, Slack webhook, and Teams webhook details. Escalation channels can dynamically target "current on-call" instead of static recipients
- Scheduled and recurring [maintenance windows](/docs/alerting/maintenance) that suppress alerts during planned changes
- [Alert response-time tracking](/docs/alerting/alert-response-times) — measure how long alerts take to acknowledge and resolve per team, per node, per alert definition

### Communication channels

How alerts reach the people who need to know.

- Email via SMTP
- SMS via Twilio (works in bidirectional mode, polling mode for networks that accept no inbound connections from the internet, or outbound-only mode)
- Voice call via Twilio — the alert is read aloud over the phone with text-to-speech
- Microsoft Teams via incoming webhooks, delivered as Adaptive Card v1.4 messages
- Slack via incoming webhooks, delivered as Block Kit messages
- Generic webhooks for any other system that accepts an inbound JSON POST

See [External notifications](/docs/integrations/external-notifications) for setup of each channel.

Email, Microsoft Teams, and Slack notifications link directly to the alert in Stratora — your on-call engineers land on the right context with one click and can acknowledge or escalate from there. SMS notifications use a short reply syntax that authorizes the action via the inbound webhook, so engineers can ack from their phone without opening the UI.

### Infrastructure and inventory

Stratora knows the shape of your infrastructure, not just its metrics.

- [Sites](/docs/infrastructure/sites) — physical-location construct that groups your nodes; every monitored device belongs to a site
- [IPAM](/docs/infrastructure/ipam) — subnet inventory, IP address tracking, DHCP scope visibility, supernet planning
- [Node groups](/docs/infrastructure/node-groups) — logical groupings that span sites, used to scope alerts, dashboards, and reports

**Define your subnets once.** Stratora's IPAM is the source of truth for site assignment across the platform. Devices discovered on a subnet inherit the right site automatically. Agents enrolling from a host on that subnet are placed in the right site without manual intervention. Topology maps and reports pick up the same assignments. Tell Stratora once where your subnets live; it propagates everywhere.

### Reporting and audit

Operational reporting built into the platform — no separate analytics layer.

- Six built-in PDF [reports](/docs/monitoring/reports/overview): Site Health, Availability and SLA, Top Offenders, Disk Capacity, SSL Certificates, and Alert Intelligence
- A [monthly service report](/docs/monitoring/reports/site-health-report#monthly-service-report) and [executive summary pages](/docs/monitoring/reports/executive-reports) written for readers outside IT, with your customer's name and logo
- Every availability figure shows its [coverage](/docs/monitoring/reports/metrics-reference#coverage): how much of the period Stratora could actually see
- On-demand or scheduled delivery
- [Audit logs](/docs/administration/audit-logs) covering credential reveals, node lifecycle changes, alert acknowledgments, user management, and configuration changes — filterable and searchable

### Administration and access control

Operator-friendly access control with first-class identity-provider integration.

- [Role-based access control](/docs/administration/user-roles-and-permissions) with three roles: Admin (full access), Operator (manage nodes, dashboards, alerts; no credential reveal), and Viewer (read-only)
- [Local accounts](/docs/administration/users) with first-login forced password change
- [Identity providers](/docs/administration/identity-providers): LDAP / Active Directory and OIDC SSO (validated against Entra ID; works with any OIDC-compliant provider), with group-to-role mapping
- Component enrollment with token-based registration for Agents and Collectors — no shared credentials to manage. New remote collectors and new agent nodes wait for an administrator's approval
- Multi-site, multi-environment, multi-collector deployments out of the box
- [Upgrades](/docs/administration/upgrading-stratora): 2.6.0 upgrades directly from 2.5.2 and 2.5.3. After a server upgrade, the first administrator to sign in sees a [post-upgrade check page](/docs/administration/upgrading-stratora#the-post-upgrade-check-page) that confirms the new version runs, the database is up to date and collectors and agents report again. An **Out of date** badge and filter on the Collectors and Nodes pages show which clients still need upgrading

## Where Stratora is heading {#where-stratora-is-heading}

These are directions we are working toward, not commitments or dates. Each item says what ships today and what the direction is.

- **Cisco Meraki.** Today, Meraki MS switches, MR access points and MX appliances are monitored over SNMP (interfaces and reachability). Their templates are Code only: not tested on a real Meraki device (see [Supported Devices](/docs/supported-devices)). Direction: validate them on live hardware.
- **Power and environment.** Today, the UPS, PDU and environmental sensor templates ship as Code only (see [Monitoring and collection](#monitoring-and-collection)). Direction: validate them on real hardware.
- **Adding a node through a remote collector.** Today, network scans run on the server's collector or on a site's remote collector, but the credential probe when you add a single node runs only from the server's collector. Direction: run that probe from the site's collector too.
- **Alert acknowledgement from your phone.** Today, you can acknowledge or escalate an alert by replying to its SMS, in the Twilio bidirectional and polling modes (see [External Notifications](/docs/integrations/external-notifications#ack-and-escalate-via-sms-reply)). Voice calls are announcement-only. Direction: acknowledgement with a keypad press during a call.
- **Veeam Backup & Replication.** Not supported today. Direction: backup-job health in the same alerting and dashboards as the rest of your infrastructure.

We prioritize what customers ask for. If a vendor or capability matters to you and isn't on this list, tell us.

## Where to go next

- **Ready to install?** Start at [Getting Started](/docs/getting-started), then follow the [Stratora Server install guide](/docs/installation/server).
- **Upgrading from 2.5.2 or 2.5.3?** See [Upgrading Stratora](/docs/administration/upgrading-stratora).
- **Want a deeper look at how it all fits together?** See [Architecture](/docs/architecture).
- **Looking for what shipped recently?** See the [Changelog](/docs/changelog).

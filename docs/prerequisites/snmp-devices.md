---
title: SNMP Devices
sidebar_label: SNMP Devices
sidebar_position: 50
---

# SNMP Devices

Prerequisites for network devices — switches, firewalls, access points, NAS — that you'll monitor with a Stratora Collector via SNMP.

## SNMP versions supported

Stratora supports SNMPv2c and SNMPv3 for polling network devices. SNMPv1 is not used. Both v2c and v3 are first-class — choose the one that matches your environment.

- **SNMPv2c** — read-only community string
- **SNMPv3** — USM with authentication and privacy (encryption)

## What Stratora reads via SNMP

At discovery time, Stratora queries the standard system objects on each candidate device: `sysDescr`, `sysObjectID`, `sysName`, `sysLocation`, and `sysContact`. These identify the device family and let Stratora auto-classify it against a template.

At runtime, the matched template determines which MIB objects Stratora polls — typically standard MIB-II interface and system tables plus vendor-specific MIBs for that device family.

If your device restricts SNMP to a view, include the interface objects Stratora reads. Besides the interface names, status and counters, every template that polls interface status also reads:

- `ifPhysAddress` (each interface's MAC address) and `ifLastChange` (when its status last changed);
- `ifInDiscards` and `ifOutDiscards` (interface discards), on the templates that collect them.

Stratora does **not** use SNMP-SET in this release — every credential needed is read-only. Stratora also does **not** receive SNMP traps in this release; monitoring is poll-only.

## Device-side ACL configuration

On each device you intend to monitor:

- Permit SNMP queries from the Stratora Collector's IP on UDP/161. For single-server deployments where the Server polls devices directly, that's the Server's IP. For multi-collector deployments, repeat for each Collector that will reach the device.
- A read-only community (for SNMPv2c) is sufficient — Stratora never writes via SNMP.
- For SNMPv3, configure a read-only user with one of the authentication and privacy protocols Stratora supports. See [Credentials](/docs/collection/credentials) for the full protocol list.

## Server BMCs — Dell iDRAC and HPE iLO

Stratora monitors server hardware health (temperature, fan, power-supply status and redundancy, disk, memory) **out-of-band** through the server's baseboard management controller — Dell iDRAC or HPE iLO — over SNMP. Because it is out-of-band, the BMC reports even when the host operating system is down.

:::warning Poll the BMC's management IP, not the server's OS address
A BMC has its **own** IP on the management network, separate from the server's operating-system IP. Add the **iDRAC / iLO management IP** as the node — not the host's OS address. Pointing Stratora at the OS IP is the most common setup mistake: it returns no BMC data, and the template looks broken when the address is simply wrong.
:::

SNMP is **disabled by default** on both iDRAC and iLO; enable it on the BMC first:

- **Dell iDRAC** — iDRAC Settings → Connectivity → Services → SNMP Agent → Enabled (or `racadm set idrac.SNMP.AgentEnable 1`), then set a community (v2c) or configure an SNMPv3 user.
- **HPE iLO** — Administration → Management → SNMP Settings; enable the SNMP protocol and set a community (v2c) or an SNMPv3 user.

:::note Use SNMPv3 where you can — v2c may not be available
Both vendors recommend **SNMPv3**, and on newer firmware SNMPv2c may not be available at all: an iLO in a **High Security / FIPS / CNSA** state blocks SNMPv1/v2c outright. If you configure a v2c community and polling silently returns nothing, the BMC's security state is likely refusing v2c — switch to SNMPv3. Prefer v3 from the start on current firmware.
:::

Which iDRAC / iLO generations and what alerting applies is on the [Supported Devices](/docs/supported-devices) page (Server BMC rows).

## Devices supported today

For the full list — including **how each device is recognized during discovery** and **what alerting applies** — see **[Supported Devices](/docs/supported-devices)**. That page is generated from Stratora's own validation records, so it reflects exactly what ships, per model.

Two things it makes explicit that a flat vendor list cannot:

- **Recognition** — whether a device is found automatically on a scan. Most families are auto-recognized, but not all. For example, classic-IOS **Cisco Catalyst** collection works, but Stratora has no discovery fingerprint for it, so it is **added manually** rather than found on a scan.
- **Validation level** — whether a template was tested against a real physical device (**Real-world validated**), against a recorded SNMP dataset replayed in a simulator with no physical device (**Simulated**), or is implemented from vendor MIB documentation and covered by automated tests but not yet checked against a device or a recording (**Code only**). Many families are not yet real-world validated, and some devices have individual features at a different level from the device as a whole; the page lists those separately under **Features at a different level**.

:::note ESXi and vCenter
For vSphere, vCenter inventory and per-host/VM utilization come from the **vSphere API**, not SNMP — see [Virtualization prerequisites](/docs/prerequisites/virtualization). SNMP applies to the **per-host enrichment layer** (each ESXi host onboarded as a VMware Host node for memory overcommit and host-alert attribution); ESXi ships with **SNMP disabled**, so enable it per host (`esxcli system snmp set --enable true`) before onboarding.
:::

## What the built-in alerts cover

Every monitored device gets reachability alerting: device unreachable, packet loss, and response time. The network device families above additionally get SNMP interface monitoring — per-interface throughput, plus interface **error-rate** alerting — and per-family alerts where the platform exposes the data: NAS volume and RAID state on Synology and QNAP, and host memory overcommit on VMware ESXi. The Alerts column on [Supported Devices](/docs/supported-devices) lists the built-in alerts that apply to each device.

Two qualifications in the current release:

- **Palo Alto PA Series** — the PA template collects interface error counters (inbound and outbound errors), so interface-error alerting applies to PA devices. PA devices do not expose interface discard counters, so discard-based alerting does not apply to them.
- **Interface discards** — discard counters are collected on a subset of device families; discard-based alerting applies only where a device's template collects those counters.

The [built-in alert library](/docs/alerting/alert-configurations) lists every alert. Each alert evaluates only on devices whose template collects the underlying metric — seeing an alert in the library does not by itself mean it applies to every device family.

## Generic templates

Stratora ships generic templates for hosts and services that don't fit a vendor template:

- `ping` — ICMP-only monitoring for any reachable host
- `http-https` — HTTP / HTTPS endpoint monitoring with SSL certificate expiry tracking
- `wan-circuit` — latency, jitter, and loss monitoring for WAN links

## Devices without a vendor template

Stratora supports the vendors and models listed on [Supported Devices](/docs/supported-devices). Cisco Meraki MS, MR and MX devices are monitored over SNMP (Code only: interfaces and reachability; not tested on a real Meraki device; see Supported Devices); Stratora does not use the Meraki cloud dashboard. For a device with no vendor template, use the generic templates above.

## Where to go next

- Stratora-side credential vault: [Credentials](/docs/collection/credentials)
- Verifying SNMP reachability: [Verification](/docs/prerequisites/verification)

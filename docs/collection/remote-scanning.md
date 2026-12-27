---
sidebar_label: Remote Scanning
title: Remote Scanning
---

# Remote Scanning

Every network scan runs on a collector. A scan of a subnet at a site runs on the collector that site runs on, so the scan traffic starts inside that site's network. A subnet with no site is scanned by the Stratora server's own collector, unless a remote collector lists it as one of its scan networks.

This applies to every scan: [Discovery](./discovery.md) jobs, scheduled scans, IPAM **Scan Now** and the setup wizard's discovery step.

---

## Which Collector Scans a Subnet

For each subnet in a scan, Stratora picks the collector in this order:

1. **The collector you chose** in the job's **Scan from** field, if you chose one.
2. **The subnet's site**: the collector the site runs on now. For a site on an [HA pair](./collector-ha-pairs.md), that is the active member, so after a failover the standby scans.
3. **Scan networks**: for a subnet with no site, a remote collector whose scan networks contain it.
4. **The server's own collector**, for any other subnet with no site.

With **Automatic**, a site's subnets are never scanned from the server's collector after a failover to it. While a site runs on the server's collector because its own collector is down, scans of that site are refused with "*site* is on the server's collector after a failover; scans run only from the site's own collectors." Run the scan again once the site's collector is back.

When you create a scan, **Scan from** shows what **Automatic** resolves to, for example "Automatic: PEK-COL-01 (CN-PEK-01's collector)" or "Automatic: 3 collectors", and lists where each subnet is scanned from. A collector that cannot scan now is shown with the reason, for example "(offline)", "(needs upgrade)", "(pending approval)" or "(scans off)".

When the scan sends SNMP credentials to a remote collector, the dialog says so: "Credentials are sent to PEK-COL-01 for this scan." A collector receives only the credentials of the sites it scans, only for that scan, and each hand-over is recorded in the audit log (**Task Credentials Granted**, or **Task Credentials Denied** when a collector asks for one it may not have).

---

## Collector Scan Settings

Open a collector's details on **Collection → Collectors**. The **Scans** section shows:

| Field | Meaning |
|---|---|
| **Scans** | **Supported**, **Off**, **Needs upgrade: this collector is too old to run scans**, or **Unknown until it checks in** |
| **Allow scans from this collector** | On by default. Turning it off cancels the collector's open scan work. |
| **Scan rate (packets per second)** | Empty means 50. At most 200. Takes effect for scans started after you save. Standard scans from the server's own collector are not rate-limited. |
| **Scan networks** | Subnets without a site that this collector scans, one per line. |

A collector reports the networks of its own host. The Scans section offers to add the IPv4 ones that are not scan networks yet; they are only a suggestion until an administrator saves them.

Changing these settings needs the Admin role, and each change is audited.

---

## Limits

- **One scan target** (a subnet or range) holds at most a /16 (65,536 addresses). Split larger ranges. A site or supernet with many subnets is not limited, because its subnets are scanned one at a time.
- **A remote collector** scans at most a /20 (4,094 addresses) per job, counted across the whole job.
- **Queued work**: a remote collector holds at most 64 queued scan units at once.
- Collectors older than this release are never sent scan work and show **Needs upgrade**. Upgrade them to scan from them.

A refused scan says why, both when you start it and, for a scheduled scan, on the job.

---

## Scan Results and Import

- Each job shows **Scanned from** with the collector that ran it, and each IPAM subnet shows the collector it was last **Scanned from**.
- **Import** places a device on the collector that scanned it: a device scanned by its site's collector (or either member of the site's pair) follows the site's collector setting. The import dialog shows "Add under: *collector* (scanned from it)".
- An address that is already a node at another site is refused: "This address is already a node at *site*."
- A remote collector runs the same scan steps and identifies devices the same way as the server's collector.

---

## Scheduled Scans After an Upgrade

Scheduled scans that existed before the upgrade keep running on the server's own collector and show **From: Server (kept from before the upgrade)**. Click **Use automatic** to let the next run pick its collector by the rule above.

If a scheduled scan's chosen collector is deleted, the job says "The job's pinned collector was deleted; choose another."

A scheduled run is skipped, and the skip is recorded on the job, when its previous run is still going or another scan covers the same addresses.

---

## Not Available Yet

- The **Add Node** device check runs from the Stratora server. For a node on a remote collector, the wizard says "Probing from a remote collector arrives in a later release." and lets you add the node without the check.
- Scan profiles for OT networks are not available in this release.

## Related

- [Discovery](./discovery.md)
- [Collectors](./collectors.md)
- [Collector HA Pairs](./collector-ha-pairs.md)
- [Network requirements](/docs/prerequisites/network)

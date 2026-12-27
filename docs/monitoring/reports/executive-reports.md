---
sidebar_label: Executive Reports
sidebar_position: 5
title: Executive Reports
---

# Executive Reports

Several reports open with a one-page **executive summary** written for readers outside IT, followed by an appendix with the full detail. The summary states the findings in plain language and says what the report covers and what it leaves out.

| Report | Executive summary |
|--------|-------------------|
| **Site Health (Monthly service report layout)** | Site reachability with coverage, outages, certificates, a site appendix. See [Monthly Service Report](./site-health-report.md#monthly-service-report) |
| **Alert Intelligence** | Alert totals, response times, busiest day and noisiest devices |
| **SSL Certificate Expiry** | Certificates expiring within 30 and 90 days |
| **Disk Capacity** | Volumes that would fill within 60 days |
| **Top Offenders** | Devices with high CPU or memory |

Every executive summary carries the customer name and logo set under [Settings > Report Branding](../../administration/settings.md#report-branding). With none set, it prints no customer name and no logo space.

Comparisons with the previous period are printed only when that period can be compared fairly, as described for each report below.

---

## Alert Intelligence

**Page 1:**

- the alert total;
- the critical alerts and their average times to acknowledge and resolve;
- alerts per day, with the busiest day;
- the noisiest devices, with their most frequent alert.

Alerts are counted the way the Alerts page counts them, by the alert names it shows, so the days add up to the total. Test, muted and escalation-suppressed alerts are left out. Averages appear only where alerts were acknowledged or resolved. A comparison with the previous period appears only when that period is wholly within the stored alert history.

**Appendix:** alerts by name, response times by severity and every noisy device.

---

## SSL Certificate Expiry

**Page 1:**

- how many certificates expire within 30 days and within 90 days, and which expires soonest;
- a 90-day expiry timeline;
- the certificates by expiry, with the address each was read from;
- a **What needs attention** list.

Certificates come only from the HTTPS checks set up in Stratora; the report says so.

**Appendix:** every certificate read, with its status:

| Status | Days left |
|--------|-----------|
| **Renew now** | 30 days or less |
| **Plan renewal** | 31 to 90 days |
| **OK** | More than 90 days |

A node serving several certificates (on several ports or names) has each one listed. A chain certificate is listed when it expires before the server's own certificate. A certificate whose end date was not reported says so, instead of showing a date.

---

## Disk Capacity

**Page 1:**

- which volumes would be full within 60 days on their trend;
- how many volumes are above 85% and 95% full now;
- the volumes to watch, with their weekly growth and an estimate of when they fill;
- a **What needs attention** list and exactly what the report covers.

A projection is printed only for a volume with at least 7 days of daily readings; otherwise the report says there is not enough trend data.

**Appendix:** every volume, the volumes with no recent data, and a **Coverage** section that lists what the report reads and what it leaves out.

The report reads Windows drives, mounted Linux filesystems, the root filesystem of Proxmox VE hosts, and Synology and QNAP NAS volumes. A Type column shows where each volume comes from, for example "Linux ext4", "Windows", "Proxmox VE" or "Synology NAS". vSphere datastores and Windows volumes mounted into a folder are not included. QNAP reports volume sizes rounded to 0.01 TB, so its figures are within about 10 GB; the report says so.

---

## Top Offenders

**Page 1:**

- which devices averaged over 80% CPU or over 90% memory in the period, with the highest 5-minute average and when it was;
- the busiest devices by CPU and memory, with their type;
- exactly which device families' CPU and memory the report reads, and which are not included.

The report ranks the same CPU and memory series as the dashboard's Top Resources panel, so Windows and Linux servers, Proxmox VE hosts, network devices and NAS devices are included. Comparisons with the previous period are printed only when the same devices reported in both.

**Appendix:** the full rankings, with ping latency and interface errors.

---

## Related

- [Site Health Report](./site-health-report.md)
- [Metrics Reference](./metrics-reference.md)
- [Report Templates](./report-templates.md)

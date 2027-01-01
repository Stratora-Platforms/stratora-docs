---
sidebar_label: Settings
title: Settings
---

# Settings

![Settings — display preferences (Temperature Unit) and Site Photos storage configuration](/img/administration/settings.png)

The **Settings** page provides global configuration options that affect the Stratora platform.

Navigate to **Administration → Settings** to view and modify these options.

---

## Display Preferences

### Temperature Unit

Controls how temperature values are displayed across all dashboards, device detail pages, and monitoring panels.

| Option | Description |
|--------|-------------|
| **Celsius (°C)** | Default — temperatures shown in Celsius |
| **Fahrenheit (°F)** | Temperatures converted and shown in Fahrenheit |

This is a global setting that applies to all users. Changes take effect immediately across the platform.

### Storage Unit

Controls how storage and memory byte values are displayed across all dashboards and panels.

---

## Site Photos Storage

Controls where uploaded [site photos](../infrastructure/site-photos.md) are stored on the Server and how large each upload can be.

| Option | Description |
|--------|-------------|
| **Photo Storage Path** | Server-side directory where site photo files and generated thumbnails are written |
| **Max Photo Size (MB)** | Upper bound on the size of a single uploaded photo |

---

## Address Lookup

Suggests addresses as someone types a site's address, and places the site from the address they pick. Results are cached on the Stratora server. Sites can always be placed on the map or by coordinates instead.

| Provider | What it does |
|----------|--------------|
| **Photon** | Typed address text goes to the public Photon service (photon.komoot.io), under its fair-use terms |
| **Custom server** | Typed address text goes to a Photon or Nominatim-compatible server you host |
| **Off** | No lookup. Sites are placed by entering coordinates or clicking the map |

For air-gapped or privacy-sensitive networks, turn lookup off or use a server you host.

---

## Reports

Shows how long generated reports are kept. Reports follow the [Data Retention](./data-retention.md) setting; the card links there.

---

## Installed Applications

Sets how often Windows and Linux agents send their full list of installed applications.

| Option | Description |
|--------|-------------|
| **Send the full list every (hours)** | 1 to 720 hours. The default is 24 hours. |
| **Overrides** | A different interval for a site or a node group |

Agents also check every hour and send the list as soon as it changes. A node group's override wins over its site's. A node in several groups uses the shortest interval.

---

## Report Branding

The customer name and logo that reports print. The monthly service report prints them on its first page and in the footer of every page; the executive summary pages of the other reports carry them too (see [Executive Reports](../monitoring/reports/executive-reports.md)).

| Option | Description |
|--------|-------------|
| **Customer name** | Printed as "Prepared for …", for example `Halden Group`. Up to 80 characters. Leave it empty to print no customer name. |
| **Logo** | PNG or JPEG, up to 1 MB and 1,200 pixels on each side. It is stored as a PNG without the file's metadata. With no logo, the report prints no logo space. |

---

## Related Settings Pages

Additional configuration is available on dedicated pages within the Administration section:

| Page | What It Configures |
|------|-------------------|
| [Identity Providers](./identity-providers.md) | LDAP / Active Directory and OIDC single sign-on |
| [SSL / TLS Certificates](./ssl-tls-certificates.md) | HTTPS certificates, Let's Encrypt automation, manual upload |
| [Data Retention](./data-retention.md) | How long metrics and all other history are kept |
| [License](./license.md) | Edition, device limits, and license upload |
| [Users](./users.md) | User accounts, roles, and access control |
| [Audit Logs](./audit-logs.md) | Audit trail of all platform actions |

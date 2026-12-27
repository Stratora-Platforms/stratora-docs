---
sidebar_label: Audit Logs
title: Audit Logs
---

# Audit Logs

![Audit Logs — timestamp, user, action, resource, IP, and user-agent for each recorded action](/img/administration/audit-logs.png)

The **audit log** records the actions listed under [Tracked Events](#tracked-events) — who did what, when, and from where. It provides a trail for security reviews, compliance audits, and operational troubleshooting.

The audit log is append-only: Stratora does not change or delete entries, except the daily [retention](#retention) cleanup that removes entries older than the retention period. For an independent copy kept outside Stratora, forward audit events to your SIEM with [Syslog Destinations](../integrations/syslog-destinations/index.md).

---

## What Gets Logged

Stratora records the events listed under [Tracked Events](#tracked-events) below; an action that is not listed there may not be recorded. Each log entry captures:

| Field | Description |
|-------|-------------|
| Timestamp | When the action occurred (server time) |
| User | Who performed the action (username preserved even if the account is later deleted) |
| Action | What was done (create, update, delete, login, reveal, etc.) |
| Resource Type | What kind of object was affected (node, user, credential, etc.) |
| Resource Name | Display name of the affected object |
| Details | Additional context as structured data (e.g., old/new values, method used) |
| IP Address | Client IP of the request |
| User Agent | Browser or API client identifier |

---

## Tracked Events

### Authentication

| Event | Details Logged |
|-------|---------------|
| Successful login | Username, authentication method (local, LDAP, OIDC) |
| Failed login | Username attempted, failure reason (invalid credentials, inactive account) |
| Logout | Session ended |
| Directory sign-in refused | A directory (LDAP) sign-in under the name of a local account, which is refused |
| Account created or role changed by a directory sign-in | Username, role |

### User Management

| Event | Details Logged |
|-------|---------------|
| User created | Username, role assigned |
| User updated | Fields changed (role, email, display name) |
| User enabled / disabled | Account status change |
| User permanently deleted | Username (preserved for traceability) |
| Password reset | Which user was reset (by an admin) |

### Infrastructure

| Event | Details Logged |
|-------|---------------|
| Node created / updated / deleted | Node name, changes made |
| Node approved / rejected | Enrollment decision for agent-registered nodes |
| Nodes bulk-assigned | Target site, node count |
| Site created / updated / deleted | Site name |
| Site collector changed | The site's collector or HA pair choice |
| Collector HA pair created / updated / deleted | Pair name, members |
| Root device marked or cleared | Recorded as a node update |
| Node group changes | Group name, membership changes |
| Discovery job run | Target subnet/site |

### Credentials

| Event | Details Logged |
|-------|---------------|
| Credential created / updated / deleted | Credential name and type (never the secret value) |
| Credential revealed | Who viewed the plaintext secret and the stated reason |
| Credential attached / detached | Which node, which purpose |
| Credential enabled / disabled | State change |
| Credential re-encrypted | Key rotation event |

:::warning
Credential secret values are **never** written to the audit log. Only the fact that a reveal or decryption occurred is recorded, along with who performed it.
:::

### Alerting & Maintenance

| Event | Details Logged |
|-------|---------------|
| Alert acknowledged | Who acknowledged, comment if provided |
| Alert muted / unmuted | Duration, reason |
| Alert reset | Who reset it, comment if provided |
| Alert configuration created / updated / deleted | Rule name, thresholds |
| Alert configuration enabled / disabled | State change |
| Escalation team changes | Team name |
| Maintenance window created / ended | Scope, schedule |

### Dashboards & Maps

| Event | Details Logged |
|-------|---------------|
| Dashboard created / updated / deleted | Dashboard name |
| Topology map created / updated / deleted | Map name |

### System

| Event | Details Logged |
|-------|---------------|
| Enrollment token created / revealed | Token description (never the token value) |
| Collector / agent revoked | Component name |
| Agent key rotation | Requested, fetched by the agent, confirmed or cancelled |
| Collector task credentials | A collector task received the credentials of its scan, or was refused one |
| License uploaded / removed | Edition, node limit, expiration |
| Data retention policy changed | Previous and new retention period, compliance preset |
| Data purge triggered | Compaction requested |
| Settings changed | Which setting, old and new value |

### Security Events

These entries record a request or component that Stratora refused. Each has a readable label on the Audit Logs page and can be filtered by.

| Event | Details Logged |
|-------|----------------|
| Access denied | A request refused for lack of permission |
| Enrollment failed | The component and the reason, for example that a single-use token was already used by the host's bundled agent |
| Blocked | A license limit that blocked a node |
| Hostname refused / Ingest refused | An agent hostname or agent data refused |
| Registration refused | An agent registration refused |
| Webhook rejected | An inbound webhook rejected |

### When an Entry Cannot Be Written

Some records, such as sign-in and sign-out, cannot stop the action they record. If one fails to be written, administrators see a strip at the top of every page, and `/health` reports the warning `audit_write_failures` for 15 minutes after the last failure.

---

## Viewing Audit Logs

Navigate to **Administration → Audit Logs** to view the log. The interface supports:

### Filtering

| Filter | Description |
|--------|-------------|
| Time range | Start and end timestamps |
| User | Filter by specific user |
| Action | Filter by action type (create, update, delete, login, reveal, etc.) |
| Resource type | Filter by object type (node, user, credential, etc.) |
| Search | Full-text search across username, resource name, action, IP address, and details |

### Statistics

The audit log dashboard shows:
- Total log entries
- Action breakdown for the last 24 hours (how many creates, updates, logins, etc.)
- Resource type breakdown for the last 24 hours (which resource types were most active)

### Resource History

You can also view the audit trail for a specific resource — for example, all changes ever made to a particular node or credential. This is accessible from the resource's detail view.

---

## Retention

The audit log follows the retention period on **Administration → Data Retention**, the same value that applies to metric data. There is no separate setting for it, and no configuration file to edit.

- A fresh installation keeps **365 days** of audit log, the Data Retention default.
- The minimum is **30 days**, the same as the Data Retention page's minimum.
- Entries older than the retention period are deleted once a day. A change applies at the next daily cleanup, without a restart.
- **After an upgrade to 2.5.3 or later from 2.5.2 or earlier.** Earlier versions kept 90 days of audit log, whatever the Data Retention value was. An upgraded server whose Data Retention value is below 90 days keeps at least 90 days of audit log until an administrator next saves the Data Retention page, and the page says so. From that save on, the audit log keeps the saved value.
- **Before a save deletes audit entries**, the Data Retention page warns which entries go: when the new value is shorter than what the audit log keeps now, entries between the two ages are deleted at the next daily cleanup.

Each change to the retention period is itself recorded in the audit log, with the audit retention before and after the change.

:::tip
For compliance purposes, consider your regulatory requirements before shortening the retention period. Standards like HIPAA, SOX, and PCI DSS have specific requirements for how long audit trails must be preserved. Because the audit log follows the Data Retention value, shortening metric retention also shortens audit log retention.
:::

---

## Compliance Use Cases

The audit log supports common compliance and security requirements:

- **Change tracking** — prove who made configuration changes and when
- **Access accountability** — trace login activity across local, LDAP, and SSO authentication
- **Credential governance** — demonstrate that secret access is controlled and audited
- **Incident investigation** — correlate alert acknowledgments and maintenance windows with user actions
- **Separation of duties** — verify that role-appropriate users performed sensitive actions
- **License compliance** — track license uploads and edition changes

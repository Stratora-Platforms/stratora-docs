---
sidebar_label: Credentials
title: Credentials
---

# Credentials

![Credential vault — SNMP, SSH, VMware, WMI, and S3 credential entries with masked secrets and per-credential audit trail access](/img/collection/credentials.png)

The **credential vault** stores the authentication secrets Stratora needs to monitor your infrastructure — SNMP communities, API passwords, SSH keys, and more. All secrets are encrypted at rest with AES-256-GCM and are never stored in plain text.

Credentials are managed centrally and attached to [nodes](../infrastructure/nodes.md) as needed. This keeps secrets out of device templates and makes rotation straightforward — update a credential once and every node using it gets the new value automatically.

Looking for guidance on configuring SNMP on the device side — which version to enable, ACL rules, and what Stratora reads? See [SNMP Devices](/docs/prerequisites/snmp-devices).

---

## Credential Types

| Type | Fields | Use Case |
|------|--------|----------|
| **SNMPv2c** | Community string | Network device polling (switches, firewalls, NAS, APs) |
| **SNMPv3** | Username, security level, auth/privacy protocols and passwords, context name | Secure SNMP polling with authentication and encryption |
| **VMware API** | Username, password | vCenter and ESXi monitoring via vSphere API. The vCenter certificate is always verified; see [vCenter and Proxmox certificates](./virtualization.md#vcenter-and-proxmox-certificates) |
| **Proxmox VE API Token** | Token ID (`user@realm!name`), token secret; use a cluster-wide token | Proxmox VE host and cluster monitoring via the PVE API. The PVE certificate is always verified; see [vCenter and Proxmox certificates](./virtualization.md#vcenter-and-proxmox-certificates) |
| **WMI** | Username, password, domain | Can be saved, but not used for polling today: Windows hosts are monitored by the [Stratora Agent](./agents.md) |
| **SSH** | Username, password or private key, passphrase | Can be saved, but not used for polling today: Linux hosts are monitored by the [Stratora Agent](./agents.md) |
| **S3 / MinIO** | Access key, secret key, region, endpoint | S3-compatible storage monitoring |
| **Azure Blob** | Account name, account key or SAS token or service principal | Azure storage monitoring |

:::tip Prefer SNMPv3
SNMP v1 and v2c send the community string in clear on the network. The SNMP v1/v2c credential forms say so and recommend SNMPv3 with authentication and privacy (authPriv) where that matters.
:::

![Create Credential with SNMPv2c selected: the form recommends SNMPv3](/img/collection/credentials-snmp-v2c.png)

---

## Creating and Managing Credentials

Navigate to **Collection → Credentials** and click **Add Credential**.

Each credential has:

| Field | Required | Description |
|-------|----------|-------------|
| Name | Yes | Unique display name (e.g., "Production SNMP v2c", "vCenter Admin") |
| Type | Yes | One of the types listed above |
| Description | No | Notes about the credential's purpose |
| Secret fields | Yes | The authentication data (varies by type) |

After creation, secret values are encrypted and can only be revealed by an Admin.

### Disabling a Credential

You can disable a credential without deleting it. Disabled credentials are excluded from config generation: the polling that needs the credential stops, and the node is only pinged until the credential is enabled again. The node page says so (see below).

### When a Credential Can't Be Used

When the credential a node needs is disabled, missing, cannot be decrypted with the server's credential key, or is rejected by the target, Stratora stops the polling that needs it and says why:

- The node page names the credential and the reason, and the node's data status reads ping only.
- A device polled over SNMP from a device template turns **Degraded** with an **SNMP Not Responding** alert that gives the reason.
- A vCenter, Proxmox VE or template-less SNMP node turns **Degraded** with the built-in **Credential Unusable** alert. A login the vCenter rejects, or a Proxmox VE token the API rejects, counts after two rejections in a row. A target that cannot be reached is never reported as a credential problem.
- The alert resolves once the credential can be used again. Credential Unusable has no escalation team by default, so it notifies nobody until you attach one.

When a node has several SNMP credentials, it is polled with the first usable one: the one attached for SNMP, then the primary, then the backup.

---

## Attaching Credentials to Nodes

Credentials are linked to nodes with a **purpose** that describes how the credential is used:

| Purpose | Description |
|---------|-------------|
| primary | Default credential for the node's monitoring protocol |
| snmp | SNMP polling |
| wmi | Not used for polling today |
| ssh | Not used for polling today |
| api | API-based monitoring (VMware, HTTP) |
| backup | Fallback credential |

Each node can have one credential per purpose. When the server generates a collector's Telegraf config, it decrypts the relevant credentials and injects them into the config template for each target.

:::warning
Deleting a credential that's attached to nodes will remove those monitoring capabilities. Detach or replace the credential on affected nodes first.
:::

---

## Credentials for Network Scans

A scan uses only the SNMP credentials selected for it. When a scan runs on a remote collector, that collector receives only the credentials for the sites it scans, only for that scan. The scan dialog says which collector receives them, and each hand-over is recorded in the audit log as **Task Credentials Granted** (or **Task Credentials Denied**). See [Remote Scanning](./remote-scanning.md).

---

## Encryption

### At-Rest Encryption

Every credential's secret data is encrypted with **AES-256-GCM** before being stored in the database.

- **Per-credential nonce** — each credential gets a unique 12-byte random nonce, preventing identical secrets from producing identical ciphertext
- **Authenticated encryption** — GCM provides both confidentiality and integrity verification, so tampered ciphertext is detected and rejected
- **Credential binding** — the encryption binds ciphertext to the credential's ID and type, preventing an attacker from swapping encrypted data between credential records

Plain-text secrets are never written to disk or stored in the database.

### Key Management

The encryption key is stored outside the database. The Stratora backend reads it only from environment variables:

- `STRATORA_CREDENTIAL_KEY_1` to `STRATORA_CREDENTIAL_KEY_10`: one variable per key version
- `STRATORA_CREDENTIAL_KEY_CURRENT` (optional): the key version used to encrypt new and re-encrypted credentials; without it, the highest configured version is used

On a standard installation, the installer generates key version 1 and sets it in the backend service's environment. The backend has no key-file option.

Each key is a 64-character hex string representing 32 bytes (256 bits). Generate one with:

```bash
openssl rand -hex 32
```

---

## Key Rotation

Stratora supports **zero-downtime key rotation** with multiple key versions active simultaneously.

### Rotation Process

1. **Generate** a new key: `openssl rand -hex 32`
2. **Add** the new key as version 2 (`STRATORA_CREDENTIAL_KEY_2`) in the same environment as version 1, the backend service's environment. On a standard installation, contact Stratora support before this step to confirm where to set it
3. **Restart** the Stratora backend
4. **Re-encrypt** all credentials with the new key via the admin API — this is an atomic per-credential operation that decrypts with the old key and re-encrypts with the new one
5. **Verify** all credentials are on the new key version
6. **Retire** the old key (keep a backup)

:::info
During rotation, both key versions are active. Credentials encrypted with either version can be decrypted. This means there's no service disruption during the re-encryption process.
:::

---

## Role-Based Access

| Action | Admin | Operator | Viewer |
|--------|:-----:|:--------:|:------:|
| View credentials (masked) | Yes | Yes | Yes |
| Create / edit / delete | Yes | — | — |
| Reveal secret values | Yes | — | — |
| Disable / enable | Yes | — | — |
| Attach to nodes | Yes | Yes | — |
| Detach from nodes | Yes | Yes | — |

**Operators** can see which credentials exist and attach them to nodes, but cannot view the actual secret values or create new credentials. This separation lets network operators assign the right SNMP community to a switch without ever seeing the community string itself.

**Viewers** see credential names and types only — all secret fields are masked.

---

## Audit Logging

All credential operations are recorded in the audit log:

| Event | What's Logged |
|-------|---------------|
| Created | Who created it, credential name and type |
| Updated | Who updated it, which fields changed (not secret values) |
| Deleted | Who deleted it, credential name preserved for traceability |
| Revealed | Who revealed the secret and the stated reason |
| Attached | Who attached it, to which node, for which purpose |
| Detached | Who detached it, from which node |
| Disabled / Enabled | Who changed the state |
| Task Credentials Granted / Denied | Which collector received a scan's credentials, or asked for one it may not have |

Audit entries include the user, timestamp, and action context. Secret values are never included in audit logs.

---
sidebar_label: SSL / TLS Certificates
title: SSL / TLS Certificates
---

# SSL / TLS Certificates

![SSL / TLS Certificates page — Current Certificate card showing domain, issuer, expiration with days-remaining badge, valid-from date, SHA-256 fingerprint, and certificate chain status](/img/administration/ssl-tls-certificates-page.png)

Stratora serves all traffic over HTTPS. On a fresh install, a self-signed certificate is generated automatically — **zero configuration required**. From there, you can upgrade to a trusted certificate via Let's Encrypt automation or manual upload.

---

## Default Self-Signed Certificate

During installation, Stratora generates a self-signed certificate so HTTPS works immediately:

- **Algorithm**: ECDSA P-256
- **Subject**: `Stratora Self-Signed`
- **SANs**: `localhost`, the server hostname, and the server address set in the setup wizard's Server step
- **TLS versions**: TLS 1.2 and TLS 1.3

The self-signed certificate is suitable for initial setup and internal use. Browsers will show a certificate warning because it isn't signed by a trusted certificate authority.

**Stratora renews its own self-signed certificate.** The backend checks it when it starts and once a day. When it has expired, expires within 30 days, is not valid yet, or doesn't match its key, Stratora renews it with the same host names plus the server's current ones, restarts the web server, and records the renewal in the audit log. Collectors and agents keep working without being enrolled again. Stratora only renews a certificate it created: it never replaces a certificate you uploaded or got from Let's Encrypt.

- Saving the server address in the setup wizard reissues the self-signed certificate with that name added (the key is kept), so browsers no longer report a name mismatch for it.
- A failed renewal is retried after 5 minutes, then at doubling intervals up to an hour, until it works.

---

## How Collectors and Agents Trust the Server

Collectors and agents always verify the Stratora server's certificate; this can't be turned off. From 2.5.3 they trust the server through its **server trust key**, `data\server-trust.key` in the install folder, which the server creates at its first start and uses to vouch for whatever certificate it serves:

- Every enrollment token carries the trust key's pin: a token looks like `enroll_<secret>.sha256:<pin>`. Always copy the whole token. With the pin, a collector or agent accepts the server's certificate from its first connection, self-signed or not.
- The pin is shown on **Administration → About** and when you create a token.
- When the certificate changes (a renewal, a Let's Encrypt certificate, an upload), collectors and agents on 2.5.3 or later pick up the new one by themselves. Nothing needs doing on their hosts.
- Keep `data\server-trust.key` in your backups with the rest of the `data` folder. A server that loses it has to enroll every collector and agent again.

Collectors and agents **older than 2.5.3** check the server's certificate against their host's own trust store instead. When you upload a certificate that the server's own trust store doesn't trust, **Upload & Apply** first lists the enrolled collectors and agents that may still check it that way (older than 2.5.3, an unknown version, or not in contact since the server was upgraded) and asks you to confirm. Add the issuing certificate authority to the trust store on those hosts (on Windows: Trusted Root Certification Authorities, Local Computer), or upgrade them and let them connect once, then upload again or apply anyway.

---

## Let's Encrypt (Automated Certificates)

Stratora includes a bundled ACME client ([win-acme](https://www.win-acme.com/)) for automated certificate issuance and renewal from Let's Encrypt.

Navigate to **Administration → SSL / TLS Certificates** to configure.

Wildcard names (`*.example.com`) are refused with "wildcard certificates aren't supported on Windows". So is a name whose first label is a Windows device name (`con`, `prn`, `aux`, `nul`, `com1` to `com9`, `lpt1` to `lpt9`). Request a certificate for the server's own name.

![Let's Encrypt section — client-ready status, domain and email fields, HTTP-01 / DNS-01 challenge selector, Request Certificate button, and the Auto-Renewal toggle showing the next scheduled check and managed certificates list](/img/administration/ssl-tls-letsencrypt-section.png)

The Let's Encrypt card starts on **DNS-01**, which works behind a firewall and for wildcard names. **HTTP-01** is one click away.

### HTTP-01 Challenge

The simplest method — Let's Encrypt verifies domain ownership by placing a file on your web server.

**Requirements:**
- Port 80 must be reachable from the internet
- The domain's DNS must point to your Stratora server

**To issue a certificate:**
1. Enter your domain name and email address
2. Click **Issue Certificate**
3. Stratora handles the challenge automatically — the certificate is deployed within seconds

### DNS-01 Challenge

For servers that aren't publicly accessible on port 80. Let's Encrypt verifies domain ownership via a DNS TXT record.

#### Manual DNS-01

A two-step process for any DNS provider:

1. Click **Start Challenge** — Stratora generates the required TXT record details
2. Create the `_acme-challenge` TXT record at your DNS provider
3. Click **Complete Challenge** — Stratora verifies the record and issues the certificate

:::info
Manual DNS-01 certificates must be renewed manually since the DNS record step requires human intervention. The SSL page lists them with **(renew by hand)** and the days left, and the success message says the certificate does not renew automatically. The usual certificate-expiring alert still warns you before it expires. For automated renewal, use a supported DNS provider below.
:::

#### Automated DNS-01

For fully automated issuance and renewal, configure one of the supported DNS providers. Stratora creates and removes DNS records automatically via the provider's API.

**Supported DNS providers:**

| Provider | Status | Credentials Required |
|----------|--------|---------------------|
| **Namecheap** | Validated | API User, API Key, and Client IP (must be whitelisted in Namecheap dashboard) |
| **Cloudflare** | Supported | API Token (with Zone:DNS:Edit permission) |
| **AWS Route 53** | Supported | Access Key ID, Secret Access Key, and optionally a Hosted Zone ID |
| **GoDaddy** | Supported | API Key and API Secret |

:::info Provider status — validate before production
- **Validated** — verified end-to-end with a real Let's Encrypt certificate. **Namecheap** is validated.
- **Supported** — the integration is implemented and tested, but a live certificate has not been issued through it in every environment. **Cloudflare**, **AWS Route 53**, and **GoDaddy** are Supported; validate in your environment before relying on them in production.

Per-provider notes:

- **AWS Route 53** — Stratora runs the AWS CLI for Route 53. The Server bundles a copy, but Stratora uses it only from a folder that nobody but SYSTEM, Administrators and TrustedInstaller can change; otherwise install the AWS CLI v2 MSI. See [Route 53 and the AWS CLI](#route-53-and-the-aws-cli) below. The IAM credentials need Route 53 record-change permissions.
- **GoDaddy** — requires a GoDaddy account eligible for API access. GoDaddy restricts production API keys to accounts with 10+ domains, a reseller / Discount Domain Club plan, or a paid tier; ineligible accounts receive a clear "not eligible for API access" error.
- **Namecheap** — requires API access enabled and this server's public IP allowlisted in the Namecheap dashboard.
:::

**To set up automated DNS-01:**

1. Navigate to the **DNS Providers** section
2. Click **Add Provider** and select your DNS service
3. Enter the domain and API credentials
4. Use **Test Connection** to verify — Stratora creates a temporary TXT record, confirms it resolves, and removes it
5. Activate the provider
6. Click **Issue Certificate**

DNS provider credentials are encrypted at rest with AES-256-GCM.

![DNS Provider section — configured provider card showing name, type chip, and active status, with an Add Provider button to add additional providers](/img/administration/ssl-tls-dns-provider.png)

#### Route 53 and the AWS CLI

Route 53 DNS validation runs the AWS CLI (`aws.exe`). Stratora uses either the copy the Server installs in the `aws-cli` folder of its install folder, or an AWS CLI v2 installed with its MSI in `C:\Program Files\Amazon\AWSCLIV2`. It uses a copy only from a folder that nobody but SYSTEM, Administrators and TrustedInstaller can change, and that includes the folders above it. It never uses an `aws` found on the PATH. Without such a copy, Route 53 DNS validation refuses to run: the provider test (**Test connection** on the provider card) and the SSL/TLS page show a message that names the cause and the steps to fix it. Other DNS providers are not affected.

**A server installed in `C:\Stratora`.** There, the bundled `aws-cli` folder inherits rights from `C:\` that let other users add files to it, so it is refused. Do not change its permissions in place. Instead:

1. Install the AWS CLI v2 with its MSI from AWS. It installs to `C:\Program Files\Amazon\AWSCLIV2`, which Stratora uses next.
2. Restart the Stratora backend (`Restart-Service StratoraBackend` from PowerShell opened with **Run as administrator**).
3. Run **Test connection** on the Route 53 provider. It must succeed.

**The owner of `C:\`.** On a standard Windows install the root of the system drive is owned by TrustedInstaller. If `C:\` has a different owner, Route 53 DNS validation refuses to run. Before 2.5.3 Stratora did not check this, so Route 53 validation that worked before an upgrade to 2.5.3 can stop after it. With such an owner, the server can also log an "install folder permissions" warning that names `C:\` and its owner. To check the owner, run this in PowerShell:

```powershell
(Get-Acl C:\).Owner
```

A standard install shows `NT SERVICE\TrustedInstaller`. If it shows another owner, follow the steps in the message on the SSL/TLS page.

---

## Automatic Renewal

Stratora configures a Windows Scheduled Task to check for certificate expiry and renew automatically.

| Detail | Value |
|--------|-------|
| Task name | `Stratora Certificate Renewal` |
| Schedule | Daily between 3:00 AM and 7:00 AM (3:00 AM start with up to a 4-hour random delay to spread load on Let's Encrypt) |
| Renewal threshold | 30 days before expiration |

When the task runs, it checks if the current certificate expires within 30 days. If so, it re-issues the certificate using the same method that was used originally (HTTP-01 or automated DNS-01). Manual DNS-01 certificates are not renewed by the task.

You can enable or disable automatic renewal from the SSL / TLS settings page.

### Renewal History

Stratora records every renewal attempt — both scheduled and operator-initiated — and surfaces the most recent attempts inline on the SSL / TLS settings page. Each entry shows when the attempt happened, the outcome (success, failure, or skipped), and the error category if the renewal failed. The history is useful both as a daily confirmation that renewals are working and as a diagnostic surface when they aren't.

![Renewal History card — five most-recent renewal attempts inline, each showing event type, target, timestamp with relative time, and outcome badge (success, failure, or skipped); failure entries show the error category and message](/img/administration/ssl-tls-renewal-history.png)

The **View all** link opens the audit log filtered to renewal events, showing the full history beyond the most-recent five.

![Audit log filtered to ACME Renewal events — full renewal history table showing time, user, action, resource, and details columns; renewal-history entries include the underlying win-acme history date and outcome; migration entries show the configuration migration result](/img/administration/ssl-tls-renewal-history-full.png)

---

## Manual Certificate Upload

If you manage certificates externally (purchased from a CA, issued by an internal PKI, etc.), you can upload them directly.

Navigate to **Administration → SSL / TLS Certificates** and click **Upload Certificate**.

![Upload Certificate form — PEM / PKCS12 format selector, Choose File inputs for certificate, private key, and optional chain file, with Validate Certificate and Upload & Apply action buttons](/img/administration/ssl-tls-upload-certificate.png)

### PEM Format

Upload separate files:

| File | Description |
|------|-------------|
| Certificate (`.crt`, `.pem`) | Your server certificate |
| Private Key (`.key`, `.pem`) | The corresponding private key |
| Chain (optional) | Intermediate CA certificates |

Supported key types: RSA (PKCS#1), ECDSA, and PKCS#8.

### PKCS12 / PFX Format

Upload a single `.pfx` or `.p12` file containing the certificate and private key. Enter the passphrase if the file is password-protected.

### Validation

Before applying a certificate, Stratora validates:

- **Key match** — the certificate and private key correspond to each other
- **Expiration** — the certificate is not expired or not-yet-valid
- **Chain verification** — if a chain is provided, the full trust chain is verified
- **Expiry warning** — alerts you if the certificate expires within 30 days

If validation fails, the upload is rejected and the current certificate remains in place. If the web server configuration test fails after deployment, Stratora automatically **rolls back** to the previous certificate.

---

## Certificate Status

The SSL / TLS settings page displays the current certificate details:

| Field | Description |
|-------|-------------|
| Subject | Certificate common name |
| Issuer | Who issued the certificate |
| Valid From / To | Certificate validity period |
| Days Until Expiry | Countdown with a colour-coded indicator: yellow at 8–30 days, orange at 7 days or less |
| SANs | Subject Alternative Names (domains and IPs covered) |
| Self-Signed | Whether the certificate is self-signed |
| Chain | Whether intermediate certificates are present |
| SHA-256 Fingerprint | Certificate fingerprint for verification |

---

## Security Headers

Stratora's web server is configured with security headers enabled by default:

| Header | Value |
|--------|-------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `X-XSS-Protection` | `1; mode=block` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; connect-src 'self'; img-src 'self' data: blob:; font-src 'self' data:; frame-ancestors 'none'; base-uri 'self'; form-action 'self'; upgrade-insecure-requests;` |

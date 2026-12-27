---
title: Architecture
sidebar_label: Architecture
sidebar_position: 100
---

# Stratora Architecture

## Overview

Stratora is a distributed infrastructure monitoring platform built for operators running IT and OT environments. It follows a central-server architecture with remote collectors and agents, deployed on-premises to support segmented networks.

---

## Component Diagram

```mermaid
graph TB
    Browser["Browser"]

    subgraph Server["Central Server"]
        NGINX["NGINX\n:443 / :80"]
        Backend["Backend API (Gin)\n:8080"]
        PG["PostgreSQL\n:5432"]
        VM["VictoriaMetrics\n:8428"]
        Frontend["React SPA\n/web"]

        subgraph BgServices["Background Services"]
            AE["Alert Evaluator\n(10s cycle)"]
            EE["Escalation Engine"]
            NQ["Notification Queue"]
            DS["Scan Planner\n(collector task queue)"]
        end

        subgraph LocalSvcs["Local Collector + Agent"]
            LC["StratoraCollector\n+ stratora-collector-telegraf"]
            LA["StratoraAgent\n+ stratora-agent-telegraf"]
        end
    end

    subgraph Remote["Remote Site Collector"]
        RC["StratoraCollector\n+ stratora-collector-telegraf"]
        RA["StratoraAgent\n+ stratora-agent-telegraf"]
    end

    subgraph Devices["Monitored Infrastructure"]
        SW["Network Switches\n(SNMP)"]
        FW["Firewalls\n(SNMP)"]
        NAS["NAS / Storage\n(SNMP)"]
        VMW["VMware vCenter\n(vSphere API)"]
        WS["Windows Servers\n(Stratora Agent)"]
    end

    Browser -->|"HTTPS :443"| NGINX
    NGINX -->|"/api/*"| Backend
    NGINX -->|"static /web"| Frontend
    Backend --> PG
    Backend --> VM

    LC -->|"POST /api/v1/ingest/influx"| Backend
    LA -->|"POST /api/v1/ingest/influx"| Backend

    RC -->|"HTTPS :443\nGET /config · POST /report\nPOST /ingest/influx"| NGINX
    RA -->|"HTTPS :443\nPOST /heartbeat\nPOST /ingest/influx"| NGINX

    RC -->|"SNMP / ICMP"| SW
    RC -->|"SNMP / ICMP"| FW
    RC -->|"SNMP / ICMP"| NAS
    RC -->|"vSphere API"| VMW
    LC -->|"SNMP / ICMP"| SW
    LC -->|"SNMP / ICMP"| FW
    LC -->|"SNMP / ICMP"| NAS
```

---

## Communication Protocols

| Flow | Protocol | Endpoint | Interval | Auth |
|------|----------|----------|----------|------|
| Collector config pull | HTTPS GET | `/api/v1/remote-collectors/{id}/config` | 10s | `X-API-Key` (sk_stra_) |
| Collector status report | HTTPS POST | `/api/v1/remote-collectors/{id}/report` | On config change | `X-API-Key` |
| Agent heartbeat | HTTPS POST | `/api/v1/agents/heartbeat/{node_id}` | 10s | `X-API-Key` |
| Metric ingest | HTTPS POST | `/api/v1/ingest/influx` (InfluxDB line protocol) | 10s flush | `X-API-Key` |
| Component enrollment | HTTPS POST | `/api/v1/components/register` | Once (at install) | Enrollment token |
| Collector tasks (network scans) | HTTPS POST | `/api/v1/remote-collectors/{id}/tasks/*` (claim, progress, results, complete, credentials) | Offered on the config poll; on demand | `X-API-Key` |
| Frontend API | HTTPS | `/api/v1/*` | On demand | Session cookie |
| PromQL queries | Internal HTTP | VictoriaMetrics `:8428/api/v1/query*` | On demand | N/A (localhost) |

---

## Enrollment Flow

```mermaid
sequenceDiagram
    participant MSI as MSI Installer
    participant Bin as Collector/Agent Binary
    participant API as Backend API
    participant DB as PostgreSQL

    MSI->>Bin: Install with SERVERURL + ENROLLTOKEN
    Bin->>Bin: Read config.json (no api_key yet)
    Bin->>API: POST /api/v1/components/register<br/>enrollment_token + hostname + component_type
    API->>DB: Check for existing component (hostname + type)

    alt New component
        API->>DB: INSERT into remote_components
        API-->>Bin: 201 Created: component_id + sk_stra_ API key
    else Re-enrollment (same hostname)
        API->>DB: UPDATE api_key_hash (rotate credentials)
        API-->>Bin: 200 OK: same component_id + new sk_stra_ API key
    end

    Bin->>Bin: Write component_id + api_key to config.json
    Bin->>API: Begin normal operation (config pull / heartbeat)
```

**Key properties:**
- Enrollment token is multi-use — same token deploys unlimited collectors/agents
- Re-enrollment rotates the API key without creating duplicates
- Each component (collector or agent) gets its own independent `sk_stra_` API key
- Enrollment tokens are SHA-256 hashed; component API keys are bcrypt-hashed

---

## Config Delivery Flow

```mermaid
sequenceDiagram
    participant C as Collector
    participant API as Backend API
    participant DB as PostgreSQL
    participant T as Telegraf

    loop Every 10 seconds
        C->>API: GET /remote-collectors/{id}/config<br/>If-None-Match: {config_hash}<br/>X-API-Key: sk_stra_...

        API->>DB: Check collector_config_dirty

        alt Not dirty, hash matches
            API-->>C: 304 Not Modified
        else Dirty or hash mismatch
            API->>API: Regenerate config from<br/>collector_targets + templates + credentials
            API->>DB: UPSERT collector_configs (cache)
            API->>DB: Clear dirty flag
            API-->>C: 200 OK + ETag: {new_hash}

            C->>C: Write to .pending file
            C->>T: telegraf --test (validate)

            alt Valid config
                C->>C: Backup current config
                C->>C: Promote .pending to active
                C->>T: Restart stratora-collector-telegraf
                C->>C: Verify running after 10s
                C->>API: POST /report (success)
            else Invalid config
                C->>C: Remove .pending, keep current
                C->>API: POST /report (validation_error)
            end
        end
    end
```

**Dirty flag triggers:**
- Node created, updated, deleted, or reassigned
- Credential updated, attached, or detached
- Device template reloaded
- Server startup (all online collectors marked dirty)

**Debounce:** 5-second window batches rapid changes into a single config regeneration.

---

## Polling Intervals

| Target | Default | Exception Reason |
|--------|---------|-----------------|
| All collection (SNMP, ping, system) | 10s | Balance between freshness and load |
| QNAP NAS SNMP | 60s | Heavy MIB walks |
| Synology NAS SNMP | 60s | Heavy MIB walks |
| vCenter vSphere API | 300s | VMware API rate limits |
| SSL certificate checks | 300s | Certificates don't change frequently |
| Config debounce window | 5s | Batch rapid changes |
| Node unreachable detection | ~30s worst-case | Ping fast-path: 30s loss window + 10s eval cycle, 0s grace |
| Alert evaluator cycle | 10s | Real-time alerting |
| Frontend refetch interval | 10s | Dashboard freshness |

---

## Windows Services

| Service Name | Binary | Purpose | Runs On |
|-------------|--------|---------|---------|
| `StratoraBackend` | stratora-backend.exe | Go/Gin API server | Server only |
| `StratoraNginx` | nginx.exe | HTTPS reverse proxy + static files | Server only |
| `StratoraVictoriaMetrics` | victoria-metrics.exe | Time-series database | Server only |
| `StratoraPostgreSQL` | pg_ctl.exe | PostgreSQL metadata database | Server only |
| `StratoraCollector` | collector.exe | Manages collector Telegraf lifecycle | Server + remote collectors |
| `stratora-collector-telegraf` | telegraf.exe | SNMP/ICMP/vSphere polling | Server + remote collectors |
| `StratoraAgent` | stratora-agent.exe | Manages agent Telegraf lifecycle | All monitored Windows servers |
| `stratora-agent-telegraf` | telegraf.exe | Local system metrics (performance counters) | All monitored Windows servers |

---

## Directory Structure

| Path | Purpose |
|------|---------|
| `C:\Program Files\Stratora\Collector\` | Collector binary + Telegraf binary |
| `C:\Program Files\Stratora\Collector\telegraf\` | Telegraf executable for collector |
| `C:\ProgramData\Stratora\Collector\config.json` | Collector credentials (component_id, api_key, server_url) |
| `C:\ProgramData\Stratora\Collector\telegraf\` | Server-generated Telegraf config (telegraf.conf) |
| `C:\ProgramData\Stratora\Collector\logs\` | Collector + Telegraf logs (with rotation) |
| `C:\Program Files\Stratora\Agent\` | Agent binary + Telegraf binary |
| `C:\Program Files\Stratora\Agent\config.json` | Agent credentials (component_id, api_key, server_url) |
| `C:\ProgramData\Stratora\Agent\logs\` | Agent + Telegraf logs |

---

## Health Status Model

| Status | Meaning | Set By | Trigger |
|--------|---------|--------|---------|
| Discovering | Node recently added or reassigned, awaiting first data | Node creation / collector reassignment | Automatic on create/reassign |
| Healthy | Node reachable, no threshold breaches | Alert evaluator | Successful data collection |
| Warning | Node reachable, metric threshold warning | Alert evaluator | Warning-level alert active |
| Critical | Node reachable, metric threshold critical | Alert evaluator | Critical-level metric alert active |
| Offline | Node unreachable — detected in ~30s by Node Unreachable (agent nodes: Agent Heartbeat Lost, ~60s) | Alert evaluator | Reachability alert (node_unreachable, agent_heartbeat) |
| Maintenance | Planned maintenance window | Admin | Manual or scheduled |
| Stabilizing | Node recovering; its state has not settled yet | Alert evaluator | After a status change, until it holds |
| No data | No fresh data for the node now, for example because its collector is not delivering | Alert evaluator | Shown instead of the last stored status; Maintenance and Stabilizing win over it |

---

## Discovery Scans

Every network scan (discovery and IPAM) runs as a **collector task**. The server plans the scan and never scans by itself: the server's own collector or a remote collector does the work.

1. An operator creates a discovery job (target ranges, credentials, scan options), or a schedule starts one.
2. The server picks the collector for each target: the collector of the site being scanned (an HA pair's active member, so scans follow a failover), the server's own collector, or a collector chosen by hand. There is no fallback to the server's collector when a site's collector cannot scan.
3. The collector learns of queued work on its next config poll (every 10 seconds), claims it over HTTPS and fetches only the credentials that task needs. Each credential handed to a task is audited.
4. The collector runs the scan phases: ICMP/TCP ping sweep, SNMP probe (sysDescr, sysObjectID, sysName, sysLocation, sysContact), DNS lookup and HTTP banners, within its own rate limit.
5. It posts the results back in chunks. The server fingerprints each device and stores it with the collector it was scanned from.
6. An operator imports discovered devices. They are placed under the collector that scanned them.

Each collector has its own **Scans** settings (on or off, rate, the networks it may scan). A collector too old to run scans says so in its details. Adding a single node with a credential probe still runs the probe from the server's own collector only.

---

## Metric Ingest Path

```mermaid
flowchart LR
    T["Telegraf\n(collector or agent)"] -->|"InfluxDB line protocol\nX-API-Key auth"| IH["IngestHandler\n/api/v1/ingest/influx"]
    IH -->|"POST /write"| VM["VictoriaMetrics\n:8428 (localhost)"]
```

All metrics flow through the **authenticated backend ingest proxy**. VictoriaMetrics is bound to `127.0.0.1:8428` and is not directly accessible from remote collectors.

---

## Key Database Tables

| Table | Purpose |
|-------|---------|
| `nodes` | All monitored devices (network, server, storage, etc.) |
| `remote_components` | Registered collectors and agents (enrollment, API keys, heartbeats) |
| `collector_targets` | Which nodes are assigned to which collector |
| `collector_config_dirty` | Dirty flag for config regeneration with debounce timestamp |
| `collector_configs` | Cached generated Telegraf configs per collector (hash-based) |
| `alerts` | Active and historical alerts with state tracking |
| `alert_definitions` | Built-in and custom alert rules with PromQL conditions |
| `credentials` | Monitoring credentials such as SNMP communities and API passwords (AES-256-GCM encrypted) |
| `device_templates` | Telegraf config templates per device type |
| `device_template_fingerprints` | sysObjectID patterns for auto-detection during discovery |
| `discovery_jobs` | Discovery scan jobs (target CIDR, status, results count) |
| `discovered_devices` | Devices found during discovery scans |

---

## Authentication

### User Authentication
1. User submits credentials to `POST /api/v1/auth/login`
2. Backend validates against local database or LDAP/Active Directory
3. Session token stored in HTTP-only cookie
4. Subsequent requests validated via middleware

### Component Authentication (Collectors/Agents)
1. `X-API-Key: sk_stra_...` header on every request
2. Backend validates against `remote_components.api_key_hash` (bcrypt)
3. Approval gate: unapproved collectors receive 403 Forbidden

### Role-Based Access Control

| Role | Capabilities |
|------|--------------|
| Admin | Full access, user management, settings, credential management |
| Operator | Manage nodes, dashboards, alerts, attach credentials |
| Viewer | Read-only access to dashboards, nodes, and masked credentials |

---

## Deployment Patterns

### Single Server
All components on one machine. Suitable for small environments (< 100 nodes), development, and proof of concept.

### Distributed Collectors
Backend centralized, collectors deployed at remote sites. Suitable for multi-site deployments, IT/OT network segmentation, and scale-out metric collection. Network scans for a site run on that site's collector, so subnets that only a remote collector can reach can be scanned.

### Collector HA pairs
Two approved remote collectors can form an **HA pair**: one preferred, one standby. A site on a pair runs on the preferred collector and moves to the standby when the preferred one is offline for 3 minutes, never to the server's collector, and moves back once the preferred collector has stayed back online. A site on a single collector moves to the server's collector, or stays on its own collector, as its settings say.

### Server high availability
The Stratora server runs on a single machine: one backend, one bundled PostgreSQL database and one single-node VictoriaMetrics metric store. Clustering and high availability of the server are not supported. There is no standby server.

---

## Technology Stack

| Layer | Technology | Why |
|-------|------------|-----|
| Backend | Go 1.26, Gin | Performance, concurrency, single binary |
| Frontend | React 19, TypeScript, Tailwind, Vite | Component model, ecosystem, React Query |
| Metrics DB | VictoriaMetrics | PromQL, compression, performance |
| Metadata DB | PostgreSQL | Reliability, JSONB support, migrations |
| Collection | Telegraf | Plugin ecosystem, SNMP support, stability |
| Reverse Proxy | NGINX | TLS termination, static file serving, HTTP/2 for browsers, IPv4 and IPv6 |
| Visualization | React Flow, Recharts | Topology maps, charts |

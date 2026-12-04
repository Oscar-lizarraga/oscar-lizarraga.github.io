---
layout: default
title: "SIAP: Distributed Multi-Service Logistics & Last-Mile Delivery Platform"
lang: en
ref: siap
---

<style>
.project-meta-card {
   background: #f8fafc;
   border: 1px solid #e2e8f0;
   border-left: 4px solid #267CB9;
   border-radius: 6px;
   padding: 16px 18px;
   margin: 16px 0 24px 0;
   font-family: "Noto Sans", "Helvetica Neue", Helvetica, Arial, sans-serif;
}
.project-meta-grid {
   display: grid;
   grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
   gap: 12px 20px;
   padding-bottom: 12px;
   border-bottom: 1px solid #e2e8f0;
   margin-bottom: 12px;
}
.project-meta-item {
   display: flex;
   flex-direction: column;
}
.project-meta-item.full-width {
   grid-column: 1 / -1;
}
.project-meta-label {
   font-size: 10.5px;
   font-weight: 700;
   text-transform: uppercase;
   letter-spacing: 0.06em;
   color: #267CB9;
   margin-bottom: 3px;
}
.project-meta-value {
   font-size: 13.5px;
   color: #222222;
   font-weight: 400;
   line-height: 1.4;
}
.project-stack-list {
   display: flex;
   flex-wrap: wrap;
   gap: 6px;
   margin-top: 6px;
}
.tech-badge {
   display: inline-block;
   background: #ffffff;
   color: #267CB9;
   border: 1px solid #bcd6eb;
   border-radius: 4px;
   padding: 2px 9px;
   font-size: 12px;
   font-weight: 400;
   line-height: 1.5;
}
</style>

# SIAP: Distributed Multi-Service Logistics & Last-Mile Delivery Platform

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Published</span>
      <span class="project-meta-value">June 2026</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Role</span>
      <span class="project-meta-value">Lead Backend Architect &amp; Systems Engineer</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Domain</span>
      <span class="project-meta-value">Enterprise Supply Chain, Last-Mile Logistics, Multi-Carrier Dispatch &amp; Automated Electronic Proof of Delivery (ePOD)</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Technology Stack</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 Core (C# / Dapper)</span>
      <span class="tech-badge">Go (Golang)</span>
      <span class="tech-badge">Python (Flask &amp; FastAPI)</span>
      <span class="tech-badge">PostgreSQL</span>
      <span class="tech-badge">Azure Cosmos DB</span>
      <span class="tech-badge">MongoDB</span>
      <span class="tech-badge">Azure Service Bus</span>
      <span class="tech-badge">Azure Blob Storage (SAS)</span>
      <span class="tech-badge">Microsoft Entra ID (SSO)</span>
      <span class="tech-badge">Playwright &amp; Headless Chromium</span>
      <span class="tech-badge">Docker (16-Container Stack)</span>
      <span class="tech-badge">Nginx (Blue/Green)</span>
      <span class="tech-badge">Prometheus, Grafana &amp; Loki</span>
    </div>
  </div>
</div>

![SIAP Architecture Overview](/images/systems/siap_cover.png)

---

## Executive Summary

Enterprise parcel and last-mile logistics operations must coordinate thousands of daily shipments across corporate warehouses, third-party carriers (DHL Express, FedEx, Estafeta), and proprietary delivery fleets—while producing legally auditable **Electronic Proofs of Delivery (ePOD)** within seconds of customer handover.

To sustain nationwide growth without operational bottlenecks or deployment interruptions, I architected and engineered **SIAP** (*Sistema Integral de Administracion de Paqueteria*): a **16-container polyglot microservices ecosystem** combining **on-premise containerized compute** with **Microsoft Azure cloud services**. The platform decouples high-throughput ERP transactions (**.NET 8**), real-time mobile telemetry synchronization (**Go**), zero-downtime operational dashboards (**Python / Flask**), and headless PDF/label rendering (**FastAPI / Playwright / Chromium**) over a hybrid SQL/NoSQL and cloud-messaging backbone.

---

## 1. Operational Problems Solved & Business Value

### 1.1 Eliminating Blocking Multi-Carrier Dispatch Bottlenecks
Generating shipping labels against external carrier APIs synchronously during peak warehouse shifts causes thread exhaustion, timeouts, and inconsistent tracking states whenever a carrier experiences latency. SIAP decouples carrier dispatch through **asynchronous message queuing (Azure Service Bus)** and webhook confirmation, keeping warehouse operations responsive while preserving strict audit logs for any carrier rejection.

### 1.2 Real-Time Synchronization Between Field Drivers & Core ERP
Field drivers submit GPS check-ins, multi-angle delivery photos, and digital recipient signatures continuously across mobile networks. Without an event-driven bridge, dispatchers face stale delivery statuses and high cloud database query costs. A dedicated **24/7 Go Change Stream daemon** propagates every field event across analytical views, route monitors, and the relational PostgreSQL ledger in real time while running within a **64 MB RAM footprint**.

### 1.3 Automated, Legally Binding ePOD Generation Without Blocking Drivers
Compiling multi-photo delivery receipts into standardized PDFs on the same request path as driver check-ins creates slow mobile responses and lost uploads. SIAP separates mobile confirmation (**<200ms**) from background ePOD compilation: isolated headless rendering workers optimize raw evidence photos, synthesize clean 1-page Letter PDFs, upload them to cloud storage, and issue time-limited cryptographic access links (**Azure SAS**) in **under 2.4 seconds**.

### 1.4 Zero-Downtime Releases During Live Dispatch Operations
Logistics control towers run continuously; restarting web servers mid-shift drops operator sessions, aborts active report exports, and surfaces gateway errors. An **Ephemeral Blue/Green deployment strategy** with graceful connection draining and stateless session cookies enables daytime production releases with **0.00s cutover** and zero forced re-logins.

### 1.5 High-Volume Thermal Label Printing & Evidence Optimization
Batch warehouse printing of barcodes, QR codes, ZPL thermal sequences, and shipping labels—plus processing multi-megabyte field photos—can easily overwhelm a monolithic server. Dedicated, resource-bounded media and printing microservices isolate memory-intensive rendering behind strict concurrency limits and reactive thumbnail generation.

---

## 2. Distributed Polyglot Microservices Architecture

SIAP applies the right runtime to each workload—compiled **.NET 8** for relational ERP governance, native **Go** for low-footprint 24/7 stream processing, and **Python** for operational portals, AI tooling, and headless document synthesis:

```mermaid
flowchart TB
    subgraph Clients["1. Client & Integration Channels"]
        MobileApp["Field Driver Mobile App<br/>GPS Check-Ins, Evidence Photos & Signatures"]
        OpsWeb["Operations & Dispatch Portal<br/>Live Fleet Monitor, Route Audits & Reports"]
        Carriers["External Carrier Networks<br/>DHL Express, FedEx, Estafeta & Webhooks"]
    end

    subgraph Edge["2. Edge Gateway, TLS & Corporate Identity"]
        Gateway["Nginx Reverse Proxy & API Gateway<br/>TLS Termination, Rate Limiting & Blue/Green Routing"]
        SSO["Corporate SSO Gateway (OIDC)<br/>Microsoft Entra ID Single Sign-On & Auto-TLS"]
    end

    subgraph Services["3. Polyglot Microservices Layer (Resource-Bounded Containers)"]
        CoreAPI["Core Logistics ERP Service (.NET 8 / Dapper)<br/>• Shipments, Tracking Guides & Batch SSE Progress<br/>• Asynchronous Multi-Carrier Queue Producer"]
        StreamDaemon["Real-Time Telemetry Sync Daemon (Go | 64 MB RAM)<br/>• 24/7 Change Stream Consumer with Checkpointing<br/>• 7-Stage Event Pipeline & Atomic Relational Updates"]
        OpsPortal["Zero-Downtime Operations Portal (Python / Flask)<br/>• Ephemeral Blue/Green Active-Standby Nodes<br/>• Fleet Telemetry, Odometer Audit & AI Tool Gateway"]
        DocWorkers["Async Document & Media Workers (Python / FastAPI / Chromium)<br/>• Dedicated ePOD PDF Compiler (Atomic Queue)<br/>• Concurrency-Capped Thermal/Vector Label Engine<br/>• Reactive Evidence Thumbnail Optimizer"]
    end

    subgraph Persistence["4. Hybrid Persistence & Cloud Messaging"]
        Postgres[("PostgreSQL (ACID Ledger)<br/>Shipments, Guides, Packages, Catalogs & Audits")]
        Cosmos[("Azure Cosmos DB<br/>Mobile Field Telemetry & Real-Time Change Streams")]
        Mongo[("MongoDB Operational Store<br/>Atomic Task Queues, Live Routes, Metrics & DLQ")]
        AzureCloud[("Azure Blob Storage & Service Bus<br/>Evidence Vault, Signed ePOD PDFs & Carrier Queues")]
    end

    MobileApp -->|"Field Deliveries & Telemetry"| Cosmos
    OpsWeb -->|"HTTPS"| Gateway
    Carriers <-->|"Async Dispatch & Webhooks"| Gateway
    Gateway <-->|"Corporate Identity Verification"| SSO

    Gateway --> CoreAPI
    Gateway --> OpsPortal
    Gateway --> DocWorkers

    Cosmos -.->|"Real-Time Change Stream"| StreamDaemon
    StreamDaemon -->|"Atomic Status Synchronization"| Postgres
    StreamDaemon -->|"Routes, Metrics & ePOD Jobs"| Mongo

    DocWorkers -->|"Atomic Job Locking & Recovery"| Mongo
    DocWorkers -->|"Validate Shipment Metadata"| CoreAPI
    DocWorkers -->|"Optimize Photos & Sign ePOD PDFs"| AzureCloud

    CoreAPI -->|"Transactional Queries"| Postgres
    CoreAPI -->|"Publish Carrier Jobs"| AzureCloud
    CoreAPI -->|"Trigger Shipping Labels"| DocWorkers
```

---

## 3. Core Architectural Workflows

### 3.1 Event-Driven Mobile Check-In to Automated ePOD Pipeline
Every field delivery triggers a fault-tolerant, multi-stage synchronization pipeline designed to guarantee *at-least-once* processing, prevent poison messages from halting the stream, and keep cloud database costs minimal:

```mermaid
sequenceDiagram
    autonumber
    actor Driver as Field Delivery Driver
    participant Cosmos as Azure Cosmos DB (Telemetry)
    participant GoDaemon as Go Change-Stream Daemon
    participant PG as PostgreSQL (ERP Ledger)
    participant Queue as Atomic Operational Queue (MongoDB)
    participant Worker as Headless ePOD Worker
    participant CoreAPI as Core ERP Service (.NET 8)
    participant Blob as Azure Blob Storage

    Driver->>Cosmos: Submits Delivery (GPS, Evidence Photos & Digital Signature)
    Cosmos-->>GoDaemon: Emits Real-Time Change Stream Event (Checkpointed Cursor)

    par Low-Latency Parallel Propagation
        GoDaemon->>PG: Single-Roundtrip Atomic Package & Guide Status Update
        GoDaemon->>Queue: Updates Live Route Metrics & Enqueues ePOD Compilation Job
    end

    Worker->>Queue: Atomically Acquires Pending Job (Stale-Lock Protected)
    Worker->>CoreAPI: Validates Project & Destination Metadata

    alt Valid Assigned Shipment
        Worker->>Blob: Downloads Raw Field Evidence Images
        Note over Worker: Resamples Images & Renders 1-Page Letter PDF via Headless Chromium
        Worker->>Blob: Uploads Compiled ePOD PDF & Generates Time-Limited SAS Link
        Worker->>Queue: Marks Job Completed & Stores Signed ePOD Link
        Worker->>Cosmos: Attaches ePOD Link to Delivery Record
    else Missing Metadata / Validation Error
        Worker->>Queue: Isolates Record in Dead-Letter Log for Operations Audit
    end
```

Key architectural safeguards built into this pipeline:
- **Single-Roundtrip Relational Updates:** Consolidates multi-table package and guide status synchronization into a single atomic PostgreSQL Common Table Expression (CTE), cutting database network round-trips by **66%**.
- **Selective Traceability Filtering:** Non-traceable internal warehouse movements automatically bypass heavy downstream replication and ePOD queueing, eliminating up to **70%** of unnecessary database writes.
- **Partition-Aligned Reads & Atomic Task Locking:** Aligning document partition keys to the shipment tracking guide guarantees deterministic **1-RU point lookups** in Cosmos DB. Background ePOD workers use atomic compare-and-swap locking with automatic **5-minute stale-lock recovery** and a dedicated Dead-Letter Queue (DLQ) so transient errors never stall processing.

### 3.2 Ephemeral Blue/Green Zero-Downtime Deployment & Resilience
To keep operational consoles online during frequent updates without doubling permanent RAM consumption, the web portal uses an **Ephemeral Blue/Green release cycle**:

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as Systems Engineer
    participant Pipeline as Automated Release Orchestrator
    participant Standby as New Standby Node (Green)
    participant Proxy as Nginx Reverse Proxy
    participant Active as Current Active Node (Blue)

    Engineer->>Pipeline: Initiates Zero-Downtime Release
    Pipeline->>Standby: Builds & Boots Standby Instance
    loop Automated Readiness Verification
        Pipeline->>Standby: Verifies Application Health Readiness
        Standby-->>Pipeline: Ready
    end
    Pipeline->>Proxy: Switches Primary Upstream to Standby & Hot-Reloads (0.00s Cutover)
    Note over Proxy,Active: New requests route to Standby while active downloads finish cleanly on previous node
    Pipeline->>Pipeline: 30-Second Connection Draining Window
    Pipeline->>Proxy: Removes Outgoing Node from Upstream Pool
    Pipeline->>Active: Stops Outgoing Container (Reclaims Host RAM)
    Pipeline-->>Engineer: Release Complete with Zero Dropped Sessions
```

- **Stateless Session Continuity:** Cryptographically signed, stateless JWT session cookies validate across both active and standby nodes in under 1ms, preventing forced logouts during cutovers.
- **3-Layer Network Resilience:** Combines Nginx automatic upstream failover, 30-second graceful connection draining, and a transparent client-side retry interceptor with progressive backoff to shield operators from micro-interruptions.
- **AI Operational Tool Gateway:** Exposes a structured OpenAPI specification enabling natural-language assistants to query shipment status, driver deliveries, route anomalies, and retry history safely through targeted domain tools rather than raw database access.

---

## 4. Infrastructure, Security, Observability & Disaster Recovery

The entire 16-container ecosystem runs inside an isolated private Docker network with strict CPU and memory ceilings per service to eliminate noisy-neighbor resource starvation:

- **Zero-Trust Ingress & Corporate SSO:** All external web traffic terminates TLS at the Nginx edge with automated 12-hour SSL certificate renewal, rate limiting, and centralized corporate Single Sign-On federated against **Microsoft Entra ID (OIDC)**.
- **Multi-Layer Observability Stack:**
  - **Metrics:** **Prometheus** scrapes container CPU, memory, I/O, and host health from **cAdvisor**, **Node Exporter**, and storage usage exporters with 30-day time-series retention.
  - **Centralized Logging:** **Grafana Loki** paired with **Promtail** aggregates structured container logs centrally with automated log rotation to protect host disk capacity.
  - **Live Dashboards:** **Grafana** renders pre-provisioned real-time dashboards monitoring service latency, container saturation, and host health.
- **Encrypted Cloud Disaster Recovery:** An automated backup daemon runs scheduled logical dumps across both relational (PostgreSQL) and document (MongoDB) databases and pushes **deduplicated, encrypted off-site snapshots** to **Azure Blob Storage** using **Restic**.

---

## 5. Technology Stack

| Architectural Layer | Technologies Used | Purpose in the Platform |
| :--- | :--- | :--- |
| **Core ERP & Carrier API** | **.NET 8 Core (C#)**, **Dapper**, **Npgsql**, **SSE** | High-throughput relational operations, real-time batch progress streaming, and async carrier dispatch |
| **Real-Time Stream Sync** | **Go (Golang)**, **MongoDB Driver**, **`pgx`** | Ultra-lightweight 24/7 Change Stream consumer, 7-stage event sync, and atomic CTE database updates |
| **Operations Portal & AI Gateway** | **Python**, **Flask**, **Gunicorn**, **OpenAPI 3.0** | Zero-downtime fleet & route audit dashboards and controlled natural-language operational tool execution |
| **Document & Label Engines** | **FastAPI**, **Playwright**, **Headless Chromium**, **Pillow** | Concurrency-capped thermal/vector shipping labels, Lanczos photo optimization, and Letter ePOD PDF rendering |
| **Hybrid Persistence & Cloud** | **PostgreSQL**, **Azure Cosmos DB**, **MongoDB**, **Azure Service Bus**, **Azure Blob Storage** | ACID shipment ledger, live mobile telemetry, atomic job queues, decoupled carrier messaging, and SAS document vault |
| **Ingress, Security & SSO** | **Nginx**, **OAuth2-Proxy**, **Microsoft Entra ID**, **Certbot** | Reverse proxy, Blue/Green traffic switching, automated TLS lifecycle, JWT/BCrypt auth, and corporate SSO |
| **Observability & Backups** | **Prometheus**, **Grafana**, **Loki**, **Promtail**, **cAdvisor**, **Restic** | Full-stack container metrics, centralized log search, live SLO dashboards, and encrypted cloud backups |

---

## 6. Operational Improvements & Measurable Impact

- **0.00s Production Cutover:** Ephemeral Blue/Green releases with 30-second connection draining and stateless JWT sessions eliminated deployment downtime, gateway errors, and operator session drops during active shifts.
- **64 MB 24/7 Telemetry Daemon:** The native Go Change Stream service runs continuously inside a 64 MB memory cap while reducing relational update round-trips by **66%** and cutting redundant database writes by up to **70%**.
- **<200ms Driver Check-In & <2.4s End-to-End ePOD:** Decoupling mobile confirmation from headless PDF compilation delivered instant field confirmation while automating full legal ePOD generation and SAS delivery links in seconds.
- **Predictable Cloud Cost at Scale:** Partition-key optimization achieved deterministic **1-RU lookups** in Azure Cosmos DB, while asynchronous Azure Service Bus carrier dispatch removed synchronous API bottlenecks and redundant cloud writes.

---

[Back to Portfolio](../../index.md)

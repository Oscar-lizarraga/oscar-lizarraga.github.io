---
layout: default
title: "Offline-First Field Delivery Mobile Platform & Computer Vision ePOD"
lang: en
ref: delivery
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

# Offline-First Field Delivery Mobile Platform & Computer Vision ePOD

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Published</span>
      <span class="project-meta-value">October 2025</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Role</span>
      <span class="project-meta-value">Lead Mobile &amp; Backend Systems Architect</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Domain</span>
      <span class="project-meta-value">Last-Mile Field Execution, Offline-First Mobile Synchronization, Hardware Camera/ML Kit Capture &amp; Electronic Proof of Delivery (ePOD)</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Technology Stack</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 MAUI Blazor Hybrid (AOT)</span>
      <span class="tech-badge">ASP.NET Core 8 Web API</span>
      <span class="tech-badge">Embedded SQLite</span>
      <span class="tech-badge">Azure Cosmos DB (MongoDB API)</span>
      <span class="tech-badge">Azure Blob Storage (Direct SAS)</span>
      <span class="tech-badge">AndroidX CameraX &amp; WorkManager</span>
      <span class="tech-badge">Google ML Kit Document Scanner</span>
      <span class="tech-badge">Firebase Cloud Messaging (FCM)</span>
      <span class="tech-badge">JWT Bearer &amp; SHA-256 Idempotency</span>
    </div>
  </div>
</div>

![Field Delivery Mobile Platform Architecture Overview](/images/systems/driver_cover.png)

---

## Executive Summary

In last-mile logistics, the mobile device in the driver's hand is the primary source of operational truth. Field drivers operate daily in environments with weak or absent cellular signal—industrial loading docks, rural highways, and underground or concrete receiving bays—while scanning hundreds of parcels, validating truck loads, collecting signed delivery proofs, and logging delivery exceptions.

To eliminate misloaded packages, incomplete delivery evidence, and frozen mobile screens, I architected and built an **offline-first mobile field delivery platform** using a **4-layer Clean Architecture** in **.NET 8**. The solution pairs a **cross-platform .NET 8 MAUI Blazor Hybrid mobile app** (compiled with Profiled AOT and backed by embedded SQLite and native Android camera/background services) with a **versioned ASP.NET Core 8 backend**, **Azure Blob Storage** direct-to-cloud streaming, and **Azure Cosmos DB** real-time telemetry ingestion.

---

## 1. Operational Problems Solved & Field Governance

Before this platform, field delivery operations faced four recurring challenges: drivers loading parcels onto the wrong truck, deliveries closed with missing or unreadable waybill photos, unrecorded failed delivery attempts, and 4–8 second UI freezes waiting for cold GPS fixes or heavy cellular uploads. The application enforces clear operational guardrails across every stage of the delivery day:

```mermaid
flowchart LR
    subgraph Stage1["1. Pre-Flight & Dock Loading"]
        SyncCheck["Pre-Start Route Sync<br/>Pull Latest Assigned Stops"]
        FormatCheck["Strict Guide Validation<br/>Reject Accidental UPC / Box Scans"]
        LoadAudit["Dock Load Audit<br/>Out-of-Route & Missing-Parcel Alerts"]
    end

    subgraph Stage2["2. Active Route Execution"]
        Itinerary["2-Stage Tracking Matrix<br/>Stage 1: Load/Pickup | Stage 2: Delivery"]
        QuickActions["Gesture-Driven Field UX<br/>One-Tap Navigation, Action & Incident"]
    end

    subgraph Stage3["3. Customer Handover & Exceptions"]
        EPOD["Mandatory 4-Part ePOD<br/>Scanned Waybill + Cargo + Facade + Signature"]
        Exceptions["Structured Exception Logging<br/>Standardized Reasons + Site Photo + GPS"]
    end

    Stage1 --> Stage2 --> Stage3
```

### 1.1 Pre-Flight Warehouse Dock Verification & Missing-Parcel Prevention
- **Pre-Start Route Verification:** Before scanning begins at the loading dock, the app checks for any newly dispatched route updates or added stops so drivers always load against the current manifest.
- **Strict Tracking Format Guardrails:** Automatically rejects accidental scans of retail product barcodes or generic box serial labels, ensuring only valid corporate tracking guides enter the load manifest.
- **Out-of-Route Interception & Missing-Load Audit:** Cross-checks every scan instantly against the driver's assigned route. Scanning a parcel assigned to another vehicle triggers an immediate warning dialog requiring confirmation; finalizing dock loading checks for any un-scanned assigned parcels and alerts the driver before departing the warehouse.

### 1.2 Two-Stage Operational Itinerary & Multi-Day Route Continuity
- **Unified Pickup & Delivery Schedule:** Presents each driver's stops ordered by sequence and estimated arrival time, supporting multi-day highway routes across departure and arrival dates.
- **Two-Stage Compliance Matrix:** Tracks **Stage 1 (Warehouse Load / Pickup)** independently from **Stage 2 (Final Delivery)**—flagging anomalies visually if a package is delivered without a prior dock-loading scan, and reconciling multi-day re-attempts accurately inside offline local storage.
- **One-Handed Field Ergonomics:** Swipe gestures expose instant turn-by-turn navigation to stop coordinates, stage progression actions, and incident reporting without navigating nested menus.

### 1.3 Mandatory 4-Part Electronic Proof of Delivery (ePOD) & Zero-Wait GPS
To guarantee legally defensible delivery records for every customer handover (single or multi-parcel batches), completion requires four validated components:
1. **Scanned Waybill (*Acuse*):** Uses **Google ML Kit Document Scanner** to automatically detect page boundaries, correct skew, and enhance physical signed waybills, with seamless fallback to the built-in camera.
2. **Cargo Condition Photo (*Material*):** Visual proof of delivered boxes or pallets in good condition.
3. **Destination Facade Photo (*Fachada*):** Visual confirmation of the receiving storefront, warehouse, or residence.
4. **Digital Touch Signature & Recipient Name:** On-screen vector signature paired with the recipient's verified name.

To eliminate the 4–8 second freeze caused by requesting a cold GPS lock at save time, the app runs a **single-flight background GPS pre-warmer** triggered automatically when a driver scans a parcel or completes photo capture—delivering a fresh, accurate coordinate in **0ms perceived latency** the moment the driver taps Save.

### 1.4 Standardized Field Exception Taxonomy
When a delivery cannot be completed, drivers capture a mandatory site photo, GPS location, and select from standardized exception categories (incorrect address, recipient absent, damaged parcel, closed location, vehicle breakdown, traffic/weather, customer refusal, or outside operating window). Structured exceptions flow straight to dispatch operations to trigger customer updates and route re-planning.

---

## 2. System Architecture

The solution cleanly separates the cross-platform mobile UI and native device hardware layer from local offline persistence, background synchronization workers, the multi-version REST API, and cloud storage:

```mermaid
flowchart TB
    subgraph Mobile["1. Mobile Client Layer (.NET 8 MAUI Blazor Hybrid)"]
        HybridUI["Cross-Platform Operational UI<br/>Dock Loading, Itinerary, ePOD Capture & Incidents"]
        Hardware["Native Hardware & Computer Vision<br/>• Embedded AndroidX CameraX Engine (Fast 4:3 Capture)<br/>• Google ML Kit Document Scanner & Barcode Reader<br/>• Background GPS Pre-Warmer & Touch Signature Pad"]
        LocalStore[("Embedded Local SQLite Engine<br/>Self-Migrating Schema & Automated 28-Day Cleanup")]
        BackgroundSync["Resilient Synchronization Services<br/>• Direct-to-Cloud Media Streamer<br/>• Incremental Route Changelog Sync<br/>• Native WorkManager Retries & Silent FCM Wakeup"]
    end

    subgraph Backend["2. Versioned Backend Gateway (ASP.NET Core 8 Web API)"]
        Gateway["Multi-Version REST API<br/>• Write-Only SAS Token Orchestrator<br/>• Lightweight Telemetry Commit Gateway<br/>• Rate-Limited Auth & Diagnostics"]
        Integrity["Security & Idempotency Layer<br/>• JWT Bearer Auth & Password Hashing<br/>• Deterministic SHA-256 Duplicate Protection<br/>• Structured Audit & Auth Logging"]
    end

    subgraph Cloud["3. Cloud Storage, Telemetry & Dispatch Sync"]
        BlobVault[("Azure Blob Storage<br/>Encrypted Evidence Vault & OTA App Releases")]
        TelemetryDB[("Azure Cosmos DB (MongoDB API)<br/>Real-Time Delivery Events & Change Stream Source")]
        PlanningHub["Central Dispatch & Push Server<br/>Versioned Route Deltas & Silent Push Triggers"]
    end

    HybridUI --> Hardware
    HybridUI -->|"ACID Local Persistence"| LocalStore
    BackgroundSync -->|"Read Pending & Save Checkpoints"| LocalStore

    BackgroundSync -->|"1. Request Short-Lived Upload Tokens"| Gateway
    BackgroundSync -->|"2. Stream Media Directly (Parallel Cap)"| BlobVault
    BackgroundSync -->|"3. Commit Compact Telemetry Metadata"| Gateway
    BackgroundSync <-->|"4. Silent Push & Incremental Route Deltas"| PlanningHub

    Gateway --> Integrity
    Integrity -->|"Sign Scoped SAS URLs"| BlobVault
    Integrity -->|"Idempotent Event Persist"| TelemetryDB
```

---

## 3. Core Engineering Workflows

### 3.1 Direct-to-Cloud SAS Media Streaming & Idempotent Sync
Uploading multiple high-resolution photos and a signature encoded as Base64 inside a single API request causes severe memory spikes and HTTP timeouts over unstable cellular connections. The synchronization engine solves this through a **checkpointed, direct-to-cloud streaming pipeline**:

```mermaid
sequenceDiagram
    autonumber
    actor Driver as Field Driver
    participant LocalDB as Embedded Local SQLite
    participant Sync as Background Sync Engine
    participant API as Backend API Gateway
    participant Blob as Azure Blob Storage
    participant Cosmos as Azure Cosmos DB

    Driver->>LocalDB: Saves Delivery (Guides, GPS, 4-Part Evidence & Signature)
    Note over Driver,LocalDB: Driver Continues Route Immediately (100% Offline-First)

    Sync->>LocalDB: Identifies Pending Records & Already-Uploaded Media
    Sync->>API: Requests Short-Lived Write-Only Upload Tokens
    API-->>Sync: Returns Scoped SAS Upload URLs

    par Concurrency-Capped Direct Streaming
        Sync->>Blob: Streams Compressed Media Directly from Flash Storage
        Blob-->>Sync: Confirms Object Persistence
    end

    Sync->>LocalDB: Checkpoints Uploaded URLs Locally (Resumable on Drop)

    Sync->>API: Commits Compact Telemetry Payload (<2 KB JSON)
    API->>API: Computes Deterministic SHA-256 Movement Fingerprint
    API->>Cosmos: Persists Event Idempotently (Duplicate Retries Safely Absorbed)
    Cosmos-->>API: Confirms Write & Triggers Downstream ePOD Pipeline
    API-->>Sync: Confirms Synchronization
    Sync->>LocalDB: Marks Local Delivery as Synced
```

- **Resumable Partial Checkpointing:** If signal drops after uploading 2 of 4 photos, already-uploaded cloud URLs are saved locally in SQLite so retries only transmit the remaining files.
- **Deterministic SHA-256 Idempotency:** The API generates a cryptographic fingerprint from each delivery's core attributes; if a flaky mobile connection retries a previously committed delivery, the backend detects the duplicate safely and returns success so the mobile queue clears cleanly without duplicating records.

### 3.2 Embedded Native CameraX Engine
Delegating photo capture to the operating system's external camera app caused 48MP photos to consume excessive storage/processing time and allowed Android to kill the backgrounded delivery app under memory pressure. Building an **embedded in-process AndroidX CameraX engine** solved both problems:
- **Sensor-Level Resolution Control:** Captures directly at an ePOD-optimized 4:3 resolution from the camera hardware pipeline rather than downsampling massive raw files afterward.
- **Instant Frozen-Frame Review:** Immediately freezes the viewfinder frame on shutter press for **0ms perceived lag**, while EXIF orientation normalization and memory-efficient bitmap decoding (**50% lower RAM consumption**) run asynchronously on a background thread.
- **Warehouse-Ready Controls:** Includes tap-to-focus metering and a 4-state flash/continuous torch toggle for poorly lit warehouses and night deliveries.

### 3.3 Silent Push Notifications & Incremental Route Delta Sync
Rather than polling constantly or re-downloading entire daily manifests over cellular data, dispatch changes trigger **silent Firebase Cloud Messaging (FCM)** wakeups that fetch only incremental **versioned route deltas** (added, updated, or removed stops) into local SQLite. When signal is unavailable, **AndroidX WorkManager** automatically resumes synchronization once connectivity returns.

---

## 4. Infrastructure, Security & Lifecycle Management

- **Zero-Downtime Fleet API Evolution:** Header-based API versioning allows the backend to support multiple mobile client versions simultaneously during rolling driver updates without breaking older devices in the field.
- **Least-Privilege Cloud Storage Access:** Mobile devices never store cloud storage account keys; every media upload uses short-lived, object-scoped write-only **Azure SAS** tokens minted by the authenticated API.
- **Hardened Authentication & Diagnostics:** Combines JWT Bearer authentication, BCrypt password hashing, IP-based rate limiting on login and diagnostics endpoints, and lightweight pre-authentication error telemetry to help support diagnose field login issues remotely.
- **Self-Maintaining Device Storage & OTA Updates:** Local SQLite runs automated, idempotent schema migrations on app upgrade and automatically purges synced records and cached images older than 28 days to prevent device storage exhaustion. Signed in-app release distribution streamlines fleet-wide rollouts.

---

## 5. Technology Stack

| Architectural Layer | Technologies Used | Purpose in the Platform |
| :--- | :--- | :--- |
| **Mobile Application Shell** | **.NET 8 MAUI Blazor Hybrid**, **Profiled AOT** | Unified C#/Razor field UI running inside native mobile containers with fast startup |
| **Native Hardware & Vision** | **AndroidX CameraX**, **Google ML Kit**, **Barcode Scanner** | In-process 4:3 hardware capture, automated waybill document scanning, and fast guide scanning |
| **Offline Persistence & Sync** | **Embedded SQLite**, **AndroidX WorkManager**, **FCM** | Zero-signal local queuing, self-migrating schema, silent route delta sync, and OS-managed retries |
| **Backend API & Security** | **ASP.NET Core 8 Web API**, **JWT Bearer**, **BCrypt**, **Rate Limiting** | Multi-version REST gateway, SAS orchestration, SHA-256 idempotency, and structured logging |
| **Cloud Storage & Telemetry** | **Azure Blob Storage (SAS)**, **Azure Cosmos DB (MongoDB API)** | Direct-to-cloud media streaming, signed OTA releases, and real-time Change Stream event emission |

---

## 6. Operational Improvements & Measurable Impact

- **Eliminated Cellular Upload Timeouts:** Moving from Base64 API uploads to direct-to-cloud SAS streaming cut final commit payloads to **under 2 KB of JSON**, eliminating timeout failures on weak 2G/3G networks.
- **Instant Field Capture UX (`0ms` Perceived Lag):** Embedded CameraX with frozen-frame preview, 50% lower bitmap RAM consumption, and background single-flight GPS pre-warming removed the 3–8 second freeze per delivery stop.
- **100% Idempotent Offline-to-Cloud Recovery:** Local partial-upload checkpointing combined with server-side SHA-256 deduplication guaranteed zero lost evidence and zero duplicate delivery records across unstable routes.
- **Higher Dock Accuracy & Downstream Automation:** Pre-flight route audits cut misloaded and forgotten packages at the warehouse dock, while every synced delivery automatically triggers downstream ERP status updates and ePOD PDF synthesis within seconds.

---

[Back to Portfolio](../../index.md)

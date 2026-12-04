---
layout: default
title: "Voyager Commercial ERP: Enterprise B2B Campaign & Cloud Manifest Platform"
lang: en
ref: commercial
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

# Voyager Commercial ERP: Enterprise B2B Campaign & Cloud Manifest Platform

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Published</span>
      <span class="project-meta-value">April 2025</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Role</span>
      <span class="project-meta-value">Full-Stack .NET Architect &amp; Systems Engineer</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Domain</span>
      <span class="project-meta-value">B2B Commercial Operations, Campaign Project Governance &amp; Automated Cloud Manifest Provisioning</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Technology Stack</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 Core (C#)</span>
      <span class="tech-badge">Blazor Interactive Server</span>
      <span class="tech-badge">Radzen Blazor UI</span>
      <span class="tech-badge">ASP.NET Core 8 Web API</span>
      <span class="tech-badge">ASP.NET Core Identity (Bearer)</span>
      <span class="tech-badge">Dapper &amp; Entity Framework Core</span>
      <span class="tech-badge">PostgreSQL 16 (JSONB)</span>
      <span class="tech-badge">ClosedXML (In-Memory OpenXML)</span>
      <span class="tech-badge">Microsoft Graph API &amp; Entra ID</span>
      <span class="tech-badge">Docker &amp; Nginx</span>
    </div>
  </div>
</div>

![Voyager Commercial Architecture Overview](/images/systems/commercial_cover.png)

---

## Executive Summary

In B2B logistics and distribution, every nationwide shipping campaign begins in the commercial department—defining corporate clients, brands, authorized service levels, delivery schedules, suppliers, retail destinations, and account executives. When commercial agreements are translated into operational spreadsheets manually, organizations face mismatched project identifiers, broken handoffs over email, and delayed warehouse onboarding.

To connect commercial sales directly to downstream warehouse execution, I architected and built **Voyager Commercial ERP**: a containerized, 4-layer **.NET 8** enterprise platform backed by **PostgreSQL 16** and **Microsoft SharePoint (Graph API)**. The moment a commercial executive registers a new campaign, the platform atomically persists the full relational and `JSONB` campaign structure, synthesizes a standardized Excel manifest entirely in memory with embedded machine-readable metadata, authenticates via **Microsoft Entra ID (OAuth2)**, and publishes the workbook straight into the corporate SharePoint workspace—automatically feeding downstream logistics ETL pipelines.

---

## 1. Operational Problems Solved & Business Value

### 1.1 Closing the Gap Between Commercial Sales & Logistics Execution
Previously, commercial executives configured client agreements separately from warehouse operations, emailing ad-hoc Excel files that frequently lacked canonical project codes or authorized service metadata. Voyager turns campaign registration into a single atomic workflow: generating the official project identifier and provisioning the standardized operational manifest automatically in cloud storage.

### 1.2 Centralized B2B Master Data Governance
Fragmented spreadsheets across clients, brands, retail destinations, suppliers, and commercial agents create inconsistent reporting and billing disputes. The platform unifies seven operational modules (**Campaign Projects**, **Corporate Clients**, **Brands**, **Suppliers**, **Commercial Agents**, **Retail Stores**, and **Executive Reports**) behind a single source of truth with strict relational integrity.

### 1.3 Machine-Readable Cloud Manifests Without Manual Formatting
Downstream automated logistics pipelines need structured metadata—client, brand, campaign code, schedule type, and authorized service tier—embedded reliably inside every workbook. Voyager constructs clean OpenXML workbooks purely in RAM and injects structured metadata directly into the document's internal OpenXML properties so both human coordinators and automated ingestion workers read the exact same canonical specification.

### 1.4 Full User Attribution & High-Speed Historical Reporting
Every write operation attributes changes directly to the authenticated user's cryptographic token claim, guaranteeing immutable audit trails across campaign status transitions. Meanwhile, server-side paginated querying inside PostgreSQL keeps multi-criteria filtering, sorting, and search responsive even across large multi-year campaign histories.

---

## 2. Four-Layer System Architecture

The platform enforces clean separation of concerns across Presentation, REST API & Identity, Data Access & Cloud Provisioning, and Persistence layers running inside an isolated multi-container Docker Compose topology:

```mermaid
flowchart TB
    subgraph Presentation["1. Presentation Layer (Interactive Web Portal)"]
        Proxy["Embedded Reverse Proxy (Nginx)<br/>WebSocket & SignalR Circuit Persistence"]
        BlazorUI["Blazor Interactive Server (.NET 8 + Radzen UI)<br/>• 7 B2B Modules: Projects, Clients, Brands, Suppliers, Agents, Stores & Reports<br/>• Server-Side Paginated Grids & Real-Time Validation"]
    end

    subgraph SecurityAPI["2. Application API & Identity Layer"]
        RestAPI["RESTful Domain API (ASP.NET Core 8)<br/>OpenAPI Specification & Claim-Based Authorization"]
        Identity["Stateless Identity Provider<br/>ASP.NET Core Identity Bearer Tokens & Role Governance"]
    end

    subgraph DomainData["3. Data Access, Document & Cloud Integration Layer"]
        DataAccess["Hybrid Data Access Engine<br/>• Dapper + PostgreSQL Stored Functions (High-Speed Read/Write)<br/>• EF Core Dedicated to Identity & Security Store"]
        ManifestGen["Zero-Disk OpenXML Manifest Synthesizer (ClosedXML)<br/>In-Memory Workbook Creation & Embedded JSON Metadata"]
        CloudSync["Enterprise Cloud Connector<br/>Microsoft Entra ID (OAuth2) & Microsoft Graph API"]
    end

    subgraph Persistence["4. Persistence & Enterprise Cloud"]
        Postgres[("PostgreSQL 16<br/>• Normalized B2B Catalogs & Status History<br/>• Transactional JSONB Campaign Ingestion<br/>• Identity & Audit Store")]
        SharePoint[("Microsoft SharePoint & Entra ID<br/>• Corporate Operational Document Drive<br/>• Upstream Trigger for Logistics ETL Pipelines")]
    end

    Proxy -->|"WebSocket Upgrade"| BlazorUI
    BlazorUI -->|"Authenticated API Requests"| RestAPI
    RestAPI <-->|"Token Validation & User Claim Extraction"| Identity
    Identity --> Postgres

    RestAPI --> DataAccess
    DataAccess -->|"Atomic Stored Functions"| Postgres
    DataAccess -->|"Trigger Manifest Creation"| ManifestGen
    ManifestGen -->|"In-Memory Byte Stream"| CloudSync
    CloudSync -->|"OAuth2 Token & Cloud Upload"| SharePoint
```

---

## 3. Automated Campaign-to-SharePoint Provisioning Workflow

When a commercial executive submits a new B2B campaign, transactional persistence and cloud document provisioning execute seamlessly in a single coordinated flow:

```mermaid
sequenceDiagram
    autonumber
    actor Executive as Commercial Executive
    participant Web as Blazor Interactive Portal
    participant API as Enterprise REST API (.NET 8)
    participant Data as Data & Document Layer
    participant PG as PostgreSQL 16
    participant Entra as Microsoft Entra ID
    participant SharePoint as Microsoft SharePoint (Graph API)

    Executive->>Web: Submits New B2B Campaign Configuration
    Web->>API: Sends Authenticated Campaign Request (Bearer Token)
    API->>API: Validates Token & Extracts Authenticated User Identity
    API->>Data: Dispatches Transactional Campaign Creation

    Data->>PG: Executes Atomic JSONB Ingestion & Relational Unpacking
    PG-->>Data: Commits Campaign & Returns Canonical Project ID

    Note over Data: Zero-Disk In-Memory OpenXML Synthesis (RAM Stream)
    Data->>Data: Builds Formatted Excel Manifest & Embeds Internal Metadata

    Data->>Entra: Requests OAuth2 Service Access Token (Client Credentials)
    Entra-->>Data: Issues Scoped Microsoft Graph Token

    Data->>SharePoint: Streams In-Memory Workbook to Corporate Operational Drive
    SharePoint-->>Data: Confirms Cloud Provisioning (Ready for Warehouse & ETL)

    Data-->>API: Returns Provisioning Confirmation
    API-->>Web: Confirms Campaign Registration
    Web-->>Executive: Displays Active Project ID & Status
```

---

## 4. Infrastructure, Security & Architectural Highlights

- **Hybrid Persistence Strategy (Dapper + EF Core):** Rather than forcing a single data-access tool everywhere, the architecture uses **Entity Framework Core** strictly where it excels (ASP.NET Core Identity user/role management) while executing all operational queries and complex `JSONB` campaign inserts through **Dapper** and pre-compiled PostgreSQL stored functions—achieving sub-10ms query execution without ORM change-tracking overhead.
- **Zero-Disk In-Memory Document Synthesis:** Constructing `.xlsx` manifests entirely inside memory streams and streaming raw bytes directly to Microsoft Graph eliminates temporary file cleanup, container disk bloat, and file-locking contention under concurrent usage.
- **Resilient Real-Time WebSockets Across Corporate Networks:** Pairing **Blazor Interactive Server** with an embedded **Nginx** proxy configured for explicit HTTP-to-WebSocket upgrades keeps interactive SignalR sessions stable behind corporate firewalls.
- **Hardened Container Execution:** Multi-stage Docker builds strip SDK tooling from final runtime images, run the web tier under an unprivileged non-root Linux user, enforce database readiness health checks before service startup, and isolate all services inside a private container bridge network.
- **Stateless Bearer Security & Audit Accountability:** Cryptographically validated Bearer tokens provide consistent authentication across the web portal and external API clients while passing verified operator identities down into every transactional database mutation.

---

## 5. Technology Stack

| Architectural Layer | Technologies Used | Purpose in the Platform |
| :--- | :--- | :--- |
| **Web Presentation** | **.NET 8 Blazor Interactive Server**, **Radzen Blazor**, **SignalR** | Desktop-grade B2B grids, modal campaign workflows, and centralized server-side UI state |
| **REST API & Auth** | **ASP.NET Core 8 Web API**, **ASP.NET Core Identity (Bearer)**, **OpenAPI** | Stateless authentication, claim-based user attribution, and structured domain APIs |
| **Data Access Layer** | **Dapper**, **Npgsql**, **Entity Framework Core** | High-speed parameterized stored functions, `JSONB` unpacking, and Identity persistence |
| **Document & Cloud Sync** | **ClosedXML (OpenXML)**, **Microsoft Graph API**, **Microsoft Entra ID** | Zero-disk Excel manifest generation with embedded metadata and automated SharePoint upload |
| **Database Engine** | **PostgreSQL 16 (Alpine)** | Relational B2B catalogs, transactional `JSONB` payloads, and server-side paginated filtering |
| **Infrastructure & Proxy** | **Docker**, **Docker Compose**, **Nginx** | Multi-stage hardened containers, non-root runtime, WebSocket proxying, and health checks |

---

## 6. Operational Improvements & Measurable Impact

- **End-to-End Commercial-to-Logistics Automation:** Eliminated manual Excel template creation and email handoffs between sales executives and logistics coordinators, cutting campaign launch time from manual coordination to seconds.
- **Seamless Downstream ETL Integration:** Every generated SharePoint manifest arrives pre-tagged with standardized headers and embedded metadata, ensuring clean ingestion by downstream warehouse and tracking pipelines.
- **Zero Filesystem Contention:** 100% RAM-based OpenXML synthesis and cloud streaming eliminated disk I/O bottlenecks and temporary file buildup inside containers.
- **Sub-10ms Server-Side Filtering:** Pushing multi-criteria search, sorting, and pagination into optimized PostgreSQL stored functions kept executive grids instantaneous across large campaign datasets.

---

[Back to Portfolio](../../index.md)

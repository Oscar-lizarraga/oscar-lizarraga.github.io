---
layout: default
title: "Enterprise HR, Fleet Licensing & Document Compliance Platform"
lang: en
ref: hr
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

# Enterprise HR, Fleet Licensing & Document Compliance Platform

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Published</span>
      <span class="project-meta-value">July 2024</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Role</span>
      <span class="project-meta-value">Lead .NET Full-Stack Architect</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Domain</span>
      <span class="project-meta-value">Workforce Lifecycle Management, Fleet Driver License Auditing, Private Cloud Document Vault &amp; Automated PDF Dossiers</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Technology Stack</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 Core (C#)</span>
      <span class="tech-badge">Blazor WebAssembly (PWA)</span>
      <span class="tech-badge">Radzen Blazor UI</span>
      <span class="tech-badge">ASP.NET Core 8 Web API</span>
      <span class="tech-badge">QuestPDF</span>
      <span class="tech-badge">SixLabors.ImageSharp</span>
      <span class="tech-badge">Dapper &amp; PostgreSQL 16</span>
      <span class="tech-badge">DbUp Automated Migrations</span>
      <span class="tech-badge">Azure Blob Storage (SAS)</span>
      <span class="tech-badge">xUnit Integration Testing</span>
      <span class="tech-badge">Docker &amp; Nginx</span>
    </div>
  </div>
</div>

![Enterprise HR Platform Architecture Overview](/images/systems/hr_cover.png)

---

## Executive Summary

Logistics and transportation companies operate under strict legal and operational compliance requirements for their workforce—especially federal fleet drivers. Managing multi-stage employee onboarding, monitoring commercial driver license expiration dates, protecting sensitive identity and payroll records, and assembling auditable employee dossiers (*Hojas de Vida*) manually across shared folders creates high regulatory risk.

To centralize and automate workforce governance, I architected and built an **Enterprise HR & Fleet Compliance Platform** in **.NET 8**. The containerized solution pairs an installable **Blazor WebAssembly Progressive Web App (PWA)** with an **ASP.NET Core 8 REST API**, **PostgreSQL 16** with automated **DbUp** schema migrations, **SixLabors.ImageSharp** portrait optimization, **Azure Blob Storage** ephemeral **SAS** document access, real-time **QuestPDF** vector dossier synthesis, and a **7-suite automated xUnit integration test harness**.

---

## 1. Operational Problems Solved & Business Value

### 1.1 Eliminating Incomplete Hiring & Onboarding Gaps
Onboarding logistics personnel spans five required compliance areas: core employee profile, demographic details, Mexican government and fiscal identifiers (CURP, RFC, social security, housing fund), payroll/banking details, and mandatory legal documents. Rather than relying on manual HR spreadsheets, database-driven compliance checks continuously evaluate every active employee (automatically excluding archived departures) and surface exact missing steps and missing documents directly on the HR dashboard.

### 1.2 Proactive Fleet Driver License Expiration Auditing
Allowing a commercial fleet operator to drive with an expired federal license exposes the company to legal liability, fines, and insurance invalidation. Dedicated fleet licensing workflows continuously monitor active commercial licenses, highlight upcoming expirations in advance, and support controlled license renewals and deactivations.

### 1.3 Zero-Exposure Private Document Vault
Storing employee identification scans, contracts, and fiscal certificates on open file shares or public cloud URLs introduces severe privacy risks. All compliance files are stored in private **Azure Blob Storage** containers and accessed strictly through **ephemeral, read-only Shared Access Signature (SAS)** tokens minted dynamically per authenticated request.

### 1.4 Sub-Second Auditable Employee Dossiers (*Hoja de Vida*)
Preparing printable personnel files for corporate or regulatory audits used to require manually gathering photos, HR spreadsheets, and scanned documents. The platform generates clean vector **PDF dossiers** in memory on demand—embedding the optimized employee portrait, full compliance summary, and **clickable time-limited cloud links** next to every verified document so auditors can inspect original certificates directly from the PDF.

### 1.5 Accent-Insensitive Workforce Search & Heavy Portrait Optimization
- **Diacritic-Tolerant Search:** Leverages PostgreSQL's native accent-folding search (`unaccent`) so HR teams can find names like *Hernández*, *Gómez*, or *León* effortlessly regardless of accent marks.
- **Automated Dual-Resolution Portraits:** Eliminates slow directory loading caused by raw multi-megabyte transparent PNG uploads by automatically archiving the master image while synthesizing a uniform, white-background `300x300` JPEG thumbnail for grids and PDF reports.

---

## 2. System Architecture

The platform runs as a decoupled, containerized solution separating the static client-side PWA, stateless API, relational database, cloud vault, and local network storage:

```mermaid
flowchart TB
    subgraph Client["1. Client Presentation Layer (Blazor WebAssembly PWA)"]
        PWA["Installable Progressive Web App (.NET 8 WASM + Radzen UI)<br/>• Multi-Step Employee Onboarding & Departures<br/>• Fleet Driver License Expiration Monitor<br/>• Real-Time Missing Steps & Document Auditor"]
    end

    subgraph CoreAPI["2. Application API, Security & Document Synthesis"]
        RestAPI["ASP.NET Core 8 REST API<br/>Role-Based Authorization & Stateless JWT Security"]
        Migrator["Automated Startup Schema Migrator (DbUp)<br/>Transactional Embedded SQL Upgrades"]
        PdfEngine["Vector PDF Dossier Engine (QuestPDF)<br/>On-Demand Hoja de Vida with Hyperlinked Evidence"]
    end

    subgraph Services["3. Data Access, Media & Cloud Integration Layer"]
        DataLayer["High-Speed Data Access (Dapper + PostgreSQL)<br/>Stored Compliance Functions & Accent-Insensitive Search"]
        MediaPipe["Dual-Resolution Portrait Processor (ImageSharp)<br/>Archival Master + White-Canvas 300x300 JPEG Thumbnail"]
        CloudSign["Dynamic Cloud SAS Signer & Excel Reporter<br/>Ephemeral Read-Only Document URLs & Compliance Exports"]
    end

    subgraph Storage["4. Hybrid Persistence & Storage"]
        Postgres[("PostgreSQL 16<br/>Workforce Ledger, Soft-Deleted Departures,<br/>Compliance Functions & Audit Logs")]
        BlobVault[("Azure Blob Storage (Private Vault)<br/>Employee Portraits & Compliance Certificates")]
        LanShare[("On-Premise Network File Share (SMB)<br/>Local Corporate Document Exchange")]
    end

    PWA -->|"HTTPS + JWT Bearer"| RestAPI
    RestAPI -->|"Boot-Time Schema Verification"| Migrator
    Migrator --> Postgres

    RestAPI --> PdfEngine
    RestAPI --> DataLayer
    RestAPI --> MediaPipe
    RestAPI --> CloudSign

    PdfEngine --> DataLayer
    PdfEngine --> BlobVault
    DataLayer --> Postgres
    MediaPipe --> BlobVault
    CloudSign --> BlobVault
    RestAPI -.->|"Internal Network Exchange"| LanShare
```

---

## 3. On-Demand Auditable PDF Dossier Workflow

Generating a complete employee compliance dossier combines relational data, optimized media, dynamic cryptographic cloud signing, and pure-memory vector rendering:

```mermaid
sequenceDiagram
    autonumber
    actor Auditor as HR Manager / Compliance Auditor
    participant PWA as Blazor WASM Portal
    participant API as HR REST API (.NET 8)
    participant PG as PostgreSQL 16
    participant Blob as Azure Blob Storage (Private)
    participant PDF as QuestPDF Vector Engine

    Auditor->>PWA: Requests Printable Employee Dossier (Hoja de Vida)
    PWA->>API: Sends Authenticated Dossier Request (JWT Bearer)
    API->>PG: Fetches Consolidated Profile, IDs, Payroll & Document Status
    PG-->>API: Returns Active Workforce Record & Verified Document Flags

    API->>Blob: Retrieves Optimized 300x300 Portrait Thumbnail
    Blob-->>API: Returns Compact JPEG Bytes

    loop For Every Verified Compliance Document
        API->>API: Signs Ephemeral Read-Only Azure SAS Verification Link
    end

    Note over API,PDF: Pure In-Memory Vector PDF Composition
    API->>PDF: Renders Header, Portrait, Profile Grid & Clickable Evidence Table
    PDF-->>API: Streams Compiled Vector PDF
    API-->>PWA: Delivers Printable PDF File
    PWA-->>Auditor: Opens Dossier with One-Click Cloud Document Verification
```

---

## 4. Infrastructure, Security & Quality Assurance

- **Containerized Multi-Tier Topology:** Orchestrated via Docker Compose isolating the Nginx-served Blazor WebAssembly static bundle, the .NET 8 API runtime, and PostgreSQL 16 within a dedicated private bridge network, alongside controlled integration with an on-premise SMB network volume for local document exchange.
- **Zero-Touch Database Migrations:** Embedded SQL upgrade scripts execute automatically and transactionally via **DbUp** before the API begins serving traffic, eliminating manual schema drift across staging and production deployments.
- **Role-Based Stateless Security:** Enforces JWT Bearer authentication with role-based authorization across sensitive payroll, personal identification, departure, and compliance modules.
- **Continuous Regression Testing:** Includes an automated **7-suite xUnit + WebApplicationFactory integration test harness** validating authentication flows, department administration, document compliance rules, fleet license expiration logic, executive reporting, and accent-insensitive employee search before release.

---

## 5. Technology Stack

| Architectural Layer | Technologies Used | Purpose in the Platform |
| :--- | :--- | :--- |
| **Client Web App** | **.NET 8 Blazor WebAssembly (PWA)**, **Radzen Blazor** | Responsive, installable HR SPA with guided onboarding and fleet compliance dashboards |
| **Backend API & Security** | **ASP.NET Core 8 Web API**, **ASP.NET Core Identity**, **JWT Bearer** | Stateless role-based security, compliance endpoints, and audit logging |
| **Data & Migrations** | **PostgreSQL 16**, **Dapper**, **DbUp** | Accent-insensitive search, compliance stored functions, and zero-touch schema migrations |
| **Document & Image Engines** | **QuestPDF**, **SixLabors.ImageSharp**, **ClosedXML** | Sub-second vector PDF dossiers, dual-resolution portrait optimization, and Excel exports |
| **Hybrid Storage & Cloud** | **Azure Blob Storage (SAS)**, **On-Premise SMB Share** | Private cloud vault with time-limited signed access plus local LAN document integration |
| **Infrastructure & QA** | **Docker**, **Docker Compose**, **Nginx**, **xUnit** | Containerized deployment, TLS web hosting, and 7 automated integration test suites |

---

## 6. Operational Improvements & Measurable Impact

- **100% Onboarding & Fleet License Visibility:** Automated missing-step and missing-document audits replaced manual HR checklist tracking and prevented fleet drivers with expired licenses from being dispatched.
- **Sub-Second Vector Dossier Generation:** Replacing slow browser-based report builders with **QuestPDF** and pre-sized **ImageSharp** portraits reduced *Hoja de Vida* compilation to milliseconds with compact, print-ready output.
- **Zero-Exposure Sensitive File Governance:** All personal identification and fiscal documents stay strictly private inside cloud storage, accessible only via short-lived, read-only SAS tokens.
- **Predictable Releases & Regression Safety:** Startup **DbUp** migrations paired with **7 automated xUnit integration suites** ensured safe, repeatable database and API deployments.

---

[Back to Portfolio](../../index.md)

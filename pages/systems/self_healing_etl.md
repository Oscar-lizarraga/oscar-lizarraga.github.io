---
layout: default
title: "Logistics ETL Pipeline with Self-Healing AI Remediation"
lang: en
ref: etl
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

# High-Throughput Logistics ETL with Self-Healing AI Remediation

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Published</span>
      <span class="project-meta-value">July 2026</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Role</span>
      <span class="project-meta-value">Backend &amp; Cloud Architect / Systems Engineer</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Domain</span>
      <span class="project-meta-value">Supply Chain Data Engineering, Automated Manifest Ingestion &amp; Applied AI</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Technology Stack</span>
    <div class="project-stack-list">
      <span class="tech-badge">Go (Golang)</span>
      <span class="tech-badge">PostgreSQL (Binary Copy Streaming)</span>
      <span class="tech-badge">Azure AI Foundry (LLMs)</span>
      <span class="tech-badge">Microsoft Graph API (SharePoint)</span>
      <span class="tech-badge">Excelize (OpenXML Engine)</span>
      <span class="tech-badge">Docker &amp; Alpine Linux</span>
    </div>
  </div>
</div>

---

## Executive Summary

Enterprise logistics operations depend on high-volume shipment manifests submitted daily by corporate clients and regional operators as Excel spreadsheets. In real-world operations, human editing introduces frequent schema anomalies—shifted header rows, misspelled column names, missing required status columns, and ambiguous labels—that break rigid ETL pipelines and stall warehouse dispatch until engineers manually intervene.

To eliminate ingestion bottlenecks while controlling AI inference costs, I designed and built an **autonomous, dual-speed ETL microservice in Go** backed by **PostgreSQL**, **Microsoft SharePoint (Graph API)**, and **Azure AI Foundry**. Compliant spreadsheets flow through a pure-Go binary streaming fast path at **over 10,000 records/sec** with zero AI cost. When schema drift is detected, a cognitive AI fallback diagnoses the layout, physically repairs the spreadsheet in memory, writes the normalized version back to cloud storage preserving version history, and ingests the clean dataset atomically—achieving **99.8% hands-free ingestion**.

---

## 1. Operational Problems Solved & Business Value

### 1.1 Fragile Ingestion Pipelines Under Human Schema Drift
Conventional data pipelines assume fixed column names and rigid row offsets. Whenever a client adds extra title rows, renames a header, or deletes a tracking status column, the entire shipment batch fails to import—delaying label generation, route assignment, and customer visibility.

### 1.2 Prohibitive Cost & Latency of "AI-Always" Pipelines
Sending every spreadsheet row through a Large Language Model is slow, expensive, and unnecessary when the vast majority of files already conform to the standard format. Separating deterministic high-speed ingestion from selective cognitive repair delivers AI resilience at a fraction of the compute and token cost.

### 1.3 Domain Ambiguity in National Logistics Manifests
A recurring source of automated parsing errors in Mexican logistics is semantic confusion between **geographic federal states** (such as *Morelos*, *Veracruz*, *Puebla*, or *Guerrero*) and **operational delivery statuses** (*Delivered*, *In Transit*, *Incident*). Embedding domain-specific few-shot semantic rules into the AI diagnostic layer prevents cross-mapping errors and preserves strict data fidelity.

### 1.4 Destructive File Handling & Lost Auditability
Simply patching bad data inside temporary memory leaves the broken source file untouched in cloud storage, forcing the pipeline to fail or invoke AI repeatedly on every subsequent sync pass. By physically repairing the workbook in memory and updating it **in-place** in SharePoint, the system preserves document links, sharing permissions, and native **Version History** so auditors can compare original and repaired files with one click.

---

## 2. Dual-Speed System Architecture

The microservice implements an **Asynchronous Dual-Path Architecture** that pairs deterministic streaming throughput with bounded, auditable AI remediation:

```mermaid
flowchart TD
    Cloud["Corporate Cloud Storage (SharePoint)<br/>Incremental Change Feed"] --> Worker["Go Ingestion Worker<br/>Concurrent Stream Processor"]
    Worker --> Validate{"Schema & Header<br/>Validation"}

    Validate -- "Valid Schema (95% Traffic)" --> FastPath["Fast-Path Native Ingestion<br/>Streaming XML Reader + Binary Bulk Copy"]
    FastPath --> Postgres[("PostgreSQL Database<br/>ACID Transactional Commit")]

    Validate -- "Schema Drift / Missing Fields (5% Traffic)" --> AIEngine["Cognitive AI Remediation Engine<br/>Azure AI Foundry (Structured JSON Output)"]
    AIEngine --> Fixable{"Can Layout Be<br/>Safely Repaired?"}

    Fixable -- "Yes (Fixable)" --> Repair["In-Memory Workbook Restructuring<br/>• Align displaced header rows<br/>• Canonicalize misspelled headers<br/>• Synthesize missing status columns"]
    Repair --> FastPath
    Repair --> CloudSync["In-Place Cloud Update<br/>Preserves Permissions & Version History"]
    Repair --> Audit["Structured Compliance Audit Log<br/>Diagnostic Rationale & Column Mapping"]

    Fixable -- "No (Unrecoverable File)" --> Alert["Automated Operations Alerting<br/>Structured Error Log & Email Notification"]
```

---

## 3. Core Architectural Mechanisms

### 3.1 Dual-Path Execution Model (Speed + Token Efficiency)
- **Fast Path (~95% of files):** Uses low-memory streaming spreadsheet iterators and PostgreSQL's native binary bulk-copy protocol to ingest 5,000–10,000 shipment records in **under 50 milliseconds**, consuming zero LLM tokens.
- **Cognitive Fallback (~5% anomalous files):** Triggers only when mandatory columns (such as tracking identifier, branch, destination address, or delivery status) are displaced, misspelled, or absent. Rather than uploading the entire file to an LLM, the service sends only a compact statistical sample of top rows and enforces a strict JSON schema response for deterministic execution.

### 3.2 Physical In-Memory Spreadsheet Repair
When the AI diagnostic layer confirms a file is repairable, the Go service executes structural repairs purely in RAM without touching local disk:
- **Vertical Table Alignment:** Automatically removes extraneous blank or decorative rows above displaced headers to align data cleanly to the canonical manifest layout.
- **Header Canonicalization:** Corrects typos and non-standard naming variations directly inside the workbook header cells.
- **Synthetic Column Provisioning:** When a client omits the delivery status column entirely, the engine appends the required column cleanly at the rightmost boundary and populates default initial operational statuses across active rows.

### 3.3 Non-Destructive In-Place Cloud Synchronization
Once repaired, the normalized workbook is streamed back over **Microsoft Graph API** directly onto the existing cloud document item. Updating the file in-place preserves permanent document IDs and corporate sharing permissions, logs a transparent snapshot in SharePoint's native Version History, and ensures future delta syncs pass immediately through the sub-50ms Fast Path.

### 3.4 Full Compliance Audit Trail & Transactional Safety
- **Atomic Database Commits:** Every manifest ingestion runs inside an ACID PostgreSQL transaction; if any validation or database error occurs, the batch rolls back cleanly with zero partial imports.
- **Structured AI Governance:** Every automated repair stores structured JSONB metadata recording the file identifier, detected layout offset, applied column mapping, and diagnostic rationale—surfaced in administrative dashboards with clear remediation badges for compliance review.

---

## 4. Infrastructure, Security & Deployment

- **Ultra-Light Container Footprint:** Compiled via multi-stage Docker builds into a minimal Alpine Linux runtime image (~25 MB), minimizing attack surface, cold-start time, and memory consumption.
- **Enterprise Identity & Zero Hardcoded Secrets:** Authenticates with Microsoft SharePoint, Outlook alerting, and Azure AI Foundry using managed OAuth2 / Microsoft Entra ID service credentials injected strictly via runtime environment configuration.
- **Graceful Escalation:** Files that cannot be safely reconstructed without risking business-data corruption are quarantined from ingestion and trigger automated notifications to operations and engineering teams with diagnostic context.

---

## 5. Technology Stack

| Architectural Layer | Technologies Used | Purpose in the Platform |
| :--- | :--- | :--- |
| **Core Ingestion Engine** | **Go (Golang)** | High-concurrency background workers, low-memory streaming buffers, and deterministic workbook repair |
| **Transactional Persistence** | **PostgreSQL**, **`pgx` Binary Copy Protocol** | ACID transactional guarantees, ultra-fast bulk ingestion (>10,000 rows/sec), and JSONB audit telemetry |
| **Cognitive AI Layer** | **Azure AI Foundry (LLM Inference)** | Schema-drift diagnosis, domain-specific disambiguation, and strict JSON-schema structured outputs |
| **Cloud Collaboration & Alerts** | **Microsoft Graph API**, **Microsoft Entra ID** | SharePoint incremental Change Feed polling, in-place workbook updates, and automated incident emails |
| **Spreadsheet Processing** | **Excelize (OpenXML)** | Pure-memory `.xlsx` parsing, row alignment, header normalization, and synthetic column creation |
| **Infrastructure & Packaging** | **Docker**, **Docker Compose**, **Alpine Linux** | Multi-stage minimal micro-containers (~25 MB) for reliable horizontal scaling |

---

## 6. Operational Improvements & Measurable Impact

- **99.8% Zero-Touch Ingestion:** Virtually eliminated manual engineering tickets and operational delays caused by malformed or shifted client manifests.
- **Over 95% AI Token Savings:** Restricting LLM inference strictly to anomalous files and compact row samples reduced AI operating costs by more than 95% compared to naive AI-first pipelines.
- **Sub-Second Remediation & Ingestion:** Standard files ingest in **<50ms**, while complex AI-remediated spreadsheets complete diagnosis, structural repair, cloud version update, and database commit in **under 1.5 seconds**.
- **Self-Cleaning Source Data:** Updating files in-place means malformed spreadsheets are healed once and never consume AI compute again on subsequent updates.

---

[Back to Portfolio](../../index.md)

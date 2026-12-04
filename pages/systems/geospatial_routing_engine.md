---
layout: default
title: "Self-Hosted Geospatial Cartography, Routing & VRP Fleet Optimizer"
lang: en
ref: geospatial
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

# Self-Hosted Geospatial Cartography, Routing & VRP Fleet Optimizer

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Published</span>
      <span class="project-meta-value">September 2026</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Role</span>
      <span class="project-meta-value">Geospatial Infrastructure &amp; Operations Research Architect</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Domain</span>
      <span class="project-meta-value">WebGL Vector Cartography, National Street-Level Routing &amp; Capacitated Vehicle Routing Problem with Time Windows (CVRPTW)</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Technology Stack</span>
    <div class="project-stack-list">
      <span class="tech-badge">TileServer GL</span>
      <span class="tech-badge">OSRM (Open Source Routing Machine)</span>
      <span class="tech-badge">VROOM (CVRPTW Solver)</span>
      <span class="tech-badge">OpenMapTiles (MBTiles / Vector PBF)</span>
      <span class="tech-badge">MapLibre GL JS (WebGL)</span>
      <span class="tech-badge">Leaflet.js</span>
      <span class="tech-badge">Nginx (HTTP/2 &amp; Edge Caching)</span>
      <span class="tech-badge">Docker Compose &amp; TLS Automation</span>
    </div>
  </div>
</div>

![Geospatial & VRP Fleet Optimization Overview](/images/systems/maps_cover.png)

---

## Executive Summary

High-volume last-mile logistics operations execute tens of thousands of map renders, distance-matrix evaluations, and multi-stop route optimizations every day. Relying on commercial mapping APIs at that scale creates steep per-request costs, restrictive rate limits, and external vendor dependencies that can stall daily dispatch planning.

To achieve **full operational independence at $0/month in third-party mapping API fees**, I architected and deployed a **100% self-hosted geospatial and route-optimization platform** running on containerized Linux infrastructure. The system unifies three specialized open-source engines behind an edge-cached reverse proxy: **TileServer GL** for 60 FPS GPU-accelerated vector cartography across Mexico, **OSRM** for real-world street routing and $N \times M$ travel-time matrices, and **VROOM** for combinatorial fleet optimization handling up to **200 vehicles and 1,000 stops per batch**.

---

## 1. Operational Problems Solved & Business Value

National parcel and freight dispatch teams face four recurring bottlenecks when scaling fleet operations:

### 1.1 Eliminating Runaway Commercial Mapping & Matrix API Costs
Commercial cloud providers charge separately for every map load, turn-by-turn route, and distance-matrix cell—causing monthly bills to explode when evaluating hundreds of stop combinations per dispatch cycle. Hosting the entire national road graph and vector cartography locally removes variable usage fees and unlocks unlimited route simulations and re-optimizations.

### 1.2 Eliminating Manual Route Planning & Inefficient Zig-Zag Trips
Manual dispatch planning relies on dispatcher intuition, often producing overlapping vehicle territories, unnecessary mileage ("bow-tie" crossing routes), and missed delivery windows. The combinatorial **CVRPTW** solver evaluates real road distances and durations to automatically sequence stops, balance fleet utilization, and avoid self-intersecting trajectories.

### 1.3 Enforcing Real-World Logistics Constraints at Optimization Time
Academic shortest-path algorithms fail in commercial transport because they ignore physical and regulatory realities. The optimization layer natively models:
- **Multi-Dimensional Vehicle Capacities:** Matches shipment weight and cubic volume against each vehicle's payload limits.
- **Equipment & Fleet Skills:** Assigns specialized jobs only to qualified units (e.g., refrigerated cargo, hydraulic liftgates, or dedicated regional fleets).
- **Customer Time Windows & Stop Priorities:** Respects strict receiving appointments, service unloading durations, and priority tiers.
- **Driver Meal Breaks & Multi-Day Highway Overnight Stays (*Pernoctas*):** Embeds mandatory rest periods and overnight hotel stops directly into long-haul inter-city schedules so ETAs remain legally and operationally realistic.
- **Pickup-After-Delivery Sequencing:** Schedules reverse logistics pickups after deliveries whenever possible so trucks avoid hauling extra payload across the full route.

### 1.4 High-Bandwidth Map Lag on Dispatch Consoles
Traditional raster map tiles transmit heavy image files on every zoom and pan, slowing down live fleet dashboards. Moving to compressed binary **Vector Tiles** rendered directly on the client's GPU delivers smooth 60 FPS navigation while dramatically cutting server egress and bandwidth consumption.

---

## 2. System Architecture

The platform isolates heavy cartographic rendering and combinatorial optimization workloads from transactional ERP services through a layered, containerized architecture:

```mermaid
flowchart TB
    subgraph Clients["1. Operational & Consumer Layer"]
        DispatchUI["Fleet Dispatch & Monitoring Portals<br/>MapLibre GL JS (60 FPS WebGL) & Leaflet"]
        LegacyClients["Mobile & Standard Map Viewers<br/>High-DPI Raster Tile Fallback"]
        PlanningServices["Route Planning & Analytics Services<br/>Batch Fleet Optimization & ETA Consumers"]
    end

    subgraph Edge["2. Edge Proxy, TLS & Caching Layer"]
        ReverseProxy["Nginx Reverse Proxy (HTTP/2 & TLS 1.3)<br/>• On-the-Fly Protobuf Compression<br/>• 30-Day Immutable Client Caching<br/>• Automated SSL Certificate Lifecycle"]
    end

    subgraph Engines["3. Geospatial & Operations Research Engines"]
        Cartography["Vector & Raster Cartography Engine<br/>TileServer GL<br/>• Binary Vector Tiles & Custom High-Contrast Styling<br/>• On-Demand Retina PNG Fallback"]
        Routing["Street-Level Routing Engine<br/>OSRM (C++)<br/>• Turn-by-Turn Street Trajectories<br/>• Asymmetric NxM Duration & Distance Matrices"]
        Optimizer["Combinatorial Fleet Optimizer<br/>VROOM (Multi-Threaded C++)<br/>• CVRPTW Metaheuristic Solver<br/>• Up to 200 Vehicles & 1,000 Stops per Batch"]
    end

    subgraph Data["4. Pre-Compiled National Geospatial Datasets"]
        VectorDataset[("National OpenMapTiles Dataset<br/>Roads, Landmarks, Labels & Building Footprints")]
        RoadGraph[("Pre-Indexed National Road Network Graph<br/>One-Way Streets, Turn Restrictions & Speed Profiles")]
    end

    DispatchUI -->|"Vector Tiles & Map Styles"| ReverseProxy
    LegacyClients -->|"Retina Raster Fallback"| ReverseProxy
    PlanningServices -->|"Routing & Fleet Optimization Requests"| ReverseProxy

    ReverseProxy --> Cartography
    ReverseProxy --> Routing
    ReverseProxy --> Optimizer

    Optimizer -->|"Compute NxM Travel Matrix"| Routing
    Optimizer -->|"Resolve Street Geometries"| Routing

    Cartography -->|"Read-Only Volume"| VectorDataset
    Routing -->|"Memory-Mapped Graph"| RoadGraph
```

---

## 3. End-to-End Fleet Optimization Workflow

When dispatchers trigger a route planning run, the optimization and routing engines collaborate internally before returning ready-to-render fleet itineraries and turn-by-turn geometries:

```mermaid
sequenceDiagram
    autonumber
    actor Planner as Dispatch Planner / Planning Service
    participant Edge as Edge Reverse Proxy
    participant VROOM as VROOM Optimization Solver
    participant OSRM as OSRM Street Routing Engine
    participant MapUI as WebGL Fleet Map Console

    Planner->>Edge: Submits Fleet Profile, Constraints, Breaks & Delivery Stops
    Edge->>VROOM: Dispatches Batch Optimization Job (Up to 200 Vehicles / 1,000 Stops)

    VROOM->>OSRM: Requests Asymmetric NxM Road Duration & Distance Matrix
    OSRM-->>VROOM: Returns Street-Accurate Travel Times & Metric Distances

    Note over VROOM: Multi-Threaded Metaheuristic Optimization<br/>Balances Capacities, Time Windows, Skills, Meal Breaks & Overnight Stays

    VROOM->>OSRM: Requests Exact Street Polylines for Sequenced Routes
    OSRM-->>VROOM: Returns GeoJSON Turn-by-Turn Route Geometries

    VROOM-->>Edge: Returns Optimal Routes, ETAs, Load Profiles & Unassigned Stop Diagnostics
    Edge-->>Planner: Delivers Structured Dispatch Plan

    Planner->>MapUI: Renders Color-Coded Fleet Routes & Stop Sequences
    MapUI->>Edge: Fetches Cached Vector Base Map Tiles
    Edge-->>MapUI: Serves Compressed Vector Tiles for 60 FPS GPU Rendering
```

---

## 4. Infrastructure, Performance & Reliability

The geospatial stack is engineered to run completely on-premise or on dedicated private cloud nodes with minimal operational overhead:

- **Containerized Micro-Stack:** Each engine (reverse proxy, vector tile server, street routing engine, VRP solver, and automated TLS certificate manager) runs in an isolated Linux container orchestrated via Docker Compose with read-only data volumes.
- **High-Contrast Custom Cartography & Dual Rendering:** Serves a clean, neutral base style engineered specifically so color-coded fleet routes, stop markers, and delivery heatmaps stand out immediately—while maintaining server-side Retina PNG rendering for devices without WebGL support.
- **Aggressive Edge Compression & Caching:** The Nginx edge layer applies on-the-fly compression for binary Protocol Buffer tiles and sets long-lived immutable browser caching headers (30 days), eliminating redundant map downloads across daily dispatcher sessions.
- **Zero-Downtime Maintenance & Diagnostics:** Automated health verification checks validate TLS certificates, vector delivery, raster fallback, and routing availability before hot-reloading proxy configuration without dropping active map sessions. A lightweight internal map inspector enables engineers to validate coordinate accuracy, compare vector vs. raster layers, and audit regional coverage across major Mexican logistics hubs.

---

## 5. Technology Stack

| Architectural Layer | Technologies Used | Purpose in the Platform |
| :--- | :--- | :--- |
| **Client Visualization** | **MapLibre GL JS**, **Leaflet.js** | 60 FPS GPU-accelerated vector map rendering, interactive fleet polylines, markers, and heatmaps |
| **Edge Proxy & Security** | **Nginx (Alpine)**, **Let's Encrypt / Certbot** | HTTP/2 multiplexing, TLS 1.3 termination, Protobuf compression, CORS control, and 30-day immutable caching |
| **Vector & Raster Cartography** | **TileServer GL**, **OpenMapTiles (MBTiles / PBF)** | Self-hosted national map tile delivery supporting both WebGL vector streams and high-DPI raster fallback |
| **Street Routing & Matrices** | **OSRM (Open Source Routing Machine)** | Sub-millisecond point-to-point routing and asymmetric $N \times M$ travel-time/distance matrices using real road topology |
| **Combinatorial Optimization** | **VROOM (C++ Metaheuristic Engine)** | Multi-threaded CVRPTW fleet sequencing with capacities, skills, time windows, meal breaks, and overnight stays |
| **Infrastructure & Automation** | **Docker**, **Docker Compose**, **Linux Automation** | Reproducible air-gapped deployment, read-only geospatial data mounts, and automated health checks |

---

## 6. Operational Improvements & Measurable Impact

- **$0/Month Third-Party Mapping & Routing Fees:** Replaced metered commercial mapping, distance-matrix, and routing APIs with 100% self-hosted infrastructure capable of handling unlimited internal queries.
- **Over 80% Map Bandwidth Reduction:** Transitioning from raster PNG tile streams to compressed binary vector tiles with 30-day client caching slashed network egress and boosted map responsiveness to 60 FPS.
- **Enterprise-Scale Route Planning:** Simultaneously optimizes up to **200 heterogeneous vehicles and 1,000 stops per batch**, cutting manual dispatch planning time while enforcing real street directions, capacities, time windows, and driver rest compliance.
- **Zero External Vendor Bottlenecks:** Eliminated third-party rate limits and external outage risks during peak seasonal shipping waves.

---

[Back to Portfolio](../../index.md)

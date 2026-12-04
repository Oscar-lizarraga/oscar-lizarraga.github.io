---
layout: default
title: "Sobre Mí — Oscar Lizarraga | Arquitecto de Sistemas y Nube"
lang: es
ref: about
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

# Sobre Mí — Oscar Lizarraga

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto de Sistemas y Nube | Ingeniero Backend</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Enfoque Principal</span>
      <span class="project-meta-value">Sistemas Distribuidos, Logística Empresarial e Infraestructura en la Nube</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Resumen Ejecutivo</span>
      <span class="project-meta-value">Especializado en diseñar sistemas distribuidos de alto rendimiento, microservicios orientados a eventos y plataformas logísticas empresariales. Experiencia comprobada construyendo infraestructura crítica de extremo a extremo combinando .NET 8, Go, Python y Azure: desde motores metaheurísticos de ruteo de flotas (VROOM / OSRM) y streaming de telemetría en tiempo real (Cosmos DB Change Streams), hasta logística móvil offline-first (MAUI / CameraX) y pipelines ETL autorreparables con IA aplicada. Enfocado en eficiencia algorítmica, resiliencia sin caídas y escalabilidad empresarial.</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Ecosistema Principal</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 Core (C#)</span>
      <span class="tech-badge">Go (Golang)</span>
      <span class="tech-badge">Python (FastAPI y Flask)</span>
      <span class="tech-badge">Microsoft Azure</span>
      <span class="tech-badge">PostgreSQL y SQL Server</span>
      <span class="tech-badge">Cosmos DB y MongoDB</span>
      <span class="tech-badge">Docker y Nginx</span>
      <span class="tech-badge">VROOM y OSRM</span>
    </div>
  </div>
</div>

---

## 1. Lenguajes y Frameworks de Aplicación

- **C# y Ecosistema .NET**:
  - **.NET 8 Core y ASP.NET Core Web API**: Microservicios RESTful, autenticación sin estado JWT/OAuth2 Bearer, especificaciones OpenAPI/Swagger y servicios de datos de alto rendimiento.
  - **Blazor (Interactive Server y WebAssembly PWA)**: Aplicaciones empresariales de una sola página, control de acceso basado en roles y paneles operativos interactivos (Radzen UI).
  - **.NET MAUI Blazor Hybrid (Profiled AOT)**: Aplicaciones móviles offline-first para operaciones en campo con persistencia local en SQLite y sincronización en segundo plano.
  - **Acceso a Datos y Generación Documental**: Dapper (ejecución de alto rendimiento de procedimientos y funciones almacenadas), Entity Framework Core, migraciones automatizadas DbUp, QuestPDF (generación vectorial de expedientes PDF en tiempo real), ClosedXML (generación de Excel OpenXML en memoria) y SixLabors.ImageSharp.
- **Python**:
  - **FastAPI y Flask**: Gateways operativos asíncronos, portales analíticos y endpoints seguros para herramientas de IA.
  - **Automatización Headless y Procesamiento de Datos**: Playwright + Headless Chromium (compilación automática de PDFs ePOD), Pandas y NumPy.
- **Go (Golang)**:
  - Daemons en segundo plano de alta concurrencia, pipelines ETL con streaming binario (protocolo `pgx` CopyFrom), consumidores de Change Streams y workers contenerizados de muy bajo consumo de memoria.
- **Android Nativo e Integración de Visión por Computadora**:
  - Motores nativos de cámara **AndroidX CameraX**, **Google ML Kit** (escáner de documentos y OCR), precalentamiento GPS en segundo plano y sincronización multimedia idempotente con SHA-256.
- **Scripting y Web**:
  - JavaScript (ES6+, interceptores de resiliencia de red en cliente), T-SQL / PL/pgSQL y automatización en Linux Bash (pipelines de despliegue Blue/Green sin tiempo de inactividad).

---

## 2. Infraestructura Geoespacial, Ruteo e Investigación de Operaciones

- **VROOM (Vehicle Routing Open-Source Optimization Machine)**:
  - Implementación de solucionadores metaheurísticos para Problemas de Ruteo de Vehículos con Capacidad y Ventanas de Tiempo (**CVRPTW**), optimizando secuencias multiparada y utilización de flota.
- **OSRM (Open Source Routing Machine)**:
  - Motores autohospedados de ruteo calle por calle y cálculo ultrarrápido de matrices de distancia y duración $N \times M$ sobre redes viales nacionales.
- **Cartografía Vectorial y Renderizado WebGL**:
  - **TileServer GL** sirviendo Vector Tiles OpenMapTiles `.pbf` y **MapLibre GL JS** para renderizado acelerado por GPU a 60 FPS.
  - Ecosistema **Leaflet** (agrupamiento de marcadores, mapas de calor, ruteo y trazado de polilíneas) para seguimiento de flota y densidad de entregas en tiempo real.
- **Google Maps Platform**:
  - Integración con Places API y Geocoding API con normalización automática y caché de direcciones.

---

## 3. Arquitectura Cloud, DevOps y Sistemas de Bases de Datos

- **Microsoft Azure**:
  - **Azure Cosmos DB**: Ingesta de telemetría móvil en tiempo real y procesamiento de eventos mediante Change Streams.
  - **Azure Blob Storage**: Streaming directo a la nube y generación criptográfica de enlaces temporales con Shared Access Signature (**SAS**).
  - **Azure Service Bus, Azure Functions y Bicep (IaC)**: Mensajería orientada a eventos y aprovisionamiento repetible de infraestructura en la nube.
- **Bases de Datos Relacionales y NoSQL**:
  - **PostgreSQL**: Modelado relacional avanzado (3FN), indexado documental `JSONB`, consultas espaciales y funciones almacenadas transaccionales.
  - **Microsoft SQL Server**: Bases de datos distribuidas en contenedores, libros transaccionales ACID y arquitecturas basadas en procedimientos precompilados.
  - **MongoDB y SQLite**: Colas distribuidas atómicas con recuperación automática de bloqueos y almacenamiento móvil embebido de alta resiliencia.
- **Contenedores, Proxy Inverso y Despliegues Sin Caídas**:
  - **Docker y Docker Compose**: Orquestación de microservicios multicontenedor con aislamiento de recursos.
  - **Nginx**: API Gateway, proxy inverso, failover automático de upstreams y pipelines **Blue/Green Efímeros** sin tiempo de inactividad con drenado de conexiones.
  - **OAuth2-Proxy y Microsoft Entra ID**: Inicio de sesión único corporativo (SSO) y federación de identidad.
- **Stack de Observabilidad y Telemetría**:
  - **Prometheus, Grafana, Loki, Promtail, cAdvisor y Node Exporter** para métricas de contenedores en tiempo real, agregación centralizada de logs y monitoreo de salud del servidor.

---

## 4. APIs Empresariales, IA Aplicada e Integraciones Regulatorias

- **IoT y Telemática de Flotas**:
  - **Samsara Fleet API**: Seguimiento GPS de unidades comerciales en tiempo real, estados de ignición y correlación de avance de ruta.
- **Colaboración Empresarial en la Nube**:
  - **Microsoft Graph API**: Aprovisionamiento automático de carpetas en SharePoint/OneDrive y actualización in-place de manifiestos Excel mediante Microsoft Entra ID (OAuth2).
- **IA Aplicada y Pipelines Autorreparables**:
  - **Azure AI Foundry / LLMs**: Agentes de respaldo cognitivo para diagnóstico autónomo de desvíos de esquema, reparación de hojas de cálculo en memoria y gateways controlados de consulta en lenguaje natural.
- **Logística, Mensajería y Cumplimiento Fiscal**:
  - **DHL Courier Tracking API** y **Firebase Cloud Messaging (FCM)** para sincronización silenciosa de rutas.
  - **SAT CFDI 4.0 / Complemento Carta Porte**: Flujos digitales de timbrado criptográfico y cumplimiento de Comprobantes Electrónicos de Entrega (**ePOD**).

---

## 5. Contacto

- **LinkedIn**: [Oscar Lizarraga Pelayo](https://www.linkedin.com/in/oscar-lizarraga-pelayo-8051a1215/)
- **Portafolio**: [Volver al Portafolio Principal](../index.md)

---
layout: default
title: "Voyager Commercial ERP: Plataforma Empresarial B2B de Campañas y Manifiestos en la Nube"
lang: es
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

# Voyager Commercial ERP: Plataforma Empresarial B2B de Campañas y Manifiestos en la Nube

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Abril 2025</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto Full-Stack .NET e Ingeniero de Sistemas</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Operaciones Comerciales B2B, Gobernanza de Proyectos de Campaña y Aprovisionamiento Automático de Manifiestos en la Nube</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 Core (C#)</span>
      <span class="tech-badge">Blazor Interactive Server</span>
      <span class="tech-badge">Radzen Blazor UI</span>
      <span class="tech-badge">ASP.NET Core 8 Web API</span>
      <span class="tech-badge">ASP.NET Core Identity (Bearer)</span>
      <span class="tech-badge">Dapper y Entity Framework Core</span>
      <span class="tech-badge">PostgreSQL 16 (JSONB)</span>
      <span class="tech-badge">ClosedXML (OpenXML en Memoria)</span>
      <span class="tech-badge">Microsoft Graph API y Entra ID</span>
      <span class="tech-badge">Docker y Nginx</span>
    </div>
  </div>
</div>

![Vista General de la Arquitectura Voyager Commercial](/images/systems/commercial_cover.png)

---

## Resumen Ejecutivo

En logística y distribución B2B, toda campaña nacional de envíos nace en el área comercial: definir clientes corporativos, marcas, niveles de servicio autorizados, calendarios de entrega, proveedores, tiendas destino y ejecutivos de cuenta. Cuando estos acuerdos se trasladan manualmente a hojas de cálculo operativas, aparecen identificadores inconsistentes, envíos por correo desconectados y retrasos para arrancar en almacén.

Para conectar directamente las ventas comerciales con la ejecución logística, diseñé y construí **Voyager Commercial ERP**: una plataforma empresarial contenerizada de 4 capas en **.NET 8**, respaldada por **PostgreSQL 16** y **Microsoft SharePoint (Graph API)**. En el momento en que un ejecutivo comercial registra una campaña nueva, la plataforma persiste de forma atómica su estructura relacional y `JSONB`, sintetiza un manifiesto Excel estandarizado completamente en memoria con metadatos embebidos legibles por máquina, se autentica mediante **Microsoft Entra ID (OAuth2)** y publica el documento directamente en el espacio corporativo de SharePoint, disparando de inmediato los pipelines ETL de logística.

---

## 1. Problemas Operativos Resueltos y Valor de Negocio

### 1.1 Cierre de la Brecha entre Ventas Comerciales y Ejecución en Almacén
Anteriormente, los ejecutivos registraban acuerdos por separado y enviaban archivos Excel por correo que a menudo carecían de claves oficiales de proyecto o especificaciones de servicio autorizado. Voyager convierte el alta comercial en un flujo atómico único: genera el identificador oficial del proyecto y aprovisiona automáticamente el manifiesto operativo estándar en la nube.

### 1.2 Gobernanza Centralizada de Catálogos Maestros B2B
Mantener catálogos fragmentados en hojas de cálculo genera discrepancias de reportes y facturación. La plataforma unifica siete módulos operativos (**Proyectos de Campaña**, **Clientes Corporativos**, **Marcas**, **Proveedores**, **Agentes Comerciales**, **Tiendas** y **Reportes Ejecutivos**) sobre una sola fuente de verdad con integridad relacional estricta.

### 1.3 Manifiestos Cloud Legibles por Máquina Sin Formateo Manual
Los pipelines logísticos automatizados requieren metadatos estructurados —cliente, marca, campaña, calendario y servicio autorizado— embebidos de forma confiable dentro de cada archivo. Voyager construye libros OpenXML íntegramente en RAM e incrusta los metadatos en las propiedades internas del documento para que coordinadores humanos y procesos automáticos consuman la misma especificación canónica.

### 1.4 Trazabilidad por Usuario y Reportes Históricos Instantáneos
Cada operación de escritura asocia automáticamente el cambio a la identidad criptográfica verificada del usuario autenticado, asegurando bitácoras de auditoría inmutables. Al mismo tiempo, la paginación, búsqueda y ordenamiento del lado del servidor en PostgreSQL mantienen ágiles las consultas sobre grandes historiales de campañas.

---

## 2. Arquitectura en Cuatro Capas

La plataforma impone una separación clara entre Presentación, API REST e Identidad, Acceso a Datos/Aprovisionamiento Cloud y Persistencia, desplegada sobre contenedores aislados con Docker Compose:

```mermaid
flowchart TB
    subgraph Presentation["1. Capa de Presentación (Portal Web Interactivo)"]
        Proxy["Proxy Inverso Embebido (Nginx)<br/>Estabilidad de WebSockets y Circuitos SignalR"]
        BlazorUI["Blazor Interactive Server (.NET 8 + Radzen UI)<br/>• 7 Módulos B2B: Proyectos, Clientes, Marcas, Proveedores, Agentes, Tiendas y Reportes<br/>• Grillas Paginadas en Servidor y Validación en Vivo"]
    end

    subgraph SecurityAPI["2. Capa de API de Aplicación e Identidad"]
        RestAPI["API REST de Dominio (ASP.NET Core 8)<br/>Especificación OpenAPI y Autorización por Claims"]
        Identity["Proveedor de Identidad Sin Estado<br/>Tokens Bearer de ASP.NET Core Identity y Roles"]
    end

    subgraph DomainData["3. Capa de Acceso a Datos, Documentos e Integración Cloud"]
        DataAccess["Motor Híbrido de Acceso a Datos<br/>• Dapper + Funciones Almacenadas PostgreSQL (Alta Velocidad)<br/>• EF Core Dedicado al Almacén de Identidad y Seguridad"]
        ManifestGen["Generador de Manifiestos OpenXML Sin Disco (ClosedXML)<br/>Creación de Excel en Memoria y Metadatos JSON Embebidos"]
        CloudSync["Conector Corporativo en la Nube<br/>Microsoft Entra ID (OAuth2) y Microsoft Graph API"]
    end

    subgraph Persistence["4. Persistencia y Nube Empresarial"]
        Postgres[("PostgreSQL 16<br/>• Catálogos B2B Normalizados e Historial de Estatus<br/>• Ingesta Transaccional de Campañas en JSONB<br/>• Almacén de Identidad y Auditoría")]
        SharePoint[("Microsoft SharePoint y Entra ID<br/>• Unidad Operativa Corporativa<br/>• Disparador para Pipelines ETL Logísticos")]
    end

    Proxy -->|"Actualización WebSocket"| BlazorUI
    BlazorUI -->|"Peticiones Autenticadas al API"| RestAPI
    RestAPI <-->|"Validación de Token y Extracción de Identidad"| Identity
    Identity --> Postgres

    RestAPI --> DataAccess
    DataAccess -->|"Funciones Almacenadas Atómicas"| Postgres
    DataAccess -->|"Dispara Generación de Manifiesto"| ManifestGen
    ManifestGen -->|"Flujo de Bytes en Memoria"| CloudSync
    CloudSync -->|"Token OAuth2 y Carga en la Nube"| SharePoint
```

---

## 3. Flujo Automatizado de Alta de Campaña a SharePoint

Cuando un ejecutivo comercial registra una campaña B2B nueva, la persistencia transaccional y el aprovisionamiento documental en la nube ocurren de forma coordinada en un solo flujo:

```mermaid
sequenceDiagram
    autonumber
    actor Executive as Ejecutivo Comercial
    participant Web as Portal Interactivo Blazor
    participant API as API REST Empresarial (.NET 8)
    participant Data as Capa de Datos y Documentos
    participant PG as PostgreSQL 16
    participant Entra as Microsoft Entra ID
    participant SharePoint as Microsoft SharePoint (Graph API)

    Executive->>Web: Captura Configuración de Nueva Campaña B2B
    Web->>API: Envía Solicitud Autenticada de Campaña (Bearer Token)
    API->>API: Valida Token y Extrae Identidad del Usuario
    API->>Data: Inicia Creación Transaccional de Campaña

    Data->>PG: Ejecuta Ingesta Atómica JSONB y Desempaquetado Relacional
    PG-->>Data: Confirma Transacción y Devuelve ID Canónico de Proyecto

    Note over Data: Generación OpenXML 100% en Memoria (Cero I/O en Disco)
    Data->>Data: Construye Manifiesto Excel Formateado e Incrusta Metadatos

    Data->>Entra: Solicita Token de Acceso OAuth2 (Client Credentials)
    Entra-->>Data: Emite Token Acotado para Microsoft Graph

    Data->>SharePoint: Transmite Libro desde RAM hacia la Unidad Operativa Corporativa
    SharePoint-->>Data: Confirma Aprovisionamiento (Listo para Almacén y ETL)

    Data-->>API: Confirma Registro y Publicación Cloud
    API-->>Web: Confirma Alta Exitosa
    Web-->>Executive: Muestra ID Oficial de Proyecto y Estatus Activo
```

---

## 4. Infraestructura, Seguridad y Decisiones Clave

- **Persistencia Híbrida (Dapper + EF Core):** Usa **Entity Framework Core** específicamente donde aporta más valor (gestión de usuarios y roles con ASP.NET Core Identity), mientras ejecuta todas las consultas operativas e inserciones complejas en `JSONB` con **Dapper** y funciones almacenadas en PostgreSQL, logrando tiempos por debajo de 10 ms sin sobrecarga de *change tracking*.
- **Generación Documental 100% en RAM:** Construir archivos `.xlsx` en flujos de memoria y enviar los bytes directamente a Microsoft Graph evita archivos temporales, saturación de disco en contenedores y bloqueos por concurrencia.
- **WebSockets Estables tras Firewalls Corporativos:** Combinar **Blazor Interactive Server** con un proxy **Nginx** embebido configurado para actualización explícita a WebSockets mantiene sesiones SignalR estables en redes corporativas.
- **Ejecución Endurecida en Contenedores:** Compilaciones *multi-stage* eliminan herramientas SDK de la imagen final, ejecutan el portal bajo un usuario Linux sin privilegios, verifican la salud de PostgreSQL antes de aceptar tráfico y aíslan los servicios en una red privada.
- **Seguridad Sin Estado y Auditoría Completa:** Tokens Bearer validados criptográficamente unifican el acceso del portal web y consumidores externos, propagando la identidad verificada del operador a cada mutación en base de datos.

---

## 5. Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **Presentación Web** | **.NET 8 Blazor Interactive Server**, **Radzen Blazor**, **SignalR** | Grillas B2B ricas, captura modal de campañas y estado centralizado en servidor |
| **API REST y Seguridad** | **ASP.NET Core 8 Web API**, **ASP.NET Core Identity (Bearer)**, **OpenAPI** | Autenticación sin estado, trazabilidad por claims y contratos de dominio claros |
| **Acceso a Datos** | **Dapper**, **Npgsql**, **Entity Framework Core** | Funciones almacenadas parametrizadas de alta velocidad, `JSONB` e identidad |
| **Documentos y Nube** | **ClosedXML (OpenXML)**, **Microsoft Graph API**, **Microsoft Entra ID** | Manifiestos Excel en RAM con metadatos embebidos y publicación automática en SharePoint |
| **Motor de Base de Datos** | **PostgreSQL 16 (Alpine)** | Catálogos B2B relacionales, ingesta `JSONB` y filtrado paginado en servidor |
| **Infraestructura y Proxy** | **Docker**, **Docker Compose**, **Nginx** | Contenedores endurecidos sin root, proxy WebSocket y verificaciones de salud |

---

## 6. Mejoras Operativas e Impacto Medible

- **Automatización Comercial-a-Logística de Extremo a Extremo:** Eliminó la creación manual de archivos Excel y traspasos por correo entre ventas y coordinación logística, reduciendo el arranque de campañas de horas de coordinación manual a segundos.
- **Integración Fluida con ETL Posterior:** Cada manifiesto aparece en SharePoint con formato estandarizado y metadatos embebidos, asegurando una ingesta limpia hacia almacén y trazabilidad.
- **Cero Contención en Disco:** La síntesis OpenXML 100% en memoria eliminó bloqueos de archivo y crecimiento innecesario de almacenamiento en contenedores.
- **Filtrado Sub-10 ms en Servidor:** Delegar búsqueda multicriterio, ordenamiento y paginación a PostgreSQL mantuvo instantáneos los tableros ejecutivos incluso con grandes historiales.

---

[Volver al Portafolio](../../index.md)

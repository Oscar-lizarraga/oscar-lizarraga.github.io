---
layout: default
title: "Plataforma Empresarial de Recursos Humanos, Licencias de Flota y Cumplimiento Documental"
lang: es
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

# Plataforma Empresarial de Recursos Humanos, Licencias de Flota y Cumplimiento Documental

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Julio 2024</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto Líder Full-Stack .NET</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Gestión del Ciclo de Vida Laboral, Auditoría de Licencias de Operadores, Bóveda Documental Privada y Expedientes PDF Automatizados</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 Core (C#)</span>
      <span class="tech-badge">Blazor WebAssembly (PWA)</span>
      <span class="tech-badge">Radzen Blazor UI</span>
      <span class="tech-badge">ASP.NET Core 8 Web API</span>
      <span class="tech-badge">QuestPDF</span>
      <span class="tech-badge">SixLabors.ImageSharp</span>
      <span class="tech-badge">Dapper y PostgreSQL 16</span>
      <span class="tech-badge">Migraciones Automáticas DbUp</span>
      <span class="tech-badge">Azure Blob Storage (SAS)</span>
      <span class="tech-badge">Pruebas de Integración xUnit</span>
      <span class="tech-badge">Docker y Nginx</span>
    </div>
  </div>
</div>

![Vista General de la Plataforma Empresarial de Recursos Humanos](/images/systems/hr_cover.png)

---

## Resumen Ejecutivo

Las empresas de logística y transporte operan bajo estrictos requisitos legales y normativos para su personal, especialmente los operadores federales de flota. Gestionar altas en múltiples etapas, vigilar el vencimiento de licencias de conducir, resguardar documentos sensibles de identidad y nómina, y armar expedientes auditables (*Hojas de Vida*) manualmente en carpetas compartidas conlleva altos riesgos regulatorios.

Para centralizar y automatizar la gobernanza del personal, diseñé y construí una **Plataforma Empresarial de Recursos Humanos y Cumplimiento** en **.NET 8**. La solución contenerizada combina una **Progressive Web App (PWA) en Blazor WebAssembly**, un **API REST en ASP.NET Core 8**, **PostgreSQL 16** con migraciones automáticas **DbUp**, procesamiento dual de fotografías con **SixLabors.ImageSharp**, acceso documental efímero con **Azure Blob SAS**, generación vectorial instantánea de expedientes con **QuestPDF** y una **suite de 7 conjuntos de pruebas automatizadas de integración con xUnit**.

---

## 1. Problemas Operativos Resueltos y Valor de Negocio

### 1.1 Eliminación de Expedientes de Alta Incompletos
El ingreso de personal logístico abarca cinco bloques obligatorios: perfil base, datos demográficos, identificadores oficiales y fiscales (CURP, RFC, NSS, INFONAVIT), nómina/datos bancarios y documentación digital obligatoria. En lugar de depender de listas manuales en Excel, auditorías automáticas en base de datos evalúan continuamente a todo colaborador activo (excluyendo bajas archivadas) y muestran al instante pasos y documentos faltantes en el tablero de RR. HH.

### 1.2 Monitoreo Proactivo de Vencimiento de Licencias de Flota
Despachar a un operador comercial con licencia federal vencida expone a la empresa a multas, responsabilidades legales e invalidación de seguros. Flujos dedicados de licencias vigilan continuamente las vigencias activas, alertan con anticipación vencimientos próximos y controlan renovaciones o desactivaciones.

### 1.3 Bóveda Documental Privada con Cero Exposición Pública
Almacenar identificaciones, contratos o comprobantes fiscales en carpetas abiertas o enlaces públicos implica un grave riesgo de privacidad. Todos los archivos se resguardan en contenedores privados de **Azure Blob Storage** y se consultan únicamente mediante **enlaces temporales de solo lectura (SAS)** firmados dinámicamente para cada petición autenticada.

### 1.4 Expedientes Auditables (*Hoja de Vida*) en Milisegundos
Preparar expedientes imprimibles para auditorías corporativas o regulatorias requería recopilar manualmente fotos, hojas de cálculo y PDFs escaneados. La plataforma compila expedientes vectoriales **PDF** en memoria bajo demanda, incrustando la fotografía optimizada, el resumen integral de cumplimiento y **enlaces clicables con firma temporal** junto a cada documento verificado para abrir los certificados originales desde el propio PDF.

### 1.5 Búsqueda Tolerante a Acentos y Optimización Fotográfica
- **Búsqueda Sin Fricción por Diacríticos:** Aprovecha la extensión nativa `unaccent` de PostgreSQL para encontrar apellidos o nombres como *Hernández*, *Gómez* o *León* sin importar si el usuario escribe acentos.
- **Pipeline Dual de Retratos:** Evita lentitud en directorios causada por archivos PNG pesados con fondo transparente archivando la imagen original y generando automáticamente una miniatura uniforme `300x300` JPEG con fondo blanco limpio para grillas y expedientes PDF.

---

## 2. Arquitectura del Sistema

La plataforma corre como una solución contenerizada desacoplada que separa la PWA estática en cliente, el API sin estado, la base de datos relacional, la bóveda en la nube y el almacenamiento en red local:

```mermaid
flowchart TB
    subgraph Client["1. Capa de Presentación Cliente (Blazor WebAssembly PWA)"]
        PWA["Progressive Web App Instalable (.NET 8 WASM + Radzen UI)<br/>• Alta de Personal en Múltiples Etapas y Bajas<br/>• Monitor de Vencimiento de Licencias de Flota<br/>• Auditor en Tiempo Real de Pasos y Documentos Faltantes"]
    end

    subgraph CoreAPI["2. API de Aplicación, Seguridad y Compilación Documental"]
        RestAPI["API REST en ASP.NET Core 8<br/>Autorización Basada en Roles y Seguridad JWT Sin Estado"]
        Migrator["Migrador Automático al Arranque (DbUp)<br/>Actualizaciones SQL Embebidas Transaccionales"]
        PdfEngine["Motor Vectorial de Expedientes (QuestPDF)<br/>Generación Bajo Demanda de Hoja de Vida con Enlaces SAS"]
    end

    subgraph Services["3. Capa de Acceso a Datos, Multimedia y Nube"]
        DataLayer["Acceso a Datos de Alta Velocidad (Dapper + PostgreSQL)<br/>Funciones de Cumplimiento y Búsqueda Sin Acentos"]
        MediaPipe["Procesador Dual de Fotografías (ImageSharp)<br/>Original de Archivo + Miniatura JPEG 300x300 Fondo Blanco"]
        CloudSign["Firmador Dinámico SAS y Reportes Excel<br/>URLs Efímeras de Solo Lectura y Reportes de Cumplimiento"]
    end

    subgraph Storage["4. Persistencia Híbrida y Almacenamiento"]
        Postgres[("PostgreSQL 16<br/>Registro de Personal, Bajas Lógicas,<br/>Funciones de Cumplimiento y Bitácoras")]
        BlobVault[("Azure Blob Storage (Bóveda Privada)<br/>Fotografías de Personal y Documentos Legales")]
        LanShare[("Almacenamiento Corporativo en Red Local (SMB)<br/>Intercambio Documental Interno")]
    end

    PWA -->|"HTTPS + JWT Bearer"| RestAPI
    RestAPI -->|"Verificación de Esquema al Arranque"| Migrator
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
    RestAPI -.->|"Intercambio en Red Interna"| LanShare
```

---

## 3. Flujo de Generación de Expedientes PDF Auditables

La generación bajo demanda de cada *Hoja de Vida* combina datos relacionales, fotografía optimizada, firmado criptográfico temporal y composición vectorial en memoria:

```mermaid
sequenceDiagram
    autonumber
    actor Auditor as Gerente de RR. HH. / Auditor
    participant PWA as Portal Blazor WASM
    participant API as API de Recursos Humanos (.NET 8)
    participant PG as PostgreSQL 16
    participant Blob as Azure Blob Storage (Privado)
    participant PDF as Motor Vectorial QuestPDF

    Auditor->>PWA: Solicita Expediente Imprimible (Hoja de Vida)
    PWA->>API: Envía Petición Autenticada (JWT Bearer)
    API->>PG: Consulta Perfil Consolidado, IDs, Nómina y Documentación
    PG-->>API: Devuelve Expediente Activo y Estatus de Documentos Verificados

    API->>Blob: Descarga Miniatura Fotográfica 300x300 Optimizada
    Blob-->>API: Devuelve Imagen JPEG Compacta

    loop Por Cada Documento de Cumplimiento Verificado
        API->>API: Firma Enlace Azure SAS Efímero de Solo Lectura
    end

    Note over API,PDF: Composición Vectorial 100% en Memoria
    API->>PDF: Compone Encabezado, Retrato, Datos y Tabla con Enlaces Clicables
    PDF-->>API: Transmite PDF Vectorial Compilado
    API-->>PWA: Entrega Documento Imprimible
    PWA-->>Auditor: Abre Expediente con Verificación Cloud en Un Clic
```

---

## 4. Infraestructura, Seguridad y Aseguramiento de Calidad

- **Topología Contenerizada Multi-Capa:** Orquestada con Docker Compose aislando la PWA servida por Nginx, el runtime del API .NET 8 y PostgreSQL 16 en una red privada, junto con integración controlada hacia un volumen corporativo SMB en red local.
- **Migraciones Automáticas Sin Intervención:** Scripts SQL embebidos se aplican automáticamente dentro de transacciones mediante **DbUp** antes de abrir tráfico, eliminando desvíos manuales de esquema entre ambientes.
- **Seguridad Sin Estado Basada en Roles:** Protege módulos sensibles de nómina, identificación fiscal, bajas y documentación con tokens JWT Bearer y permisos segregados por rol.
- **Cobertura Automatizada de Regresión:** Incluye una **suite de 7 pruebas de integración con xUnit y WebApplicationFactory** que valida autenticación, departamentos, cumplimiento documental, reglas de vencimiento de licencias, reportes ejecutivos y búsquedas sin acentos antes de liberar cambios.

---

## 5. Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **Aplicación Web Cliente** | **.NET 8 Blazor WebAssembly (PWA)**, **Radzen Blazor** | SPA instalable con alta guiada de personal y tableros de licencias y cumplimiento |
| **API Backend y Seguridad** | **ASP.NET Core 8 Web API**, **ASP.NET Core Identity**, **JWT Bearer** | Seguridad sin estado por roles, reglas de cumplimiento y auditoría |
| **Datos y Migraciones** | **PostgreSQL 16**, **Dapper**, **DbUp** | Búsqueda sin acentos, auditorías en base de datos y migraciones automáticas |
| **Documentos e Imágenes** | **QuestPDF**, **SixLabors.ImageSharp**, **ClosedXML** | Expedientes PDF vectoriales sub-segundo, retratos duales y reportes en Excel |
| **Almacenamiento Híbrido** | **Azure Blob Storage (SAS)**, **Volumen SMB Local** | Bóveda privada en la nube con enlaces temporales e integración LAN |
| **Infraestructura y QA** | **Docker**, **Docker Compose**, **Nginx**, **xUnit** | Despliegue en contenedores, servicio TLS y 7 suites automatizadas de integración |

---

## 6. Mejoras Operativas e Impacto Medible

- **100% de Visibilidad en Altas y Licencias de Flota:** Las auditorías automatizadas eliminaron el seguimiento manual de faltantes y evitaron despachar operadores con licencias vencidas.
- **Expedientes Vectoriales Sub-Segundo:** Reemplazar generadores pesados por **QuestPDF** y miniaturas pre-procesadas con **ImageSharp** redujo el armado de *Hojas de Vida* a milisegundos con archivos compactos listos para imprimir.
- **Cero Exposición de Archivos Sensibles:** Todos los documentos personales y fiscales permanecen privados en la nube y solo se consultan vía tokens SAS temporales de solo lectura.
- **Despliegues Confiables y Seguros:** Las migraciones automáticas con **DbUp** junto con las **7 suites de pruebas xUnit** garantizaron actualizaciones repetibles y sin regresiones.

---

[Volver al Portafolio](../../index.md)

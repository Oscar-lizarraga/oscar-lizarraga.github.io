---
layout: default
title: "SIAP: Plataforma Distribuida de Logística Multi-Servicio y Última Milla"
lang: es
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

# SIAP: Plataforma Distribuida de Logística Multi-Servicio y Última Milla

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Junio 2026</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto Líder Backend e Ingeniero de Sistemas</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Cadena de Suministro Empresarial, Logística de Última Milla, Despacho Multi-Paquetería y Comprobante Electrónico de Entrega (ePOD)</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 Core (C# / Dapper)</span>
      <span class="tech-badge">Go (Golang)</span>
      <span class="tech-badge">Python (Flask y FastAPI)</span>
      <span class="tech-badge">PostgreSQL</span>
      <span class="tech-badge">Azure Cosmos DB</span>
      <span class="tech-badge">MongoDB</span>
      <span class="tech-badge">Azure Service Bus</span>
      <span class="tech-badge">Azure Blob Storage (SAS)</span>
      <span class="tech-badge">Microsoft Entra ID (SSO)</span>
      <span class="tech-badge">Playwright y Headless Chromium</span>
      <span class="tech-badge">Docker (Stack de 16 Contenedores)</span>
      <span class="tech-badge">Nginx (Blue/Green)</span>
      <span class="tech-badge">Prometheus, Grafana y Loki</span>
    </div>
  </div>
</div>

![Vista General de la Arquitectura SIAP](/images/systems/siap_cover.png)

---

## Resumen Ejecutivo

Las operaciones empresariales de paquetería y última milla deben coordinar miles de envíos diarios entre almacenes corporativos, paqueterías externas (DHL Express, FedEx, Estafeta) y flotas propias, generando además **Comprobantes Electrónicos de Entrega (ePOD)** con validez legal segundos después de entregar al destinatario.

Para sostener el crecimiento a nivel nacional sin cuellos de botella ni caídas por despliegues, diseñé y construí **SIAP** (*Sistema Integral de Administración de Paquetería*): un **ecosistema políglota de microservicios de 16 contenedores** que combina **cómputo contenerizado local** con **servicios en la nube de Microsoft Azure**. La arquitectura desacopla las transacciones ERP de alto rendimiento (**.NET 8**), la sincronización en tiempo real de telemetría móvil (**Go**), los portales operativos sin interrupciones (**Python / Flask**) y la generación automatizada de PDFs y etiquetas (**FastAPI / Playwright / Chromium**) sobre una base híbrida SQL/NoSQL y mensajería en la nube.

---

## 1. Problemas Operativos Resueltos y Valor de Negocio

### 1.1 Eliminación de Bloqueos en el Despacho Multi-Paquetería
Generar guías contra APIs de paqueterías externas de forma síncrona durante picos de almacén provoca saturación de hilos, tiempos de espera excedidos y estados inconsistentes cuando una paquetería presenta latencia. SIAP desacopla el despacho mediante **colas asíncronas en la nube (Azure Service Bus)** y confirmación por webhooks, manteniendo la operación de almacén ágil y auditando cualquier rechazo externo.

### 1.2 Sincronización en Tiempo Real entre Choferes en Campo y el ERP Central
Los operadores en campo envían continuamente coordenadas GPS, fotografías multiángulo y firmas digitales desde redes celulares variables. Sin un puente orientado a eventos, la torre de control ve estatus desactualizados y asume costos elevados de consulta en la nube. Un **daemon nativo en Go activo 24/7** consume los flujos de cambio y propaga cada evento hacia las vistas analíticas, el monitoreo de rutas y el libro relacional en PostgreSQL operando dentro de un límite estricto de **64 MB de RAM**.

### 1.3 Generación Automática de ePOD Sin Retrasar al Operador
Compilar comprobantes PDF con varias fotografías en la misma petición de registro del chofer ralentiza la aplicación móvil y provoca pérdidas de carga. SIAP separa la confirmación móvil (**<200 ms**) de la generación asíncrona del comprobante: workers dedicados en Headless Chromium optimizan las evidencias, compilan un PDF tamaño carta de una sola página, lo almacenan en la nube y firman enlaces criptográficos temporales (**Azure SAS**) en **menos de 2.4 segundos**.

### 1.4 Despliegues Sin Caídas Durante Turnos Activos
Las torres de control logístico operan de forma continua; reiniciar servidores a mitad del turno desconecta operadores, cancela descargas de reportes y provoca errores de gateway. Una estrategia **Blue/Green Efímera** con drenado gradual de conexiones y sesiones JWT sin estado permite liberar nuevas versiones en horario laboral con **0.00 s de corte** y cero cierres forzados de sesión.

### 1.5 Etiquetado Térmico Masivo y Optimización de Evidencia Fotográfica
Imprimir lotes masivos de códigos de barras, QR, comandos ZPL y etiquetas de envío —junto con procesar fotos pesadas de campo— puede saturar fácilmente un monolito. Microservicios dedicados con límites estrictos de memoria y concurrencia aíslan la generación documental y optimizan miniaturas fotográficas de manera reactiva.

---

## 2. Arquitectura Distribuida de Microservicios Políglota

SIAP asigna la tecnología más adecuada a cada carga de trabajo: **.NET 8** compilado para el núcleo ERP relacional, **Go** nativo para streaming continuo con mínimo consumo de RAM y **Python** para portales operativos, herramientas de IA y renderizado documental:

```mermaid
flowchart TB
    subgraph Clients["1. Canales de Operación e Integración"]
        MobileApp["App Móvil para Choferes<br/>Check-In GPS, Fotos de Evidencia y Firmas"]
        OpsWeb["Portal de Operaciones y Despacho<br/>Monitoreo de Flota, Auditoría de Rutas y Reportes"]
        Carriers["Paqueterías Externas<br/>DHL Express, FedEx, Estafeta y Webhooks"]
    end

    subgraph Edge["2. Gateway de Borde, TLS e Identidad Corporativa"]
        Gateway["Nginx Reverse Proxy y API Gateway<br/>Terminación TLS, Rate Limiting y Ruteo Blue/Green"]
        SSO["Gateway SSO Corporativo (OIDC)<br/>Microsoft Entra ID y Renovación Automática TLS"]
    end

    subgraph Services["3. Capa de Microservicios Políglota (Contenedores Acotados)"]
        CoreAPI["Núcleo ERP Logístico (.NET 8 / Dapper)<br/>• Envíos, Guías y Progreso Masivo vía SSE<br/>• Productor Asíncrono Multi-Paquetería"]
        StreamDaemon["Daemon de Sincronización en Vivo (Go | 64 MB RAM)<br/>• Consumidor 24/7 de Change Streams con Checkpoints<br/>• Pipeline de 7 Etapas y Actualización Atómica"]
        OpsPortal["Portal Operativo Sin Caídas (Python / Flask)<br/>• Nodos Blue/Green Activo-Espera Efímeros<br/>• Telemetría de Flota, Odómetro y Gateway IA"]
        DocWorkers["Workers Documentales y Multimedia (Python / FastAPI / Chromium)<br/>• Compilador Dedicado de PDFs ePOD (Cola Atómica)<br/>• Motor de Etiquetas Térmicas/Vectoriales con Semáforo<br/>• Optimizador Reactivo de Miniaturas"]
    end

    subgraph Persistence["4. Persistencia Híbrida y Mensajería Cloud"]
        Postgres[("PostgreSQL (Libro ACID)<br/>Envíos, Guías, Paquetes, Catálogos y Auditorías")]
        Cosmos[("Azure Cosmos DB<br/>Telemetría Móvil y Change Streams en Vivo")]
        Mongo[("MongoDB Operativo<br/>Colas Atómicas, Rutas Activas, Métricas y DLQ")]
        AzureCloud[("Azure Blob Storage y Service Bus<br/>Bóveda de Evidencias, ePODs Firmados y Colas Carrier")]
    end

    MobileApp -->|"Entregas en Campo y Telemetría"| Cosmos
    OpsWeb -->|"HTTPS"| Gateway
    Carriers <-->|"Despacho Asíncrono y Webhooks"| Gateway
    Gateway <-->|"Verificación de Identidad Corporativa"| SSO

    Gateway --> CoreAPI
    Gateway --> OpsPortal
    Gateway --> DocWorkers

    Cosmos -.->|"Change Stream en Tiempo Real"| StreamDaemon
    StreamDaemon -->|"Sincronización Atómica de Estatus"| Postgres
    StreamDaemon -->|"Rutas, Métricas y Tareas ePOD"| Mongo

    DocWorkers -->|"Bloqueo Atómico y Recuperación"| Mongo
    DocWorkers -->|"Valida Metadatos del Envío"| CoreAPI
    DocWorkers -->|"Optimiza Fotos y Firma PDFs ePOD"| AzureCloud

    CoreAPI -->|"Consultas Transaccionales"| Postgres
    CoreAPI -->|"Publica Órdenes de Paquetería"| AzureCloud
    CoreAPI -->|"Solicita Etiquetas de Envío"| DocWorkers
```

---

## 3. Flujos Arquitectónicos Clave

### 3.1 Del Check-In Móvil al Comprobante ePOD Automático
Cada entrega en campo dispara un pipeline tolerante a fallos diseñado para garantizar procesamiento *al menos una vez*, aislar mensajes corruptos sin detener el flujo y minimizar el costo en bases de datos en la nube:

```mermaid
sequenceDiagram
    autonumber
    actor Driver as Chofer en Campo
    participant Cosmos as Azure Cosmos DB (Telemetría)
    participant GoDaemon as Daemon de Eventos (Go)
    participant PG as PostgreSQL (Libro ERP)
    participant Queue as Cola Atómica Operativa (MongoDB)
    participant Worker as Worker ePOD Headless
    participant CoreAPI as Núcleo ERP (.NET 8)
    participant Blob as Azure Blob Storage

    Driver->>Cosmos: Registra Entrega (GPS, Fotos de Evidencia y Firma Digital)
    Cosmos-->>GoDaemon: Emite Evento en Tiempo Real (Cursor con Checkpoint)

    par Propagación Paralela de Baja Latencia
        GoDaemon->>PG: Actualización Atómica de Paquete y Guía en 1 Solo Viaje
        GoDaemon->>Queue: Actualiza Métricas de Ruta y Encola Tarea de Compilación ePOD
    end

    Worker->>Queue: Adquiere Tarea Pendiente con Bloqueo Atómico
    Worker->>CoreAPI: Valida Proyecto y Dirección de Destino

    alt Envío Asignado Válido
        Worker->>Blob: Descarga Evidencias Fotográficas Originales
        Note over Worker: Optimiza Imágenes y Renderiza PDF Carta vía Headless Chromium
        Worker->>Blob: Sube PDF ePOD y Firma Enlace Temporal SAS
        Worker->>Queue: Marca Tarea Completada y Guarda Enlace ePOD
        Worker->>Cosmos: Vincula Enlace ePOD al Registro de Entrega
    else Metadatos Faltantes / Error de Validación
        Worker->>Queue: Aísla Incidente en Cola de Errores (DLQ) para Auditoría
    end
```

Principales salvaguardas de ingeniería del pipeline:
- **Actualización Relacional en un Solo Viaje:** Consolida la actualización de paquetes y guías en una sola expresión CTE atómica en PostgreSQL, reduciendo **66%** los viajes de red contra la base de datos.
- **Filtrado Selectivo de Trazabilidad:** Los movimientos internos no trazables omiten replicaciones innecesarias y colas ePOD, reduciendo hasta **70%** las escrituras redundantes.
- **Lecturas de 1 RU y Recuperación de Bloqueos:** Alinear la clave de partición a la guía de rastreo garantiza lecturas puntuales de **1 RU** en Cosmos DB. Los workers usan bloqueo atómico con recuperación automática tras **5 minutos** ante interrupciones y una cola de mensajes fallidos (DLQ) dedicada.

### 3.2 Despliegue Blue/Green Efímero Sin Tiempo de Inactividad
Para actualizar el portal operativo frecuentemente sin duplicar el consumo permanente de memoria del servidor, se implementó un ciclo **Blue/Green Efímero**:

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as Ingeniero de Sistemas
    participant Pipeline as Orquestador de Liberación
    participant Standby as Nuevo Nodo en Espera (Green)
    participant Proxy as Nginx Reverse Proxy
    participant Active as Nodo Activo Actual (Blue)

    Engineer->>Pipeline: Inicia Liberación Sin Caídas
    Pipeline->>Standby: Construye y Arranca Nueva Instancia
    loop Verificación Automática de Disponibilidad
        Pipeline->>Standby: Valida Salud del Servicio
        Standby-->>Pipeline: Listo para Tráfico
    end
    Pipeline->>Proxy: Cambia Upstream Primario y Recarga en Caliente (Corte 0.00s)
    Note over Proxy,Active: El tráfico nuevo pasa al nodo nuevo mientras peticiones activas terminan en el anterior
    Pipeline->>Pipeline: Ventana de Drenado de Conexiones (30 Segundos)
    Pipeline->>Proxy: Retira Nodo Saliente del Pool Upstream
    Pipeline->>Active: Detiene Contenedor Anterior (Libera RAM del Host)
    Pipeline-->>Engineer: Despliegue Completado Sin Sesiones Perdidas
```

- **Continuidad de Sesiones Sin Estado:** Las cookies JWT firmadas criptográficamente se validan en menos de 1 ms tanto en el nodo activo como en el nuevo, evitando cierres de sesión durante liberaciones.
- **Resiliencia de Red en 3 Capas:** Combina failover automático de Nginx, drenado gradual de 30 segundos y un interceptor transparente en navegador con reintentos progresivos.
- **Gateway Controlado de Herramientas de IA:** Expone una especificación OpenAPI estructurada que permite a asistentes en lenguaje natural consultar guías, entregas por chofer, rutas y reintentos mediante herramientas acotadas sin acceso directo a las bases de datos.

---

## 4. Infraestructura, Seguridad, Observabilidad y Recuperación ante Desastres

Los 16 contenedores operan dentro de una red Docker privada con techos estrictos de CPU y memoria por servicio para evitar que un pico de trabajo degrade otros módulos:

- **Perímetro Zero-Trust y SSO Corporativo:** Todo el tráfico web externo termina TLS en Nginx con renovación automática de certificados cada 12 horas, limitación de tasa e inicio de sesión único corporativo federado con **Microsoft Entra ID (OIDC)**.
- **Stack Completo de Observabilidad:**
  - **Métricas:** **Prometheus** recolecta CPU, memoria, red y salud del host desde **cAdvisor**, **Node Exporter** y exportadores de almacenamiento con retención de 30 días.
  - **Logs Centralizados:** **Grafana Loki** junto con **Promtail** concentran logs estructurados de todos los contenedores con rotación automática para proteger el disco.
  - **Tableros en Tiempo Real:** **Grafana** despliega paneles preconfigurados de latencia, saturación de contenedores y salud del servidor.
- **Respaldos Cifrados en la Nube (DR):** Un servicio automatizado ejecuta respaldos programados de PostgreSQL y MongoDB enviando instantáneas **deduplicadas y cifradas** fuera de sitio hacia **Azure Blob Storage** mediante **Restic**.

---

## 5. Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **ERP Core y Despacho** | **.NET 8 Core (C#)**, **Dapper**, **Npgsql**, **SSE** | Operaciones relacionales de alto rendimiento, progreso en vivo por lotes y despacho multi-paquetería |
| **Sincronización de Eventos** | **Go (Golang)**, **MongoDB Driver**, **`pgx`** | Consumidor 24/7 de Change Streams, pipeline de 7 etapas y actualizaciones CTE atómicas |
| **Portal Operativo e IA** | **Python**, **Flask**, **Gunicorn**, **OpenAPI 3.0** | Tableros de flota y auditoría sin tiempo de inactividad + gateway seguro para herramientas de IA |
| **Documentos y Etiquetas** | **FastAPI**, **Playwright**, **Headless Chromium**, **Pillow** | Etiquetas térmicas/vectoriales con límite de concurrencia, optimización fotográfica y PDFs ePOD |
| **Persistencia Híbrida y Cloud** | **PostgreSQL**, **Azure Cosmos DB**, **MongoDB**, **Azure Service Bus**, **Azure Blob Storage** | Libro ACID de envíos, telemetría móvil, colas atómicas, mensajería carrier y bóveda SAS |
| **Gateway, Seguridad y SSO** | **Nginx**, **OAuth2-Proxy**, **Microsoft Entra ID**, **Certbot** | Proxy inverso, conmutación Blue/Green, TLS automático, JWT/BCrypt y SSO corporativo |
| **Observabilidad y Respaldos** | **Prometheus**, **Grafana**, **Loki**, **Promtail**, **cAdvisor**, **Restic** | Métricas de contenedores, búsqueda centralizada de logs, tableros en vivo y backups cifrados |

---

## 6. Mejoras Operativas e Impacto Medible

- **Corte de Producción en 0.00 s:** Los despliegues Blue/Green efímeros con drenado de 30 segundos y sesiones JWT sin estado eliminaron errores de gateway y desconexiones durante horarios operativos.
- **Daemon de Telemetría 24/7 en 64 MB:** El servicio nativo en Go procesa eventos móviles continuamente bajo un tope de 64 MB de RAM, recortando **66%** los viajes de red a PostgreSQL y hasta **70%** las escrituras redundantes.
- **Check-In Móvil <200 ms y ePOD Completo en <2.4 s:** Desacoplar la confirmación en campo de la compilación PDF entregó respuesta instantánea al chofer y automatizó comprobantes legales con enlaces SAS en segundos.
- **Costos Cloud Predecibles a Escala:** Alinear claves de partición aseguró lecturas de **1 RU** en Cosmos DB, mientras el despacho asíncrono vía Azure Service Bus eliminó cuellos de botella de APIs externas y escrituras duplicadas.

---

[Volver al Portafolio](../../index.md)

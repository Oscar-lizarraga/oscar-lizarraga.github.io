---
layout: default
title: "Plataforma Móvil Offline-First para Entregas en Campo y ePOD con Visión por Computadora"
lang: es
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

# Plataforma Móvil Offline-First para Entregas en Campo y ePOD con Visión por Computadora

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Octubre 2025</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto Líder Móvil y de Sistemas Backend</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Operación en Campo de Última Milla, Sincronización Móvil Offline-First, Captura Nativa CameraX/ML Kit y Comprobante Electrónico de Entrega (ePOD)</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">.NET 8 MAUI Blazor Hybrid (AOT)</span>
      <span class="tech-badge">ASP.NET Core 8 Web API</span>
      <span class="tech-badge">SQLite Embebido</span>
      <span class="tech-badge">Azure Cosmos DB (MongoDB API)</span>
      <span class="tech-badge">Azure Blob Storage (Direct SAS)</span>
      <span class="tech-badge">AndroidX CameraX y WorkManager</span>
      <span class="tech-badge">Google ML Kit Document Scanner</span>
      <span class="tech-badge">Firebase Cloud Messaging (FCM)</span>
      <span class="tech-badge">JWT Bearer e Idempotencia SHA-256</span>
    </div>
  </div>
</div>

![Vista General de la Plataforma Móvil de Entregas](/images/systems/driver_cover.png)

---

## Resumen Ejecutivo

En la logística de última milla, el dispositivo móvil en manos del chofer es la fuente primaria de verdad operativa. Los operadores trabajan diariamente en entornos con cobertura celular débil o inexistente —andenes industriales, carreteras rurales y zonas subterráneas o de concreto— mientras escanean cientos de paquetes, validan la carga del vehículo, recaban comprobantes firmados y reportan incidencias.

Para eliminar paquetes mal cargados, evidencias incompletas y bloqueos de pantalla, diseñé y construí una **plataforma móvil offline-first de entregas en campo** bajo **Arquitectura Limpia de 4 capas en .NET 8**. La solución combina una **aplicación móvil multiplataforma .NET 8 MAUI Blazor Hybrid** (compilada con Profiled AOT, SQLite embebido y servicios nativos de cámara y sincronización en Android) con un **backend versionado en ASP.NET Core 8**, streaming directo a **Azure Blob Storage** e ingesta de telemetría en tiempo real en **Azure Cosmos DB**.

---

## 1. Problemas Operativos Resueltos y Control en Campo

Antes de esta plataforma, la operación en campo enfrentaba cuatro problemas críticos: choferes cargando paquetes en la unidad equivocada, entregas cerradas con acuses borrosos o incompletos, intentos fallidos sin registro formal y congelamientos de 4 a 8 segundos esperando señal GPS o cargas lentas por red celular. La aplicación impone reglas operativas claras en cada fase de la jornada:

```mermaid
flowchart LR
    subgraph Stage1["1. Validación y Carga en Andén"]
        SyncCheck["Verificación Previa de Ruta<br/>Descarga Últimas Paradas Asignadas"]
        FormatCheck["Validación Estricta de Guías<br/>Rechaza Códigos UPC o de Caja"]
        LoadAudit["Auditoría de Carga<br/>Alertas Fuera de Ruta y Faltantes"]
    end

    subgraph Stage2["2. Ejecución Activa de Ruta"]
        Itinerary["Matriz de 2 Etapas<br/>Etapa 1: Carga/Rec. | Etapa 2: Entrega"]
        QuickActions["Operación por Gestos<br/>Navegación, Acción e Incidencia en 1 Toque"]
    end

    subgraph Stage3["3. Entrega al Cliente e Incidencias"]
        EPOD["ePOD Obligatorio de 4 Partes<br/>Acuse Escaneado + Material + Fachada + Firma"]
        Exceptions["Registro Estructurado de Incidencias<br/>Catálogo Estandarizado + Foto + GPS"]
    end

    Stage1 --> Stage2 --> Stage3
```

### 1.1 Validación Previa en Andén y Prevención de Paquetes Olvidados
- **Sincronización Previa al Escaneo:** Antes de iniciar la carga en almacén, la app verifica si el despacho realizó cambios recientes en la ruta para trabajar siempre con el manifiesto actualizado.
- **Filtro Estricto de Formato de Guía:** Rechaza automáticamente lecturas accidentales de códigos de barras comerciales o series de cajas, garantizando que únicamente entren guías corporativas válidas.
- **Detección Fuera de Ruta y Faltantes:** Cada escaneo se valida al instante contra la ruta asignada. Si un paquete pertenece a otra unidad se muestra una alerta que exige confirmación explícita; al finalizar la carga, el sistema compara lo escaneado contra el plan y alerta al operador si quedaron guías sin subir al camión.

### 1.2 Itinerario en Dos Etapas y Continuidad Multi-Día
- **Agenda Unificada de Recolecciones y Entregas:** Muestra las paradas ordenadas por secuencia y hora estimada de llegada, soportando rutas foráneas de varios días entre fecha de salida y fecha de arribo.
- **Matriz de Cumplimiento en Dos Etapas:** Registra de forma independiente la **Etapa 1 (Carga / Recolección)** y la **Etapa 2 (Entrega Final)**, marcando visualmente cualquier entrega realizada sin registro previo de carga y conciliando correctamente reintentos en días distintos desde el almacenamiento local offline.
- **Ergonomía Operativa a una Mano:** Gestos rápidos permiten abrir navegación GPS paso a paso hacia el destino, avanzar etapa o levantar una incidencia sin recorrer menús anidados.

### 1.3 Comprobante ePOD Obligatorio de 4 Partes y GPS Sin Espera
Para asegurar expedientes de entrega legalmente sólidos (individuales o por lote para un mismo destinatario), el cierre exige cuatro elementos validados:
1. **Acuse Escaneado:** Utiliza **Google ML Kit Document Scanner** para recortar, enderezar y mejorar automáticamente el documento firmado en papel, con respaldo instantáneo a la cámara integrada.
2. **Fotografía de Material:** Prueba visual del buen estado físico de cajas o tarimas entregadas.
3. **Fotografía de Fachada:** Confirmación visual del punto de recepción (tienda, almacén o domicilio).
4. **Firma Digital Táctil y Nombre del Receptor:** Trazo vectorial capturado directamente en pantalla junto con el nombre de quien recibe.

Para eliminar la espera de 4 a 8 segundos de una lectura GPS en frío al guardar, la app ejecuta un **precalentamiento GPS en segundo plano** disparado automáticamente al escanear una guía o tomar evidencias, entregando coordenadas frescas con **0 ms de latencia percibida** al presionar Guardar.

### 1.4 Taxonomía Estandarizada de Incidencias en Campo
Cuando una entrega no puede concretarse, el chofer registra una foto obligatoria del sitio, su ubicación GPS y un motivo estandarizado (dirección incorrecta, cliente ausente, paquete dañado, local cerrado, avería vehicular, tráfico/clima, rechazo del cliente o fuera de horario). Estos eventos fluyen en tiempo real a operaciones para notificar clientes y replanificar rutas.

---

## 2. Arquitectura del Sistema

La solución separa claramente la interfaz móvil multiplataforma y el hardware nativo respecto a la persistencia offline local, los sincronizadores en segundo plano, el gateway API versionado y el almacenamiento en la nube:

```mermaid
flowchart TB
    subgraph Mobile["1. Cliente Móvil (.NET 8 MAUI Blazor Hybrid)"]
        HybridUI["Interfaz Operativa Multiplataforma<br/>Carga en Andén, Itinerario, Captura ePOD e Incidencias"]
        Hardware["Hardware Nativo y Visión por Computadora<br/>• Motor Embebido AndroidX CameraX (Captura Rápida 4:3)<br/>• Escáner de Documentos ML Kit y Lector de Códigos<br/>• Precalentamiento GPS y Firma Digital Táctil"]
        LocalStore[("Motor SQLite Embebido<br/>Migración Automática y Limpieza Programada a 28 Días")]
        BackgroundSync["Servicios de Sincronización Resiliente<br/>• Streaming Directo a la Nube<br/>• Sincronización Incremental de Cambios de Ruta<br/>• Reintentos WorkManager y Push Silencioso FCM"]
    end

    subgraph Backend["2. Gateway Backend Versionado (ASP.NET Core 8 Web API)"]
        Gateway["API REST Multi-Versión<br/>• Orquestador de Tokens SAS de Solo Escritura<br/>• Recepción Ligera de Telemetría<br/>• Autenticación y Diagnóstico con Rate Limiting"]
        Integrity["Capa de Seguridad e Idempotencia<br/>• Autenticación JWT Bearer y Hash de Credenciales<br/>• Protección Determinista contra Duplicados SHA-256<br/>• Auditoría Estructurada de Eventos y Accesos"]
    end

    subgraph Cloud["3. Almacenamiento Cloud, Telemetría y Despacho"]
        BlobVault[("Azure Blob Storage<br/>Bóveda Cifrada de Evidencias y Actualizaciones OTA")]
        TelemetryDB[("Azure Cosmos DB (MongoDB API)<br/>Eventos de Entrega en Vivo y Fuente Change Stream")]
        PlanningHub["Servidor Central de Despacho y Push<br/>Deltas Versionados de Ruta y Notificaciones Silenciosas"]
    end

    HybridUI --> Hardware
    HybridUI -->|"Persistencia Local ACID"| LocalStore
    BackgroundSync -->|"Lee Pendientes y Guarda Checkpoints"| LocalStore

    BackgroundSync -->|"1. Solicita Tokens Temporales de Carga"| Gateway
    BackgroundSync -->|"2. Sube Multimedia Directamente (Concurrencia Acotada)"| BlobVault
    BackgroundSync -->|"3. Envía Metadatos Compactos"| Gateway
    BackgroundSync <-->|"4. Push Silencioso y Deltas de Ruta"| PlanningHub

    Gateway --> Integrity
    Integrity -->|"Firma URLs SAS Acotadas"| BlobVault
    Integrity -->|"Persistencia Idempotente"| TelemetryDB
```

---

## 3. Flujos Técnicos Clave

### 3.1 Streaming Directo con SAS y Sincronización Idempotente
Enviar varias fotografías y una firma codificadas en Base64 dentro de una sola petición JSON satura la memoria del teléfono y provoca tiempos agotados en redes celulares inestables. El motor de sincronización resuelve esto mediante un **flujo directo a la nube con checkpoints locales**:

```mermaid
sequenceDiagram
    autonumber
    actor Driver as Chofer en Campo
    participant LocalDB as SQLite Local Embebido
    participant Sync as Motor de Sincronización
    participant API as Gateway API Backend
    participant Blob as Azure Blob Storage
    participant Cosmos as Azure Cosmos DB

    Driver->>LocalDB: Guarda Entrega (Guías, GPS, 4 Evidencias y Firma)
    Note over Driver,LocalDB: El chofer continúa su ruta de inmediato (100% Offline-First)

    Sync->>LocalDB: Detecta Registros Pendientes y Archivos Ya Subidos
    Sync->>API: Solicita Tokens Temporales de Solo Escritura
    API-->>Sync: Entrega URLs SAS Acotadas por Evidencia

    par Streaming Paralelo Controlado
        Sync->>Blob: Transmite Multimedia Directamente desde Almacenamiento Local
        Blob-->>Sync: Confirma Persistencia del Archivo
    end

    Sync->>LocalDB: Guarda Checkpoint Parcial de URLs Subidas (Reanudable)

    Sync->>API: Confirma Metadatos Compactos (<2 KB JSON)
    API->>API: Calcula Huella Determinista SHA-256 del Movimiento
    API->>Cosmos: Persiste Evento Idempotente (Reintentos Duplicados Absorbidos)
    Cosmos-->>API: Confirma Escritura y Dispara Pipeline ePOD
    API-->>Sync: Confirma Sincronización
    Sync->>LocalDB: Marca Registro Local como Sincronizado
```

- **Reanudación con Checkpoints Parciales:** Si se pierde la señal tras subir 2 de 4 fotografías, las URLs exitosas se guardan en SQLite para que el reintento solo transfiera las imágenes faltantes.
- **Idempotencia Criptográfica SHA-256:** El servidor calcula una huella única a partir de los atributos esenciales de cada entrega; si una reconexión celular reenvía un evento ya registrado, el backend lo absorbe de forma segura sin generar duplicados.

### 3.2 Motor Nativo Embebido AndroidX CameraX
Invocar la cámara externa del sistema generaba archivos pesados de 48 MP lentos de procesar y provocaba que Android cerrara en segundo plano la app de entregas por falta de memoria. Construir un **motor CameraX embebido dentro del mismo proceso** resolvió ambos problemas:
- **Resolución Óptima desde el Sensor:** Captura directamente en proporción 4:3 optimizada para ePOD sin recomprimir imágenes masivas después de la toma.
- **Previsualización Instantánea:** Congela el cuadro en pantalla al presionar el obturador con **0 ms de espera percibida**, mientras la corrección de orientación EXIF y una decodificación eficiente (**50% menos consumo de RAM**) corren en segundo plano.
- **Controles para Almacén y Noche:** Enfoque táctil y control de flash de 4 modos incluyendo linterna continua para andenes oscuros.

### 3.3 Push Silencioso y Sincronización Incremental de Rutas
En lugar de consultar periódicamente o volver a descargar manifiestos completos por datos móviles, los ajustes de despacho envían notificaciones silenciosas vía **Firebase Cloud Messaging (FCM)** que descargan únicamente **deltas incrementales** (altas, cambios y bajas de paradas) en SQLite. Si no hay cobertura, **AndroidX WorkManager** reprograma automáticamente la sincronización al recuperar señal.

---

## 4. Infraestructura, Seguridad y Ciclo de Vida

- **Evolución del API Sin Interrupción de Flota:** El versionado por encabezados permite atender simultáneamente múltiples versiones de la app móvil durante actualizaciones graduales sin dejar fuera de línea a dispositivos en ruta.
- **Acceso Cloud de Mínimo Privilegio:** Los teléfonos nunca almacenan llaves maestras de almacenamiento; cada carga utiliza tokens **Azure SAS** temporales y limitados exclusivamente a escritura sobre el archivo autorizado.
- **Autenticación Robusta y Diagnóstico Remoto:** Integra tokens JWT Bearer, cifrado de contraseñas con BCrypt, limitación de tasa por IP y envío ligero de telemetría de errores de inicio de sesión para acelerar el soporte técnico a operadores en campo.
- **Mantenimiento Automático de Almacenamiento y Actualizaciones OTA:** SQLite ejecuta migraciones idempotentes automáticas al actualizar la app y depura registros sincronizados e imágenes locales con más de 28 días para evitar saturación del teléfono, complementado con distribución firmada de actualizaciones OTA.

---

## 5. Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **Aplicación Móvil** | **.NET 8 MAUI Blazor Hybrid**, **Profiled AOT** | Interfaz operativa unificada C#/Razor dentro de contenedor nativo con arranque rápido |
| **Hardware y Visión** | **AndroidX CameraX**, **Google ML Kit**, **Lector de Códigos** | Captura en proceso 4:3, escaneo inteligente de acuses y lectura ágil de guías |
| **Offline y Sincronización** | **SQLite Embebido**, **AndroidX WorkManager**, **FCM** | Operación sin señal, migraciones automáticas, deltas de ruta y reintentos gestionados por el SO |
| **Backend API y Seguridad** | **ASP.NET Core 8 Web API**, **JWT Bearer**, **BCrypt**, **Rate Limiting** | Gateway multi-versión, orquestación SAS, idempotencia SHA-256 y bitácoras estructuradas |
| **Nube y Telemetría** | **Azure Blob Storage (SAS)**, **Azure Cosmos DB (MongoDB API)** | Streaming directo de evidencias, distribución OTA y emisión de Change Streams en tiempo real |

---

## 6. Mejoras Operativas e Impacto Medible

- **Eliminación de Timeouts en Red Celular:** Reemplazar cargas Base64 por streaming directo con SAS redujo la confirmación final a **menos de 2 KB de JSON**, eliminando fallos por señal débil en redes 2G/3G.
- **Captura Instantánea en Campo (`0 ms` de Espera Percibida):** CameraX integrado con vista congelada, **50% menos uso de RAM** en imágenes y precalentamiento GPS eliminaron pausas de 3 a 8 segundos por entrega.
- **Recuperación Offline 100% Idempotente:** La combinación de checkpoints parciales en SQLite y deduplicación SHA-256 en servidor garantizó cero evidencias perdidas y cero entregas duplicadas.
- **Mayor Precisión en Andén y Automatización Posterior:** Las auditorías previas redujeron errores de carga y paquetes olvidados, mientras cada entrega sincronizada activa automáticamente la actualización del ERP y la emisión del PDF ePOD en segundos.

---

[Volver al Portafolio](../../index.md)

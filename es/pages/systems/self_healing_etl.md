---
layout: default
title: "Pipeline ETL Logístico con Autorreparación mediante IA"
lang: es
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

# Pipeline ETL Logístico de Alto Rendimiento con Autorreparación mediante IA

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Julio 2026</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto Backend y Nube / Ingeniero de Sistemas</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Ingeniería de Datos para Cadena de Suministro, Ingesta Automatizada de Manifiestos e IA Aplicada</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">Go (Golang)</span>
      <span class="tech-badge">PostgreSQL (Streaming Binario Copy)</span>
      <span class="tech-badge">Azure AI Foundry (LLMs)</span>
      <span class="tech-badge">Microsoft Graph API (SharePoint)</span>
      <span class="tech-badge">Excelize (Motor OpenXML)</span>
      <span class="tech-badge">Docker y Alpine Linux</span>
    </div>
  </div>
</div>

---

## Resumen Ejecutivo

Las operaciones logísticas empresariales dependen diariamente de manifiestos de envío de alto volumen entregados por clientes corporativos y operadores regionales en hojas de cálculo de Excel. En la práctica, la edición manual introduce anomalías constantes de esquema —encabezados desplazados, columnas mal escritas, omisión de columnas obligatorias de estatus y etiquetas ambiguas— que rompen pipelines ETL rígidos y detienen el despacho en almacén hasta que interviene ingeniería.

Para eliminar estos bloqueos manteniendo control estricto del costo de inferencia de IA, diseñé y construí un **microservicio ETL autónomo de doble velocidad en Go**, respaldado por **PostgreSQL**, **Microsoft SharePoint (Graph API)** y **Azure AI Foundry**. Los archivos válidos atraviesan una ruta rápida de streaming binario en Go puro a **más de 10,000 registros/segundo** con costo cero de IA. Cuando se detecta desvío de esquema, un respaldo cognitivo con IA diagnostica el diseño, repara físicamente el archivo Excel en memoria, sobrescribe la versión normalizada en la nube preservando el historial de versiones e ingesta el lote de forma atómica, logrando **99.8% de ingesta desatendida**.

---

## 1. Problemas Operativos Resueltos y Valor de Negocio

### 1.1 Fragilidad de Pipelines Ante Desvíos de Esquema Humanos
Los pipelines tradicionales asumen nombres fijos de columnas y posiciones rígidas de encabezados. Cada vez que un cliente inserta filas de título, renombra una columna o elimina el estatus de seguimiento, el lote completo falla, retrasando el etiquetado, la asignación de rutas y la visibilidad hacia el cliente.

### 1.2 Costo y Latencia Prohibitivos en Arquitecturas "IA Siempre Activa"
Procesar cada fila de cada archivo a través de un modelo de lenguaje resulta lento, costoso e innecesario cuando la gran mayoría de los archivos cumple el formato estándar. Separar la ingesta determinista de alta velocidad de la reparación cognitiva selectiva entrega resiliencia inteligente a una fracción mínima de cómputo y tokens.

### 1.3 Ambigüedad Semántica en Manifiestos Logísticos Nacionales
Un error frecuente en la lectura automática de manifiestos en México es confundir **entidades federativas geográficas** (como *Morelos*, *Veracruz*, *Puebla* o *Guerrero*) con **estados operativos de entrega** (*Entregado*, *En Proceso*, *Incidencia*). Incorporar reglas semánticas de dominio con ejemplos *few-shot* en la capa de diagnóstico con IA evita mapeos cruzados y garantiza fidelidad absoluta de los datos.

### 1.4 Manejo Destructivo de Archivos y Pérdida de Auditoría
Corregir datos únicamente en memoria temporal deja intacto el archivo dañado en la nube, obligando a fallar o invocar la IA repetidamente en cada sincronización posterior. Al reparar físicamente el libro en memoria y actualizarlo **en sitio** en SharePoint, se conservan los enlaces permanentes, los permisos compartidos y el **Historial de Versiones** nativo para auditar original vs. reparado con un clic.

---

## 2. Arquitectura de Doble Velocidad

El microservicio implementa una **Arquitectura Asíncrona de Doble Ruta** que combina streaming determinista de alto rendimiento con autorreparación acotada y auditable:

```mermaid
flowchart TD
    Cloud["Almacenamiento Corporativo (SharePoint)<br/>Flujo Incremental de Cambios"] --> Worker["Worker de Ingesta en Go<br/>Procesamiento Concurrente en Streaming"]
    Worker --> Validate{"Validación de Esquema<br/>y Encabezados"}

    Validate -- "Esquema Válido (95% del Tráfico)" --> FastPath["Ruta Rápida Nativa<br/>Lectura XML en Streaming + Copia Binaria Masiva"]
    FastPath --> Postgres[("Base de Datos PostgreSQL<br/>Compromiso Transaccional ACID")]

    Validate -- "Desvío de Esquema / Campos Faltantes (5%)" --> AIEngine["Motor de Autorreparación con IA<br/>Azure AI Foundry (Salida JSON Estricta)"]
    AIEngine --> Fixable{"¿Se Puede Reparar<br/>de Forma Segura?"}

    Fixable -- "Sí (Reparable)" --> Repair["Reestructuración de Excel en Memoria<br/>• Alinear encabezados desplazados<br/>• Normalizar nombres de columnas<br/>• Sintetizar columnas de estatus faltantes"]
    Repair --> FastPath
    Repair --> CloudSync["Actualización In-Place en la Nube<br/>Preserva Permisos e Historial de Versiones"]
    Repair --> Audit["Bitácora de Auditoría Estructurada<br/>Diagnóstico y Mapeo Aplicado"]

    Fixable -- "No (Archivo Irrecuperable)" --> Alert["Alertamiento Operativo Automático<br/>Registro de Error y Notificación por Correo"]
```

---

## 3. Mecanismos Clave de Ingeniería

### 3.1 Ejecución en Doble Ruta (Velocidad + Eficiencia en Tokens)
- **Ruta Rápida (~95% de los archivos):** Utiliza iteradores de hojas de cálculo de bajo consumo de memoria y el protocolo binario nativo de carga masiva de PostgreSQL para ingestar entre 5,000 y 10,000 envíos en **menos de 50 milisegundos**, con cero consumo de tokens LLM.
- **Respaldo Cognitivo (~5% de archivos anómalos):** Se activa únicamente cuando columnas obligatorias (como identificador de guía, sucursal, dirección destino o estatus) están desplazadas, mal escritas o ausentes. En lugar de enviar el archivo completo al LLM, se remite solo una muestra compacta de las primeras filas exigiendo una respuesta bajo esquema JSON estricto para ejecución determinista.

### 3.2 Reparación Física de Hojas de Cálculo en Memoria
Cuando la capa cognitiva confirma que el archivo es reparable, el servicio en Go ejecuta correcciones estructurales 100% en RAM sin escribir en disco local:
- **Alineación Vertical de Tablas:** Elimina automáticamente filas vacías o decorativas por encima de encabezados desplazados para alinear los datos al diseño canónico.
- **Normalización de Encabezados:** Corrige errores tipográficos y variaciones no estándar directamente en las celdas de encabezado.
- **Síntesis de Columnas Faltantes:** Si el cliente omitió la columna de estatus operativo, el motor agrega la columna requerida en el borde derecho y la inicializa automáticamente con el estado logístico inicial en todas las filas activas.

### 3.3 Sincronización No Destructiva In-Place en la Nube
Una vez reparado, el archivo normalizado se transmite de vuelta mediante **Microsoft Graph API** sobre el mismo elemento existente en SharePoint. Esto conserva el identificador permanente y permisos corporativos, registra una entrada limpia en el Historial de Versiones y garantiza que sincronizaciones futuras entren directamente a la Ruta Rápida de 50 ms.

### 3.4 Trazabilidad de Cumplimiento y Seguridad Transaccional
- **Commits Atómicos:** Cada ingesta corre dentro de una transacción ACID en PostgreSQL; ante cualquier error de validación o base de datos, el lote se revierte limpiamente sin dejar registros parciales.
- **Gobernanza de IA:** Cada reparación automática registra metadatos estructurados en `JSONB` (identificador del archivo, desplazamiento detectado, diccionario de mapeo aplicado y diagnóstico de la IA), visibles en tableros administrativos con distintivos claros de auditoría.

---

## 4. Infraestructura, Seguridad y Despliegue

- **Huella Mínima en Contenedor:** Compilado mediante *multi-stage builds* de Docker en una imagen mínima de Alpine Linux (~25 MB), reduciendo superficie de ataque, tiempo de arranque y consumo de RAM.
- **Identidad Empresarial sin Secretos Embebidos:** Autentica contra Microsoft SharePoint, alertas de correo y Azure AI Foundry mediante credenciales de servicio OAuth2 / Microsoft Entra ID inyectadas estrictamente por variables de entorno en tiempo de ejecución.
- **Escalamiento Controlado:** Los archivos que no pueden reconstruirse con certeza se aíslan de la ingesta y disparan notificaciones automáticas con contexto diagnóstico hacia operaciones e ingeniería.

---

## 5. Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **Motor Principal de Ingesta** | **Go (Golang)** | Workers concurrentes de alto rendimiento, buffers en streaming y reparación determinista |
| **Persistencia Transaccional** | **PostgreSQL**, **Protocolo Binario `pgx`** | Seguridad ACID, carga masiva ultrarrápida (>10,000 filas/seg) y auditoría en `JSONB` |
| **Capa Cognitiva de IA** | **Azure AI Foundry (Inferencia LLM)** | Diagnóstico de desvíos de esquema, desambiguación de dominio y salidas JSON estructuradas |
| **Colaboración y Alertas Cloud** | **Microsoft Graph API**, **Microsoft Entra ID** | Flujo incremental de cambios en SharePoint, actualización in-place y alertas automáticas |
| **Motor de Hojas de Cálculo** | **Excelize (OpenXML)** | Lectura, alineación, normalización de encabezados y síntesis de columnas en memoria |
| **Infraestructura y Empaquetado** | **Docker**, **Docker Compose**, **Alpine Linux** | Micro-contenedores ligeros (~25 MB) para escalamiento horizontal confiable |

---

## 6. Mejoras Operativas e Impacto Medible

- **99.8% de Ingesta Desatendida:** Eliminó prácticamente por completo los tickets de soporte operativo y demoras por manifiestos mal formateados.
- **Más de 95% de Ahorro en Tokens de IA:** Invocar modelos de lenguaje únicamente sobre archivos anómalos y muestras compactas redujo drásticamente el costo frente a arquitecturas basadas en IA permanente.
- **Procesamiento Sub-Segundo:** Los archivos estándar se procesan en **<50 ms**, mientras que los reparados con IA completan diagnóstico, reestructuración, actualización en la nube y carga en base de datos en **menos de 1.5 segundos**.
- **Autolimpieza de la Fuente:** Al corregir el archivo en sitio, cada manifiesto dañado se sana una sola vez y deja de consumir cómputo de IA en ciclos posteriores.

---

[Volver al Portafolio](../../index.md)

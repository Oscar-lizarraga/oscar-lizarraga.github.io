---
layout: default
title: "Oscar Lizarraga — Arquitecto de Sistemas y Nube"
lang: es
ref: home
---

## Portafolio

[Sobre Mí y Perfil Técnico Completo](/es/pages/about_me.md)

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 14px 0 28px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Septiembre 2026</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">Infraestructura Geoespacial, Cartografía Vectorial y Optimización VRP de Flotas</span>

[Cartografía Geoespacial Autohospedada, Ruteo OSRM y Optimizador VRP de Flotas](/es/pages/systems/geospatial_routing_engine.md)  
Plataforma geoespacial y de optimización de rutas 100% autohospedada que elimina costos mensuales de APIs cartográficas de terceros. Integra TileServer GL (cartografía vectorial WebGL a 60 FPS con más de 80% de reducción en ancho de banda), OSRM (ruteo vial nacional y matrices de distancia NxM) y VROOM (optimización multi-vehículo CVRPTW para hasta 200 vehículos y 1,000 paradas por lote respetando capacidades, ventanas horarias, descansos y pernoctas) detrás de un proxy Nginx con caché en Docker.  

<img class="project-cover-img" src="/images/systems/routes.png?raw=true"/>

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Julio 2026</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">Caso de Estudio: Ingesta de Datos de Alto Rendimiento e IA Aplicada</span>

[Pipeline ETL Logístico con Autorreparación mediante IA](/es/pages/systems/self_healing_etl.md)  
Microservicio autónomo de ingesta logística de doble velocidad construido en Go, PostgreSQL, Azure AI Foundry y Microsoft Graph API (SharePoint). Combina streaming binario ultrarrápido (>10,000 registros/seg sin costo de IA en archivos válidos) con un respaldo cognitivo selectivo que diagnostica desvíos de esquema, repara archivos Excel en memoria, actualiza los documentos en la nube preservando el historial de versiones y logra 99.8% de ingesta desatendida con más de 95% de ahorro en tokens.  

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Junio 2026</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">Proyecto Insignia: Plataforma Empresarial de Logística y Microservicios</span>

[SIAP: Plataforma Distribuida de Logística Multi-Servicio y Última Milla](/es/pages/systems/siap_logistics_platform.md)  
Ecosistema políglota de 16 contenedores que integra .NET 8 Core, Go, Python (Flask y FastAPI), PostgreSQL, Azure Cosmos DB, MongoDB, Azure Service Bus y Azure Blob Storage. Resuelve trazabilidad nacional de envíos, despacho asíncrono multi-paquetería (DHL, FedEx, Estafeta), sincronización en tiempo real de telemetría móvil en un daemon Go de 64 MB, generación automática de comprobantes ePOD en PDF (<2.4s), despliegues Blue/Green sin tiempo de inactividad y observabilidad completa con Prometheus, Grafana y Loki.  

<img class="project-cover-img" src="/images/systems/densidad de entregas.png?raw=true"/>

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Octubre 2025</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">Logística Móvil Offline-First y Comprobantes ePOD con Visión por Computadora</span>

[Plataforma Móvil Offline-First para Entregas en Campo | .NET MAUI Blazor Hybrid, Web API y Azure Cosmos DB](/es/pages/systems/delivery_mobile_app.md)  
Plataforma móvil offline-first para entregas de última milla construida con .NET 8 MAUI Blazor Hybrid (Profiled AOT), ASP.NET Core 8 Web API, SQLite embebido, Azure Cosmos DB y Azure Blob Storage. Resuelve la operación en zonas sin señal con auditorías de carga en andén, itinerario en dos etapas (carga/recolección vs. entrega), captura obligatoria de 4 evidencias ePOD (escaneo de acuse con ML Kit, foto de material, fachada y firma táctil) mediante motor nativo CameraX, precalentamiento GPS en 0ms, registro estructurado de incidencias, sincronización silenciosa de cambios de ruta y streaming directo a la nube con SAS e idempotencia SHA-256.  

<img class="project-cover-img" src="/images/systems/delivery.png?raw=true"/>

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Abril 2025</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">ERP Comercial B2B y Aprovisionamiento Automático de Manifiestos en la Nube</span>

[Voyager Commercial ERP: Plataforma Empresarial B2B de Campañas y Manifiestos en la Nube](/es/pages/systems/commercial_management_platform.md)  
Plataforma empresarial contenerizada de 4 capas en .NET 8 que combina Blazor Interactive Server (Radzen UI), ASP.NET Core 8 Web API con autenticación Identity Bearer sin estado, PostgreSQL 16 (JSONB) y generación OpenXML en memoria (ClosedXML). Conecta directamente la planeación comercial B2B con la ejecución en almacén al persistir campañas de forma atómica, sintetizar manifiestos Excel en RAM con metadatos embebidos y aprovisionarlos automáticamente en SharePoint corporativo vía Microsoft Entra ID y Graph API.  

<img class="project-cover-img" src="/images/systems/commercial_portada.png?raw=true"/>

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Julio 2024</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">Recursos Humanos Empresarial, Licencias de Flota y Cumplimiento Documental</span>

[Plataforma Empresarial de Recursos Humanos, Licencias de Flota y Cumplimiento Documental](/es/pages/systems/hr_workforce_platform.md)  
Solución contenerizada en .NET 8 que integra una Progressive Web App en Blazor WebAssembly, ASP.NET Core 8 Web API, PostgreSQL 16 con migraciones automáticas DbUp, Azure Blob Storage y pruebas automatizadas de integración con xUnit. Automatiza auditorías de alta de personal, alertas de vencimiento de licencias de operadores, optimización dual de fotografías (ImageSharp), bóveda documental privada mediante tokens SAS efímeros y expedientes PDF vectoriales (QuestPDF) en milisegundos con enlaces verificables a la nube.  

<img class="project-cover-img" src="/images/systems/rh.png?raw=true"/>

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Mayo 2024</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">Banca Minorista Core, Clasificación Crediticia y Base de Datos Distribuida</span>

[Plataforma Bancaria Core, Evaluación de Riesgo Crediticio y SQL Server Distribuido](/es/pages/database/banking_application.md)  
Plataforma de banca minorista y suscripción de riesgo crediticio construida sobre Microsoft SQL Server distribuido en contenedores Docker dentro de una red virtual aislada. Gobierna 12 entidades de negocio normalizadas: clasificación automatizada de prospectos con 15 indicadores socioeconómicos, laborales y de buró de crédito, embudo controlado de 3 etapas para alta de clientes, gestión del ciclo de vida de tarjetas de crédito y débito, control de liquidez en sucursales y cajeros ATM, y libro contable segregado entre transferencias interbancarias y retiros con código de seguridad.  

<img class="project-cover-img" src="/images/database/project_2.png?raw=true"/>

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

<span class="post-date-badge" style="display: inline-block; background: #f0f7fc; color: #267CB9; border: 1px solid #bcd6eb; border-radius: 4px; padding: 2px 10px; font-size: 11px; font-weight: 700; letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px;">Publicado: Noviembre 2020</span>

### <span class="blue-title" style="color: #267CB9; font-weight: 400;">Punto de Venta Multi-Sucursal (POS), Continuidad Offline y ERP de Inventario</span>

[Plataforma de Punto de Venta Multi-Sucursal (POS), Operación Offline y ERP de Inventario](/es/pages/systems/point_of_sale_erp.md)  
Sistema ERP de Punto de Venta e inventarios de 4 capas construido con .NET y Microsoft SQL Server para operar cadenas de tiendas sin interrupciones. Resuelve los retos críticos del comercio físico: cobro continuo sin internet con sincronización automática al reconectar, venta de artículos por código de barras y granel por peso fraccionario, promociones automatizadas por vigencia y volumen, 6 flujos auditados de inventario (ventas, compras en 2 etapas, transferencias inter-sucursal en 2 fases, merma, ajustes físicos y devoluciones), control de acceso en 6 roles (RBAC), topes máximos de efectivo en caja e integración directa con cajones electrónicos OPOS e impresoras térmicas.  

<img class="project-cover-img" src="/images/systems/punto de venta.png?raw=true"/>

<hr class="post-divider" style="border: 0; height: 2px; background: linear-gradient(to right, #267CB9 0%, #cbd5e1 35%, #e2e8f0 100%); margin: 34px 0 30px 0;" />

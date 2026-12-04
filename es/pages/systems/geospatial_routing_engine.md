---
layout: default
title: "Cartografía Geoespacial Autohospedada, Ruteo OSRM y Optimizador VRP de Flotas"
lang: es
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

# Cartografía Geoespacial Autohospedada, Ruteo OSRM y Optimizador VRP de Flotas

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Septiembre 2026</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto de Infraestructura Geoespacial e Investigación de Operaciones</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Cartografía Vectorial WebGL, Ruteo Vial Nacional y Optimización de Rutas con Capacidad y Ventanas Horarias (CVRPTW)</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">TileServer GL</span>
      <span class="tech-badge">OSRM (Open Source Routing Machine)</span>
      <span class="tech-badge">VROOM (Solucionador CVRPTW)</span>
      <span class="tech-badge">OpenMapTiles (MBTiles / Vector PBF)</span>
      <span class="tech-badge">MapLibre GL JS (WebGL)</span>
      <span class="tech-badge">Leaflet.js</span>
      <span class="tech-badge">Nginx (HTTP/2 y Caché en Borde)</span>
      <span class="tech-badge">Docker Compose y TLS Automático</span>
    </div>
  </div>
</div>

![Vista General de Cartografía Geoespacial y Optimización VRP](/images/systems/maps_cover.png)

---

## Resumen Ejecutivo

Las operaciones de logística de última milla de alto volumen ejecutan diariamente decenas de miles de renderizados de mapas, cálculos de matrices de distancia y optimizaciones de rutas con múltiples paradas. Depender de APIs comerciales de mapas a esa escala genera costos variables muy elevados por petición, límites estrictos de consumo y dependencia de terceros capaces de frenar la planeación diaria del despacho.

Para lograr **independencia operativa total con $0/mes en tarifas de APIs cartográficas externas**, diseñé y desplegué una **plataforma geoespacial y de optimización de rutas 100% autohospedada** sobre infraestructura Linux en contenedores. El sistema integra tres motores especializados de código abierto detrás de un proxy inverso con caché en borde: **TileServer GL** para cartografía vectorial acelerada por GPU a 60 FPS en todo México, **OSRM** para ruteo calle por calle y matrices de tiempo/distancia $N \times M$, y **VROOM** para optimización combinatoria de flotas capaz de resolver hasta **200 vehículos y 1,000 paradas por lote**.

---

## 1. Problemas Operativos Resueltos y Valor de Negocio

Los equipos nacionales de despacho de paquetería y carga enfrentan cuatro cuellos de botella recurrentes al escalar su operación:

### 1.1 Eliminación de Costos Crecientes en APIs Comerciales de Mapas y Matrices
Los proveedores comerciales cobran por separado cada carga de mapa, ruta paso a paso y celda de matriz de distancias, disparando la factura mensual cuando se evalúan cientos de combinaciones de paradas por ciclo de despacho. Alojar localmente el grafo vial nacional y la cartografía vectorial elimina los costos variables y habilita simulaciones y re-optimizaciones ilimitadas.

### 1.2 Eliminación de Planeación Manual y Recorridos Ineficientes
La planeación manual depende de la intuición del despachador, generando territorios traslapados, kilómetros innecesarios (rutas cruzadas) y entregas fuera de horario. El optimizador combinatorio **CVRPTW** evalúa distancias y tiempos viales reales para secuenciar automáticamente las paradas, balancear el uso de la flota y evitar trayectorias que se cruzan sobre sí mismas.

### 1.3 Restricciones Logísticas del Mundo Real Dentro de la Optimización
Los algoritmos académicos de camino más corto fallan en transporte comercial porque ignoran restricciones físicas y operativas. La capa de optimización modela nativamente:
- **Capacidades Multidimensionales de Vehículos:** Cruza el peso y volumen cúbico de los envíos contra los límites de carga de cada unidad.
- **Equipamiento y Habilidades de Flota:** Asigna trabajos especializados únicamente a unidades calificadas (por ejemplo, cajas refrigeradas, rampas hidráulicas o flotas regionales dedicadas).
- **Ventanas Horarias y Prioridades de Cliente:** Respeta citas estrictas de recepción, tiempos de descarga en sitio y niveles de prioridad.
- **Descansos de Operador y Pernoctas en Carretera:** Incorpora pausas de comida y descansos nocturnos de hotel directamente en los itinerarios foráneos de varios días para mantener tiempos estimados de llegada (ETA) realistas y en cumplimiento.
- **Secuenciación de Recolección Posterior a Entrega:** Programa las recolecciones de logística inversa después de las entregas siempre que sea posible, evitando cargar peso innecesario durante todo el recorrido.

### 1.4 Lentitud por Alto Consumo de Ancho de Banda en Consolas de Despacho
Los mapas ráster tradicionales transfieren imágenes pesadas en cada zoom o desplazamiento, alentando los tableros de monitoreo en vivo. Migrar a **Vector Tiles** binarios comprimidos y renderizados directamente en la GPU del navegador entrega fluidez a 60 FPS y reduce drásticamente el consumo de tráfico del servidor.

---

## 2. Arquitectura del Sistema

La plataforma aísla las cargas intensivas de cartografía y optimización combinatoria respecto a los servidores transaccionales del ERP mediante una arquitectura contenerizada por capas:

```mermaid
flowchart TB
    subgraph Clients["1. Capa de Aplicaciones y Consumo"]
        DispatchUI["Portales de Despacho y Monitoreo<br/>MapLibre GL JS (WebGL 60 FPS) y Leaflet"]
        LegacyClients["Clientes Móviles y Estándar<br/>Respaldo Ráster de Alta Densidad (Retina)"]
        PlanningServices["Servicios de Planeación y Analítica<br/>Optimización por Lotes y Cálculo de ETAs"]
    end

    subgraph Edge["2. Proxy de Borde, TLS y Caché"]
        ReverseProxy["Nginx Reverse Proxy (HTTP/2 y TLS 1.3)<br/>• Compresión Protobuf al Vuelo<br/>• Caché Inmutable de 30 Días en Cliente<br/>• Renovación Automática de Certificados SSL"]
    end

    subgraph Engines["3. Motores Geoespaciales e Investigación de Operaciones"]
        Cartography["Motor de Cartografía Vectorial y Ráster<br/>TileServer GL<br/>• Vector Tiles Binarios y Estilo de Alto Contraste<br/>• Respaldo PNG Retina Bajo Demanda"]
        Routing["Motor de Ruteo Vial<br/>OSRM (C++)<br/>• Trayectorias Calle por Calle<br/>• Matrices Asimétricas NxM de Tiempo y Distancia"]
        Optimizer["Optimizador Combinatorio de Flotas<br/>VROOM (C++ Multi-Hilo)<br/>• Solucionador Metaheurístico CVRPTW<br/>• Hasta 200 Vehículos y 1,000 Paradas por Lote"]
    end

    subgraph Data["4. Conjuntos de Datos Geoespaciales Precompilados"]
        VectorDataset[("Dataset Nacional OpenMapTiles<br/>Vialidades, Etiquetas, POIs y Huellas de Edificios")]
        RoadGraph[("Grafo Vial Nacional Preindexado<br/>Sentidos Únicos, Giros Prohibidos y Perfiles de Velocidad")]
    end

    DispatchUI -->|"Vector Tiles y Estilos"| ReverseProxy
    LegacyClients -->|"Respaldo Ráster Retina"| ReverseProxy
    PlanningServices -->|"Peticiones de Ruteo y Optimización"| ReverseProxy

    ReverseProxy --> Cartography
    ReverseProxy --> Routing
    ReverseProxy --> Optimizer

    Optimizer -->|"Consulta Matriz NxM de Tiempos"| Routing
    Optimizer -->|"Obtiene Geometría Vial Exacta"| Routing

    Cartography -->|"Volumen de Solo Lectura"| VectorDataset
    Routing -->|"Grafo Mapeado en Memoria"| RoadGraph
```

---

## 3. Flujo de Optimización de Flotas de Extremo a Extremo

Cuando el equipo de planeación ejecuta un lote de ruteo, los motores de optimización y ruteo colaboran internamente antes de devolver itinerarios listos para renderizar y sus trayectorias exactas sobre calles reales:

```mermaid
sequenceDiagram
    autonumber
    actor Planner as Planeador / Servicio de Rutas
    participant Edge as Proxy de Borde
    participant VROOM as Optimizador VROOM
    participant OSRM as Motor Vial OSRM
    participant MapUI as Consola WebGL de Flota

    Planner->>Edge: Envía Perfil de Flota, Restricciones, Descansos y Paradas
    Edge->>VROOM: Despacha Lote de Optimización (Hasta 200 Vehículos / 1,000 Paradas)

    VROOM->>OSRM: Solicita Matriz Asimétrica NxM de Tiempos y Distancias Reales
    OSRM-->>VROOM: Devuelve Duraciones y Distancias Métricas sobre Vialidades

    Note over VROOM: Optimización Metaheurística Multi-Hilo<br/>Balancea Capacidades, Ventanas Horarias, Habilidades, Comidas y Pernoctas

    VROOM->>OSRM: Solicita Polilíneas Exactas para la Secuencia Óptima
    OSRM-->>VROOM: Devuelve Geometrías GeoJSON Calle por Calle

    VROOM-->>Edge: Entrega Rutas Óptimas, ETAs, Carga y Diagnóstico de No Asignadas
    Edge-->>Planner: Devuelve Plan Estructurado de Despacho

    Planner->>MapUI: Dibuja Rutas por Color y Secuencia Numerada de Paradas
    MapUI->>Edge: Solicita Mosaicos Vectoriales del Mapa Base
    Edge-->>MapUI: Sirve Vector Tiles Comprimidos para Renderizado GPU a 60 FPS
```

---

## 4. Infraestructura, Rendimiento y Confiabilidad

El stack geoespacial está diseñado para operar completamente *on-premise* o en nodos de nube privada con mínimo mantenimiento operativo:

- **Micro-Stack Contenerizado:** Cada motor (proxy inverso, servidor de mosaicos vectoriales, motor de ruteo vial, solucionador VRP y gestor automático de certificados TLS) se ejecuta en un contenedor Linux aislado mediante Docker Compose con volúmenes de datos en modo solo lectura.
- **Cartografía de Alto Contraste y Renderizado Dual:** Sirve un estilo visual limpio y neutro diseñado específicamente para que las rutas de colores, marcadores y mapas de calor destaquen de inmediato, manteniendo renderizado ráster PNG Retina para dispositivos sin soporte WebGL.
- **Compresión y Caché Agresivo en Borde:** Nginx aplica compresión al vuelo sobre mosaicos binarios Protocol Buffer y configura cabeceras de caché inmutable por 30 días, eliminando descargas repetitivas durante las jornadas de monitoreo.
- **Mantenimiento Sin Interrupciones y Diagnóstico:** Validaciones automáticas verifican certificados TLS, entrega vectorial, respaldo ráster y disponibilidad de ruteo antes de recargar el proxy en caliente sin cortar sesiones activas. Incluye un inspector cartográfico ligero para auditar precisión de coordenadas, comparar capas vectoriales/ráster y verificar cobertura regional en los principales centros logísticos del país.

---

## 5. Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **Visualización en Cliente** | **MapLibre GL JS**, **Leaflet.js** | Renderizado vectorial acelerado por GPU a 60 FPS, polilíneas interactivas, marcadores y mapas de calor |
| **Proxy de Borde y Seguridad** | **Nginx (Alpine)**, **Let's Encrypt / Certbot** | Multiplexado HTTP/2, terminación TLS 1.3, compresión Protobuf, control CORS y caché inmutable de 30 días |
| **Cartografía Vectorial y Ráster** | **TileServer GL**, **OpenMapTiles (MBTiles / PBF)** | Entrega autohospedada de cartografía nacional en formato vectorial WebGL y respaldo ráster Retina |
| **Ruteo Vial y Matrices** | **OSRM (Open Source Routing Machine)** | Ruteo punto a punto en sub-milisegundos y matrices asimétricas $N \times M$ sobre topología vial real |
| **Optimización Combinatoria** | **VROOM (Motor Metaheurístico C++)** | Secuenciación multi-hilo CVRPTW con capacidades, habilidades, ventanas horarias, descansos y pernoctas |
| **Infraestructura y Automatización** | **Docker**, **Docker Compose**, **Automatización Linux** | Despliegue reproducible aislado de terceros, montajes de solo lectura y verificaciones automáticas de salud |

---

## 6. Mejoras Operativas e Impacto Medible

- **$0/Mes en Tarifas Externas de Mapas y Ruteo:** Reemplazó APIs comerciales cobradas por petición (mapas, matrices y ruteo) con infraestructura 100% propia capaz de atender consultas internas ilimitadas.
- **Más de 80% de Reducción en Ancho de Banda:** Migrar de mosaicos ráster PNG a Vector Tiles binarios comprimidos con caché inmutable de 30 días redujo drásticamente el consumo de red y elevó la fluidez a 60 FPS.
- **Planeación de Flotas a Escala Empresarial:** Permite optimizar simultáneamente hasta **200 vehículos heterogéneos y 1,000 paradas por lote**, reduciendo tiempos manuales de despacho mientras respeta sentidos viales reales, capacidades, ventanas horarias y normativa de descanso.
- **Cero Cuellos de Botella de Terceros:** Eliminó límites de cuota y riesgos de caída de proveedores externos durante temporadas pico de envíos.

---

[Volver al Portafolio](../../index.md)

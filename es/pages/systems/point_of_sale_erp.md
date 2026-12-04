---
layout: default
title: "Plataforma de Punto de Venta Multi-Sucursal (POS), Operación Offline y ERP de Inventario"
lang: es
ref: pos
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

# Plataforma de Punto de Venta Multi-Sucursal (POS), Operación Offline y ERP de Inventario

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Noviembre 2020</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto Líder de Software y Desarrollador de Sistemas</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Operación Retail Multi-Sucursal, Cobro POS Offline-First, Control de Inventario y Auditoría de Efectivo</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">ERP de Escritorio .NET (4 Capas)</span>
      <span class="tech-badge">Microsoft SQL Server</span>
      <span class="tech-badge">Motor de Sincronización Offline XML</span>
      <span class="tech-badge">Cajones OPOS e Impresoras Térmicas</span>
      <span class="tech-badge">Gobernanza de Inventario Multi-Sucursal</span>
      <span class="tech-badge">Control de Acceso en 6 Roles (RBAC)</span>
    </div>
  </div>
</div>

![Arquitectura de Punto de Venta Multi-Sucursal](/images/systems/pos_cover.png)

---

## Resumen Ejecutivo

Diseñada y desplegada para cadenas comerciales con múltiples sucursales, esta **Plataforma de Punto de Venta (POS) y ERP de Inventarios** resuelve los tres mayores riesgos operativos del comercio físico: **cajas detenidas durante caídas de internet**, **merma y pérdida de inventario en transferencias o recepciones**, y **faltantes de efectivo entre turnos de cajeros**.

Construida sobre una arquitectura desacoplada de 4 capas en **.NET**, respaldada por **Microsoft SQL Server** y un **motor local de sincronización offline**, permite que cada terminal de tienda opere al 100% de velocidad sin depender de conectividad, mientras mantiene gobernanza financiera centralizada, promociones automáticas por volumen, transferencias inter-sucursal en dos fases y control directo sobre cajones electrónicos e impresoras térmicas.

---

## 1. Problemas Operativos de Retail Resueltos

Las cadenas físicas enfrentan una tensión constante entre la **velocidad de cobro en mostrador** y el **control estricto de contabilidad e inventario en corporativo**. La plataforma resuelve cinco retos críticos:

### 1.1 Continuidad Total en Caja (Sincronización Offline-First)
En sistemas POS dependientes de la nube, perder internet detiene las cajas de inmediato, provocando filas y ventas perdidas. Para garantizar **100% de disponibilidad en tienda**:
- **Caché Local por Sucursal:** Cada terminal conserva una copia local sincronizada del catálogo de su sucursal, reglas de impuestos, promociones vigentes y folios secuenciales.
- **Cobro Ininterrumpido Sin Red:** Si cae el enlace, la caja sigue descontando inventario local, abre el cajón de efectivo, imprime el ticket al cliente y resguarda la venta en una cola local pendiente.
- **Conciliación Automática en Segundo Plano:** Monitores de conectividad detectan el regreso del enlace con SQL Server central y sincronizan automáticamente ventas, compras y movimientos de caja pendientes sin intervención del cajero.

### 1.2 Control Integral de Inventario (6 Flujos Auditados)
Los ajustes libres de existencias son una de las principales causas de robo hormiga y pérdida administrativa. En su lugar, la plataforma impone **seis flujos seriados y auditados**, registrando en cada partida al empleado responsable, fecha/hora, folio de sucursal y la fotografía exacta de **existencia anterior vs. nueva existencia**:
1. **Ventas en Mostrador (Serie `VE`):** Descuento inmediato de inventario registrando precio de venta, costo de proveedor (para margen neto), impuestos y descuentos aplicados.
2. **Transferencias Inter-Sucursal en Dos Fases (Serie `TR`):** Elimina mercancía extraviada en tránsito. La sucursal origen emite un folio `TR` que descuenta su inventario; la sucursal destino debe validar ese folio exacto al recibir físicamente la mercancía para incrementar su stock, registrando tanto a quien envía como a quien recibe.
3. **Compras a Proveedor en Dos Etapas (Serie `CO`):** Aplica segregación de funciones separando la **recepción física en almacén** (actualiza stock y costo) de la **liquidación financiera de factura** (realizada después por administración/tesorería).
4. **Control de Merma y Caducidad (Serie `ME`):** Aísla mercancía dañada o caducada de los ajustes generales para medir el desperdicio operativo real por tienda y departamento.
5. **Ajustes por Auditoría Física:** Concilia conteos físicos en anaquel contra existencias del sistema bajo credenciales restringidas de ajustador.
6. **Devoluciones de Clientes:** Procesa devoluciones post-venta con trazabilidad completa al folio original.

### 1.3 Cobro Dual (Pieza y Granel) y Motor Automático de Promociones
- **Códigos por Unidad y Venta a Granel:** Soporta escaneo de códigos primarios y secundarios para artículos empaquetados, además de cálculo fraccionario de peso/cantidad para productos a granel con descuento proporcional de inventario.
- **Promociones Automáticas por Vigencia y Volumen:** En lugar de permitir descuentos manuales arbitrarios en caja, las campañas se configuran centralmente con fechas de vigencia y umbrales de volumen; al escanear, el motor calcula y aplica automáticamente la bonificación exacta.

### 1.4 Seguridad de Efectivo, Topes Máximos y Cortes de Turno
- **Topes Máximos de Efectivo por Sucursal:** Monitorea la acumulación real de efectivo en caja (ventas + entradas de fondo de cambio − retiros de seguridad) alertando cuando debe realizarse un depósito a bóveda.
- **Apertura Controlada por Hardware (OPOS):** El cajón de efectivo permanece bloqueado y solo recibe pulso electrónico de apertura tras una venta o movimiento autorizado de entrada/salida de dinero.
- **Entrega de Turno y Corte de Caja:** Registra entradas y salidas de cajeros con fondos iniciales/finales y genera reportes detallados de ventas y utilidad por departamento y producto.

### 1.5 Administración Fiscal y Operativa Multi-Sucursal
Una sola base empresarial gobierna múltiples tiendas (`Sucursales`) configurando independientemente razón comercial, domicilio fiscal y RFC en tickets térmicos, reglas regionales de IVA, surtido activo, alertas de stock mínimo y rutinas operativas periódicas.

---

## 2. Arquitectura Operativa de Extremo a Extremo

El siguiente diagrama ilustra cómo interactúan la terminal de mostrador, los periféricos físicos, el motor de continuidad offline y la base de datos central en SQL Server:

```mermaid
flowchart TD
    subgraph Storefront["1. Terminal de Mostrador y Capa de Hardware"]
        CheckoutUI["Interfaz Rápida de Caja y Operaciones<br/>Flujos Acelerados por Teclado (F1/F2/F10/F12)"]
        Peripherals["Periféricos Físicos POS<br/>Cajón Electrónico OPOS e Impresora Térmica"]
        RBAC["Control de Acceso en 6 Roles (RBAC)<br/>Cajero | Ajustador | Secretaria | Gerente | Almacenista | Admin"]
    end

    subgraph BusinessEngine["2. Reglas de Retail y Motor de Continuidad Offline"]
        PromoEngine["Motor de Precios, Impuestos y Promociones<br/>Cálculo Pieza/Granel, Márgenes y Descuentos por Volumen"]
        InventoryFlows["Controlador de 6 Flujos de Inventario<br/>Ventas (VE) | Compras (CO) | Transferencias (TR)<br/>Merma (ME) | Ajustes | Devoluciones"]
        OfflineSync["Motor de Continuidad Offline-First<br/>Caché Local de Catálogo y Sincronización en Segundo Plano"]
    end

    subgraph CentralDB["3. Base de Datos Empresarial Central (Microsoft SQL Server)"]
        ACID["Motor Transaccional ACID<br/>Compromiso Atómico Multi-Partida / Rollback Seguro"]
        MasterData["Libro Maestro Multi-Sucursal<br/>Sucursales, Proveedores, Departamentos, SKUs y Turnos"]
    end

    RBAC --> CheckoutUI
    CheckoutUI --> Peripherals
    CheckoutUI --> PromoEngine
    PromoEngine --> InventoryFlows
    InventoryFlows -->|"En Línea: Commit Atómico Inmediato"| ACID
    InventoryFlows -->|"Sin Red: Cola Local y Sincronización al Reconectar"| OfflineSync
    OfflineSync -->|"Volcado Automático en Segundo Plano"| ACID
    ACID --> MasterData
```

---

## 3. Flujos Críticos de Negocio

### 3.1 Cobro Resiliente Offline y Sincronización Autónoma

```mermaid
sequenceDiagram
    autonumber
    actor Cashier as Cajero de Tienda
    participant POS as Motor de Cobro POS
    participant Hardware as Cajón OPOS e Impresora Térmica
    participant LocalCache as Cola Local Offline
    participant SQL as SQL Server Central

    Cashier->>POS: Escanea Código de Artículo (Primario / Secundario)
    Note over POS: Valida Stock de Sucursal, Modo Pieza vs. Granel,<br/>Calcula IVA y Evalúa Promociones Vigentes por Volumen
    Cashier->>POS: Confirma Cobro (Captura Efectivo Recibido)
    POS->>LocalCache: Descuenta Stock Local y Genera Folio Seriado (VE)
    POS->>Hardware: Dispara Apertura de Cajón e Imprime Ticket Fiscal

    alt Base Central Disponible
        POS->>SQL: Ejecuta Transacción Atómica de Venta (Encabezado + Detalle + Stock)
        SQL-->>POS: Transacción Confirmada
        POS->>LocalCache: Marca Venta como Sincronizada
    else Caída de Red Detectada
        POS->>LocalCache: Marca Venta como Pendiente de Sincronización
        Note over LocalCache,SQL: La Caja Continúa Vendiendo Sin Ninguna Interrupción
        loop Monitor de Conectividad en Segundo Plano
            LocalCache->>SQL: Sincroniza Automáticamente Ventas y Compras al Reconectar
            SQL-->>LocalCache: Confirma Conciliación en Base Central
        end
    end
```

### 3.2 Transferencia Inter-Sucursal en Dos Fases

Para impedir pérdidas al mover mercancía entre tiendas, el inventario nunca se altera en un solo paso sin validación:

```mermaid
sequenceDiagram
    autonumber
    actor OriginStaff as Personal Sucursal Origen
    participant OriginPOS as Terminal Origen
    participant SQL as SQL Server Central
    participant DestPOS as Terminal Destino
    actor DestStaff as Personal Sucursal Destino

    OriginStaff->>OriginPOS: Selecciona Tienda Destino y Escanea Mercancía Saliente
    OriginPOS->>SQL: Registra Manifiesto de Transferencia (Serie TR) en Transacción Atómica
    Note over SQL: Guarda Usuario Emisor, Fecha, Stock Anterior<br/>y Descuenta Inmediatamente Inventario de Origen
    SQL-->>OriginPOS: Emite Folio Seriado de Transferencia (En Tránsito)

    Note over OriginStaff,DestStaff: Traslado Físico de Mercancía entre Sucursales

    DestStaff->>DestPOS: Ingresa Folio de Transferencia (Serie TR) en Tienda Destino
    DestPOS->>SQL: Consulta Manifiesto Pendiente Asignado a la Sucursal
    SQL-->>DestPOS: Muestra Mercancía y Cantidades Esperadas
    DestStaff->>DestPOS: Confirma Recepción Física
    DestPOS->>SQL: Compromete Recepción (Registra Receptor, Fecha e Incrementa Stock Destino)
```

---

## 4. Gobernanza por Roles y Segregación Operativa de Funciones

Para proteger el patrimonio de la tienda y prevenir fraudes internos, el sistema impone una **jerarquía de 6 niveles de acceso**:

| Rol en Tienda | Alcance Operativo Autorizado | Controles Financieros y de Inventario |
| :--- | :--- | :--- |
| **1. Cajero** | Cobro rápido en mostrador, consulta de artículos, registro de entradas/salidas de efectivo y cierre de turno. | No puede modificar precios, alterar existencias históricas ni autorizar pagos a proveedores. |
| **2. Ajustador de Inventario** | Auditorías físicas de inventario y registro de merma o caducidad. | Todo movimiento guarda identidad del ajustador y la foto de existencia anterior vs. ajustada. |
| **3. Almacenista** | Recepción física de mercancía de proveedores y gestión de transferencias entre sucursales. | Recibe stock físico en almacén, pero no puede marcar facturas de proveedor como liquidadas. |
| **4. Secretaria Administrativa** | Catálogo de proveedores, departamentos y liquidación financiera de facturas de compra. | Separa el pago de cuentas por pagar respecto a la recepción física en almacén. |
| **5. Gerente de Sucursal** | Configuración de promociones, tareas recurrentes de tienda, cortes de caja y reportes de inventario. | Visibilidad completa de utilidad por tienda, diferencias de turno y alertas de stock mínimo. |
| **6. Administrador** | Configuración fiscal multi-sucursal, gestión de usuarios/credenciales y parámetros globales. | Gobierno centralizado de todas las tiendas, tasas fiscales y topes de seguridad. |

---

## 5. Infraestructura, Integración de Hardware y Stack Tecnológico

La plataforma fue pensada para entornos comerciales reales con enlaces de internet inestables y alta exigencia de respuesta en caja:

- **Arquitectura Desacoplada en 4 Capas:** Separa la interfaz de mostrador acelerada por teclado, las reglas comerciales y de promociones, la capa de acceso/sincronización y la base de datos central para facilitar mantenimiento y evolución.
- **Topología Híbrida Terminal Local + Servidor Central:** Cada caja mantiene caché local de catálogo, impuestos, promociones y cola offline, sincronizando automáticamente hacia **Microsoft SQL Server** central cuando hay red.
- **Control Nativo de Periféricos Retail:** Integración directa con cajones electrónicos **OPOS (Microsoft Point of Service)** e impresoras térmicas de tickets para asegurar apertura controlada e impresión fiscal por sucursal.
- **Seguridad Transaccional ACID:** Cada venta, compra o transferencia corre dentro de transacciones atómicas con reversión automática ante fallos, evitando desfasamientos entre encabezados, partidas y existencias.

### Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **Cliente de Mostrador** | **ERP de Escritorio .NET (4 Capas)** | Cobro ágil por teclado, flujos de inventario y reportes gerenciales |
| **Continuidad Offline** | **Caché Local por Sucursal y Monitores de Red** | Ventas ininterrumpidas sin internet y conciliación automática al reconectar |
| **Base de Datos Central** | **Microsoft SQL Server (Transacciones ACID)** | Libro maestro multi-sucursal, folios seriados, márgenes y auditoría de turnos |
| **Capa de Hardware Retail** | **OPOS / Microsoft Point of Service**, **Impresoras Térmicas** | Liberación segura de cajón electrónico e impresión fiscal de comprobantes |
| **Seguridad y Gobernanza** | **Control de Acceso en 6 Roles (RBAC)** | Segregación estricta entre caja, almacén, administración y gerencia |

---

## 6. Mejoras Operativas e Impacto de Negocio

- **100% Continuidad en Caja Ante Caídas de Internet:** La cola local offline con sincronización automática eliminó ventas perdidas y filas detenidas durante fallos de conectividad.
- **Eliminación de Merma en Tránsito entre Tiendas:** Exigir envío y recepción validada en dos fases cerró el principal punto ciego en transferencias inter-sucursal.
- **Reducción de Errores y Fraude por Segregación de Funciones:** Separar la recepción física del pago a proveedores —y automatizar promociones en vez de descuentos manuales— protegió los márgenes y la exactitud del inventario.
- **Control Real de Efectivo y Turnos:** Topes máximos en caja, cajones controlados por OPOS y cortes ciegos brindaron a los gerentes visibilidad inmediata sobre diferencias de efectivo y rentabilidad neta por departamento.

---

[Volver al Portafolio](../../index.md)

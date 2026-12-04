---
layout: default
title: "Plataforma Bancaria Core, Evaluación de Riesgo Crediticio y Transacciones Distribuidas"
lang: es
ref: banking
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

# Plataforma Bancaria Core, Evaluación de Riesgo Crediticio y Transacciones Distribuidas

<div class="project-meta-card">
  <div class="project-meta-grid">
    <div class="project-meta-item">
      <span class="project-meta-label">Publicado</span>
      <span class="project-meta-value">Mayo 2024</span>
    </div>
    <div class="project-meta-item">
      <span class="project-meta-label">Rol</span>
      <span class="project-meta-value">Arquitecto Backend y de Bases de Datos</span>
    </div>
    <div class="project-meta-item full-width">
      <span class="project-meta-label">Dominio</span>
      <span class="project-meta-value">Banca Minorista Core, Suscripción de Riesgo Crediticio, Liquidez en Sucursales/ATM y Gobernanza Financiera</span>
    </div>
  </div>
  <div class="project-meta-item">
    <span class="project-meta-label">Stack Tecnológico</span>
    <div class="project-stack-list">
      <span class="tech-badge">Stack Empresarial .NET 8</span>
      <span class="tech-badge">Blazor WebAssembly</span>
      <span class="tech-badge">API Bancaria RESTful</span>
      <span class="tech-badge">Microsoft SQL Server Distribuido</span>
      <span class="tech-badge">Docker y Red Virtual Aislada</span>
      <span class="tech-badge">Modelo de Clasificación de Riesgo</span>
      <span class="tech-badge">Control de Acceso por Roles</span>
    </div>
  </div>
</div>

![Arquitectura de Banca Minorista Core](/images/database/mathfinity_cover.png)

---

## Resumen Ejecutivo

Esta plataforma fue diseñada para modernizar y centralizar los flujos operativos esenciales de una institución de banca minorista. Construida sobre una **arquitectura distribuida de Microsoft SQL Server en contenedores Docker**, unifica la **evaluación crediticia basada en datos**, el **alta asistida de clientes por asesores**, la **emisión de cuentas corrientes y tarjetas duales (Crédito y Débito)**, el **control de efectivo en sucursales y cajeros ATM**, y el **procesamiento transaccional auditable**.

Al separar estrictamente a los prospectos de los tarjetahabientes activos e imponer controles relacionales en cada movimiento financiero, la plataforma elimina cuellos de botella de evaluación manual, reduce la exposición a cartera vencida y garantiza auditabilidad de extremo a extremo entre sucursales, canales digitales y cajeros automáticos.

---

## 1. Problemas Bancarios Resueltos y Valor de Negocio

La banca minorista exige equilibrar dos prioridades en tensión: **acelerar la colocación de productos financieros** manteniendo **estrictos controles de riesgo y contabilidad**. La plataforma resuelve cinco retos clave:

### 1.1 Evaluación Objetiva de Riesgo Crediticio (Modelo de 15 Factores)
Las evaluaciones manuales son lentas, inconsistentes entre sucursales y susceptibles a sesgos humanos. Para estandarizar la originación, cada solicitante es evaluado con **15 indicadores socioeconómicos, laborales y de buró de crédito** antes de autorizar una línea:
- **Capacidad Financiera y Flujo de Efectivo:** Ingreso anual verificado, años continuos de antigüedad laboral, estatus de empleo y sector económico.
- **Buró de Crédito e Historial de Pago:** Calificación crediticia externa, razón deuda-ingreso vigente, antecedentes de incumplimiento y relación previa con el banco.
- **Perfil Demográfico y Estabilidad:** Edad, estado civil, ciudadanía/residencia, identificación oficial verificada y zona postal.

Capturar estructuradamente estos 15 indicadores alimenta un modelo de clasificación que determina con objetividad si el prospecto califica para una **Tarjeta de Crédito Revolvente**, una **Tarjeta de Débito** o ambas.

### 1.2 Embudo Controlado de Alta en 3 Etapas
En muchos sistemas heredados, prospectos no verificados y solicitudes rechazadas conviven en las mismas tablas que los clientes activos, creando riesgos de cumplimiento. Esta plataforma impone un **embudo estricto de 3 etapas**:
1. **Captura de Prospecto:** El solicitante se registra en un repositorio aislado junto con sus 15 indicadores de riesgo.
2. **Dictamen de Asesor de Crédito:** Un asesor de sucursal revisa el resultado del modelo y registra formalmente la aprobación o rechazo independiente para Crédito y Débito, sellado con su identidad y fecha de evaluación.
3. **Conversión a Cliente y Cuenta Core:** Solo tras un dictamen aprobado el prospecto se convierte en **Cliente Activo**, habilitando automáticamente su **Cuenta Corriente** y credenciales de banca digital.

### 1.3 Ciclo de Vida Dual de Tarjetas (Crédito vs. Débito)
Una vez activa la Cuenta Corriente, el banco administra dos instrumentos financieros con reglas independientes:
- **Tarjetas de Crédito Revolventes:** Gobernadas por límite de crédito asignado, fecha de corte, fecha límite de pago, saldo dispuesto, vigencia, código de seguridad y NIP cifrado.
- **Tarjetas de Débito:** Vinculadas directamente al saldo líquido de la cuenta corriente, gobernadas por vigencia, código de seguridad y validación de NIP cifrado para ATM y puntos de venta.

### 1.4 Libro Transaccional Segregado (Transferencias vs. Retiros ATM)
En lugar de mezclar todas las operaciones en una tabla genérica con campos vacíos, el libro financiero separa cada operación en un **Registro Maestro de Transacción** (folio único, monto, fecha/hora, estatus de aprobación y cuenta origen) y dos sub-libros especializados:
- **Transferencias Electrónicas entre Cuentas:** Registra cuenta emisora y cuenta beneficiaria para trazabilidad completa.
- **Retiros en Efectivo con Código de Seguridad en ATM:** Vincula cada dispensación de efectivo sin tarjeta o en cajero directamente a la terminal física ATM que entregó el dinero.

### 1.5 Red de Sucursales y Liquidez de Bóveda en Cajeros ATM
- **Gobernanza de Sucursales:** Centraliza el directorio de sucursales físicas, ubicaciones y personal asignado (gerentes, asesores de crédito y personal operativo).
- **Control de Flota ATM y Efectivo en Caja:** Impone una regla física de hasta **3 terminales ATM por sucursal**, monitoreando en tiempo real el efectivo disponible en bóveda (`Cash in Box`) para prevenir desabastos y optimizar rutas de traslado de valores.

---

## 2. Arquitectura del Flujo Operativo

El siguiente diagrama ilustra cómo interactúan los canales bancarios, las reglas de riesgo crediticio, el ciclo de vida de cuentas y la base de datos distribuida:

```mermaid
flowchart TD
    subgraph Channels["1. Canales Bancarios y Portales Segregados por Rol"]
        AdvisorPortal["Portal de Asesores y Suscripción<br/>Evaluación de Prospectos y Alta de Clientes"]
        CustomerPortal["Operaciones de Clientes y Tarjetahabientes<br/>Consulta de Saldos, Transferencias y Validación NIP"]
        BranchAdmin["Administración de Sucursales y Red ATM<br/>Asignación de Personal y Monitoreo de Efectivo ATM"]
    end

    subgraph CoreBusiness["2. Motor de Reglas Bancarias y Riesgo Crediticio"]
        RiskModel["Clasificación Crediticia de 15 Factores<br/>Ingreso, Razón de Deuda, Buró,<br/>Antigüedad Laboral e Historial de Impagos"]
        Underwriting["Compuerta de Dictamen Crediticio<br/>Aprobación Independiente de Crédito y Débito"]
        AccountCore["Motor de Cuentas y Tarjetas<br/>Cuentas Corrientes, Límites, Ciclos de Corte y NIP"]
        LedgerEngine["Motor de Libro Transaccional<br/>Transferencias Inter-Cuenta y Retiros ATM con Código"]
    end

    subgraph DataGovernance["3. Base de Datos Distribuida e Infraestructura de Auditoría"]
        DistributedDB["Microsoft SQL Server Distribuido (Red Docker)<br/>Modelo Normalizado de 12 Entidades y Reglas Precompiladas"]
        Reporting["Analítica Ejecutiva de Cartera y Exportación a Excel"]
    end

    AdvisorPortal --> RiskModel
    RiskModel --> Underwriting
    Underwriting -->|"Prospecto Aprobado Convierte a Cliente"| AccountCore
    CustomerPortal --> AccountCore
    CustomerPortal --> LedgerEngine
    BranchAdmin --> LedgerEngine
    AccountCore --> DistributedDB
    LedgerEngine --> DistributedDB
    DistributedDB --> Reporting
```

---

## 3. Ciclo de Suscripción Crediticia y Conversión de Clientes

Desde una perspectiva de gobierno corporativo, cada nueva línea de crédito sigue una secuencia completamente auditable que enlaza al solicitante, al asesor dictaminador y a la cuenta resultante:

```mermaid
sequenceDiagram
    autonumber
    actor Applicant as Solicitante / Prospecto
    actor Advisor as Asesor de Crédito Bancario
    participant Underwriting as Motor de Riesgo y Dictamen
    participant CoreBank as Libro Bancario Core (SQL Server)

    Applicant->>Advisor: Presenta Solicitud de Tarjeta de Crédito / Débito
    Advisor->>Underwriting: Captura 15 Indicadores Socioeconómicos y de Buró
    Note over Underwriting: Evalúa Ingresos, Deuda, Puntaje de Buró,<br/>Antigüedad Laboral, Impagos Previos y Estabilidad
    Underwriting->>CoreBank: Registra Perfil de Prospecto Validado
    CoreBank-->>Advisor: Asigna Prospecto para Revisión y Dictamen

    Advisor->>Underwriting: Registra Dictamen Formal (Aprobación Crédito / Débito)
    Underwriting->>CoreBank: Guarda ID de Asesor, Fecha y Productos Autorizados

    alt Solicitud Aprobada
        CoreBank->>CoreBank: Convierte Prospecto (1:1) en Cliente Bancario Activo
        CoreBank->>CoreBank: Provisiona Cuenta Corriente y Emite Tarjetas Autorizadas
        CoreBank-->>Applicant: Activa Banca Digital e Instrumentos de Pago
    else Solicitud Rechazada
        CoreBank-->>Applicant: Conserva Registro Histórico de Auditoría Sin Crear Cuenta
    end
```

### Los 15 Indicadores de Suscripción Crediticia

| Dimensión de Evaluación | Indicadores Evaluados | Objetivo de Control de Riesgo |
| :--- | :--- | :--- |
| **Historial de Pago y Buró** | Puntaje Crediticio Externo, Historial de Impagos Previos, Cliente Existente del Banco | Identifica morosidad histórica y reconoce clientes establecidos con buen comportamiento de pago. |
| **Capacidad de Pago y Flujo** | Ingreso Bruto, Razón Deuda-Ingreso Vigente | Mide liquidez disponible y evita sobreendeudar al solicitante más allá de su capacidad sostenible. |
| **Estabilidad Laboral** | Estatus de Empleo, Años Continuos Laborados, Sector Económico | Evalúa continuidad de ingresos contemplando la volatilidad macroeconómica por industria. |
| **Verificación Demográfica (KYC)** | Edad, Estado Civil, Ciudadanía/Residencia, Licencia Verificada, Etnia, Código Postal | Completa la verificación Conoce a tu Cliente (KYC) y segmentación actuarial de riesgo. |

---

## 4. Modelo de Datos Empresarial y Auditabilidad Financiera

Para garantizar **cero redundancia de datos** y **estricta integridad referencial**, la base de datos se estructura en 12 entidades normalizadas desplegadas sobre instancias contenerizadas de SQL Server conectadas mediante una red virtual aislada:

![Modelo Entidad-Relación de Banca Core](/images/database/project_2.png)

### Controles de Gobernanza Integrados en el Modelo

| Dominio de Negocio | Entidades Principales | Controles Operativos y Financieros |
| :--- | :--- | :--- |
| **Originación y KYC** | `Prospect`, `Interest`, `Customer`, `User` | Ningún prospecto sin dictamen puede tener cuentas ni transaccionar. Todo cliente activo se vincula `1:1` a un dictamen aprobado y una identidad digital autenticada. |
| **Cuentas y Tarjetas** | `CurrentAccount`, `CreditCard`, `DebitCard` | Cada cliente posee una cuenta corriente (`1:1`) que gobierna hasta una tarjeta de crédito revolvente y una tarjeta de débito líquida, manteniendo saldos y líneas segregados. |
| **Libro Transaccional** | `Transaction`, `Transfer`, `WithDrawal` | Cada operación financiera genera un registro maestro inmutable y se especializa exclusivamente en transferencia electrónica o retiro físico en cajero. |
| **Red Física** | `Branch`, `Employee`, `ATM` | Cada empleado y cajero pertenece a una sucursal (con límite de `3` ATMs por sucursal), conciliando cada retiro contra la bóveda específica de la máquina. |

---

## 5. Infraestructura, Seguridad y Stack Tecnológico

Más allá de las reglas bancarias, la plataforma incorpora salvaguardas arquitectónicas diseñadas para auditoría y portabilidad entre ambientes:

- **Integridad Transaccional Protegida en Base de Datos:** Las aplicaciones externas no ejecutan consultas arbitrarias sobre tablas financieras. Todas las lecturas, dictámenes, autorizaciones de tarjetas y asientos contables pasan exclusivamente por procedimientos precompilados, mitigando manipulación indebida e inyección SQL.
- **Infraestructura Distribuida en Contenedores:** Los nodos de base de datos y servicios aplican aislamiento en contenedores Linux Docker unidos por una red virtual privada, facilitando reglas de firewall, escalabilidad de almacenamiento y entornos reproducibles.
- **Acceso Segregado y Verificación de Tarjetahabiente:** Separa estrictamente personal administrativo, asesores y clientes digitales mediante tokens autenticados, atribución de dictámenes y validación cifrada de NIP.
- **KPIs en Tiempo Real y Reportes Ejecutivos:** Los indicadores de cartera se calculan directamente en el motor de base de datos con exportación de libros Excel formateados generados en memoria.

### Stack Tecnológico

| Capa Arquitectónica | Tecnologías Utilizadas | Propósito en la Plataforma |
| :--- | :--- | :--- |
| **Canales Web** | **Blazor WebAssembly (.NET 8)** | Portales segregados por rol para asesores, clientes digitales y administración de red |
| **API de Aplicación y Riesgo** | **ASP.NET Core 8 Web API**, **Auth por Roles** | Integración del modelo de clasificación, flujos de alta y orquestación contable |
| **Base de Datos Financiera** | **Microsoft SQL Server Distribuido (3FN)** | Modelo normalizado de 12 entidades, libro ACID y procedimientos precompilados |
| **Infraestructura y Aislamiento** | **Docker**, **Red Virtual Bridge Aislada** | Despliegue distribuido en contenedores con fronteras de red estrictas |
| **Analítica Ejecutiva** | **Agregación KPI en BD**, **OpenXML en Memoria** | Métricas de cartera en vivo y exportaciones de auditoría en Excel sin disco |

---

## 6. Mejoras Operativas e Impacto de Negocio

- **Originación Crediticia Estandarizada:** Evaluar cada solicitud con 15 indicadores consistentes redujo la variabilidad subjetiva entre sucursales y disminuyó la exposición a impagos.
- **Separación Estricta de Cumplimiento:** Aislar prospectos no verificados de clientes activos evitó contaminación regulatoria y contable en los libros de cuentas y tarjetas.
- **Trazabilidad Financiera y Física Completa:** Segregar transferencias electrónicas de retiros en ATM —y ligar cada retiro al efectivo real en bóveda de la máquina— mejoró la conciliación y previno cajeros sin liquidez.
- **Gobernanza Lista para Auditoría:** Las reglas precompiladas y el linaje `1:1` entre dictamen y cuenta garantizan que toda tarjeta activa se rastree hasta una autorización formal documentada.

---

[Volver al Portafolio](../../index.md)

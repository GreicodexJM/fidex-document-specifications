<div align="center">

<a href="https://github.com/GreicodexJM/fidex-protocol">
  <img src="docs/assets/fidex-as5-logo.png" alt="FideX AS5 — Estándar B2B Farmacéutico" width="480"/>
</a>

<br/>

<a href="https://github.com/GreicodexJM">
  <img src="https://avatars.githubusercontent.com/GreicodexJM?v=4" width="28" style="border-radius:6px;vertical-align:middle" alt="Greicodex"/>
</a>
&nbsp;<sub>Desarrollado por <strong><a href="https://github.com/GreicodexJM">Greicodex</a></strong></sub>

<br/><br/>

[![Versión del Esquema](https://img.shields.io/badge/versión--esquema-v1.8.0-blue)](CHANGELOG.md)
[![JSON Schema](https://img.shields.io/badge/JSON%20Schema-2020--12-green)](https://json-schema.org/draft/2020-12/schema)
[![Cumplimiento GS1](https://img.shields.io/badge/GS1-LATAM%20Compliant-orange)](docs/es/05-fiscal-venezolano.md)

</div>

> 🇬🇧 [English version](README.md)

---

## ¿Qué es este repositorio?

Este repositorio es la **fuente canónica de verdad** para todos los formatos de payload de documentos de negocios intercambiados a través del [protocolo FideX AS5](https://github.com/greicodex/fidex-protocol). Define, valida y documenta la estructura JSON de cada tipo de documento B2B en la cadena de suministro farmacéutica venezolana.

El estándar FideX une el EDI empresarial B2B (GS1/AS5) con los requisitos fiscales venezolanos (SENIAT/SUDEBAN), permitiendo el intercambio de documentos seguro, trazable y legalmente conforme entre laboratorios, distribuidores (droguerías) y farmacias.

## Perfil Financiero 1.0 (Borrador, Sin Publicar)

El repositorio también define documentos financieros para empresas de todos los
tamaños, con conceptos ISO 20022, SWIFT, GS1 y UN/EDIFACT en el sobre JSON FideX existente.
Consultar la [especificación financiera](docs/es/14-perfil-financiero.md) y los
[mapeos, requisitos de conectores y hoja de ruta](docs/es/15-interoperabilidad-financiera.md).
Para tesorería banco-empresa, la [alineación con ISO 20022](docs/es/17-alineacion-iso20022.md)
relaciona campo por campo las instrucciones de pago, los estados de pago y los reportes
de cuenta con `pain.001`, `pain.002` y `camt.052/053/054`.
Son contratos propuestos, no conexiones bancarias operativas ni certificación de estándares.

| Documento | `document_type` | Esquema |
|---|---|---|
| Directorio de cuentas | `FIDEX_BANK_ACCOUNT_JSON` | [bank-account](schemas/bank-account/fidex-bank-account.schema.json) |
| Estado / intradía / notificación | `FIDEX_ACCOUNT_REPORT_JSON` | [account-report](schemas/account-report/fidex-account-report.schema.json) |
| Pago individual / lote | `FIDEX_PAYMENT_INSTRUCTION_JSON` | [payment-instruction](schemas/payment-instruction/fidex-payment-instruction.schema.json) |
| Estado / devolución | `FIDEX_PAYMENT_STATUS_JSON` | [payment-status](schemas/payment-status/fidex-payment-status.schema.json) |
| Solicitud de cobro | `FIDEX_COLLECTION_REQUEST_JSON` | [collection-request](schemas/collection-request/fidex-collection-request.schema.json) |
| Aplicación a facturas y retenciones | `FIDEX_REMITTANCE_ADVICE_JSON` | [remittance-advice](schemas/remittance-advice/fidex-remittance-advice.schema.json) |
| Conciliación banco-ERP | `FIDEX_RECONCILIATION_JSON` | [reconciliation](schemas/reconciliation/fidex-reconciliation.schema.json) |
| Posición de caja en moneda nativa | `FIDEX_CASH_POSITION_JSON` | [cash-position](schemas/cash-position/fidex-cash-position.schema.json) |

Los montos financieros son cadenas decimales exactas en su moneda real; los precios
comerciales existentes se conservan. Empezar por el
[pago a proveedor](examples/payment-instruction/01-payment-instruction.json) o ejecutar
`make validate-finance`. `make validate-all` incluye ejemplos comerciales y financieros.

---

## 📋 Tipos de Documentos (v1.1 — Ciclo Fiscal Completo)

| Documento | Enum `document_type` | `doc_type` / `retention_type` | Nombre Venezolano | Descripción |
|---|---|---|---|---|
| Ficha de Cliente | `GS1_CUSTOMER_MASTER_JSON` | — | Ficha de Cliente | Datos maestros de farmacias/droguerías con permisos SICM |
| Catálogo de Productos | `GS1_CATALOG_JSON` | `DELTA_UPDATE` / `FULL_SYNC` | Catálogo / Lista de Precios | SKUs, precios multi-nivel, inventario en tiempo real |
| Orden de Compra | `GS1_ORDER_JSON` | `PURCHASE_ORDER` | Orden de Compra | Solicitud iniciada por el comprador |
| Presupuesto | `GS1_ORDER_JSON` | `QUOTE` | Presupuesto | Respuesta cotizada del proveedor |
| Orden Confirmada | `GS1_ORDER_JSON` | `ORDER_CONFIRMED` | Orden Confirmada | Comprador confirma el presupuesto del proveedor |
| Nota de Entrega | `GS1_DESADV_JSON` (alias obsoleto `GS1_DESPATCH_ADVICE_JSON`) | `DESPATCH_ADVICE` | Nota de Entrega / ASN | Aviso de despacho con uno o varios bultos SSCC, trazabilidad de lotes y extensión opcional de comercio exterior |
| Factura | `GS1_INVOICE_JSON` | `INVOICE` | Factura | Documento fiscal con cumplimiento multi-moneda SENIAT |
| **Nota de Crédito** | `GS1_INVOICE_JSON` | **`CREDIT_NOTE`** | **Nota de Crédito** | **Reduce una factura previa (devoluciones, ajustes de precio)** |
| **Nota de Débito** | `GS1_INVOICE_JSON` | **`DEBIT_NOTE`** | **Nota de Débito** | **Incrementa una factura previa (cargos omitidos, correcciones)** |
| **Retención IVA** | `GS1_RETENTION_JSON` | **`RETENTION_IVA`** | **Comp. Retención IVA** | **75% retención IVA por Contribuyentes Especiales (Prov. 049/056)** |
| **Retención ISLR** | `GS1_RETENTION_JSON` | **`RETENTION_ISLR`** | **Comp. Retención ISLR** | **Retención ISLR según Decreto 1808 Tabla 26** |
| **Datos para la Declaración de Aduanas** | `FIDEX_CUSTOMS_DECLARATION_JSON` | **`CUSTOMS_DECLARATION_DATA`** | **Datos para la DUA** | **Borrador: conjunto de datos neutro para preparar una declaración de aduanas** |
| **Aviso de Desaduanamiento** | `FIDEX_CUSTOMS_CLEARANCE_JSON` | **`CUSTOMS_CLEARANCE_NOTICE`** | **Aviso de Desaduanamiento** | **Borrador: tributos pagados, fecha de levante y costo nacionalizado por producto y lote** |

Comercio exterior y aduanas (borrador, sin publicar): ver [docs/es/16-comercio-exterior-aduanas.md](docs/es/16-comercio-exterior-aduanas.md).

---

## 🗂 Estructura del Repositorio

```
fidex-document-specs/
├── README.md                          # Versión en inglés
├── README.es.md                       # Este archivo (español)
├── CHANGELOG.md                       # Historial de versiones
├── Makefile                           # Comandos para desarrolladores
├── package.json                       # ajv-cli + prettier
│
├── memory-bank/                       # Contexto del proyecto (estándar GOS)
│
├── docs/                              # Documentación en inglés
│   ├── 01-overview.md
│   ├── 02-routing-envelope.md
│   ├── 03-security-jose.md
│   ├── 04-gs1-identifiers.md
│   ├── 05-venezuelan-fiscal.md
│   ├── 06-document-lifecycle.md
│   ├── 07-credit-debit-notes.md
│   ├── 08-tax-retention.md
│   └── 09-erp-mapping/               # Guías de integración ERP (inglés)
│
├── docs/es/                           # Documentación en español (v1.3–1.6, completa)
│   ├── 01-descripcion-general.md      # Arquitectura de dos capas, tipos de documento
│   ├── 02-sobre-de-enrutamiento.md    # kontext_routing campo por campo
│   ├── 03-seguridad-jose.md           # JWS/JWE, JWKS, J-MDN, Manifiesto Fiscal
│   ├── 04-identificadores-gs1.md      # GTIN, GLN, SSCC, SICM, RIF
│   ├── 05-fiscal-venezolano.md        # IVA, IGTF, SENIAT, tasas BCV
│   ├── 06-ciclo-de-documentos.md      # Flujo Orden→Factura→Retención
│   ├── 07-notas-credito-debito.md     # Mecánica fiscal de NC/ND
│   ├── 08-retenciones-fiscales.md     # IVA e ISLR — quién retiene y cómo
│   └── 09-integracion-erp/
│       ├── 00-indice.md               # Matriz ERP × tipo de documento
│       ├── 01-odoo-17-18.md           # Odoo 17/18 — mapeo de campos
│       ├── 02-profit.md               # Profit Plus v12 — SQL/COM SDK
│       ├── 03-saint.md                # Saint Enterprise v6+ — API REST
│       ├── 04-galac.md                # Galac Software v5+ — capa fiscal
│       └── 05-sap-business-one.md     # SAP B1 10.0 — Service Layer REST
│   ├── 10-nodo-observador-gubernamental.md  # v1.6 — Privacy Gateway SENIAT
│   ├── 11-anclaje-dlt-merkle.md             # v1.6 — DLT/Merkle, IFideXAnchor
│   └── 12-mapas-jsonata.md                  # v1.6 — Referencia de mapas JSONata
│
├── schemas/                           # Esquemas JSON Schema 2020-12
│   └── jmdn/                              # v1.6 NUEVO — Esquema recibos J-MDN
│       └── gs1-jmdn.schema.json
└── examples/                          # Payloads de ejemplo válidos
```

---

## 🚀 Inicio Rápido

### Validar todos los ejemplos contra sus esquemas

```bash
# Instalar dependencias
npm install

# Validar todo
make validate

# Validar un ejemplo específico
make validate-one FILE=examples/invoice/01-invoice-standard.json
```

### Explorar el ciclo de documentos

Consulta [`docs/es/06-ciclo-de-documentos.md`](docs/es/06-ciclo-de-documentos.md) para entender el flujo B2B venezolano completo de orden a cobro:

```
Comprador (Droguería)            Proveedor (Laboratorio)
     │                                    │
     │── PURCHASE_ORDER ────────────────►│  "Orden de Compra"
     │                                    │
     │◄── QUOTE (Presupuesto) ───────────│  Proveedor cotiza
     │                                    │
     │── ORDER_CONFIRMED ───────────────►│  Comprador acepta
     │                                    │
     │◄── DESPATCH_ADVICE (ASN) ─────────│  Mercancía despachada
     │                                    │
     │◄── INVOICE (Factura) ─────────────│  Documento fiscal emitido
     │                                    │
     │◄── NOTA DE CRÉDITO/DÉBITO ────────│  Corrección post-factura (v1.1)
     │                                    │
     │◄── COMPROBANTE DE RETENCIÓN ──────│  Recibo de retención fiscal (v1.1)
     │                                    │
```

---

## 🔌 Integración con ERP (v1.2–1.3)

Ver guías completas en [`docs/es/09-integracion-erp/`](docs/es/09-integracion-erp/):

| ERP | Proveedor | Capa de Integración | Guía |
|---|---|---|---|
| **Odoo 17 / 18** | Odoo S.A. | JSON-RPC + REST (`/web/dataset/call_kw`, `/api/`) | [01-odoo-17-18.md](docs/es/09-integracion-erp/01-odoo-17-18.md) |
| **Profit Plus v12** | Softech C.A. (miprofit.com) | SQL Server directo + `ProfitSDK.dll` COM | [02-profit.md](docs/es/09-integracion-erp/02-profit.md) |
| **Saint Enterprise v6+** | Business Technology (saintve.com) | API REST `/api/v1/` | [03-saint.md](docs/es/09-integracion-erp/03-saint.md) |
| **Galac Software v5+** | Galac Software C.A. | Importación XML + REST *(solo fiscal)* | [04-galac.md](docs/es/09-integracion-erp/04-galac.md) |
| **SAP Business One 10.0** | SAP SE | Service Layer REST (`https://{server}:50000/b1s/v1/`) | [05-sap-business-one.md](docs/es/09-integracion-erp/05-sap-business-one.md) |

---

## 🏗 Principios de Diseño

1. **Separación de Responsabilidades** — El envelope `kontext_routing` transporta metadatos de enrutamiento; `payload` contiene la lógica de negocio. El Hub AS5 enruta sin inspeccionar el contenido sensible.

2. **Enumeraciones en Inglés, Documentación Bilingüe** — Todos los valores legibles por máquina están en inglés (`PENDING`, `SHIPPED`, `PURCHASE_ORDER`). La documentación y los campos `description` son bilingües (EN/ES).

3. **Cumplimiento GS1** — Uso mandatorio de `gtin` (Número Global de Artículo Comercial) y `gln` (Número Global de Localización) para la trazabilidad farmacéutica y el cumplimiento regulatorio LATAM.

4. **Aislamiento Fiscal Venezolano** — Los datos específicos del SENIAT (`fiscal_totals_ves`, `fiscal_control`) están aislados en objetos anidados dedicados, manteniendo el formato viable internacionalmente.

5. **Sincronización por Merkle Root** — Los documentos de catálogo/inventario usan `sync_state` con `previous_merkle_root` / `current_merkle_root` para sincronización auto-correctiva estilo "Rsync".

---

## 📜 Licencia

MIT © Greicodex — Estándar abierto para la cadena de suministro farmacéutica venezolana.

<div align="center">

<a href="https://github.com/GreicodexJM/fidex-protocol">
  <img src="docs/assets/fidex-as5-logo.png" alt="FideX AS5 — Pharmaceutical B2B Standard" width="480"/>
</a>

<br/>

<a href="https://github.com/GreicodexJM">
  <img src="https://avatars.githubusercontent.com/GreicodexJM?v=4" width="28" style="border-radius:6px;vertical-align:middle" alt="Greicodex"/>
</a>
&nbsp;<sub>Built by <strong><a href="https://github.com/GreicodexJM">Greicodex</a></strong></sub>

<br/><br/>

[![Schema Version](https://img.shields.io/badge/schema--version-v1.8.0-blue)](CHANGELOG.md)
[![CI](https://github.com/GreicodexJM/fidex-document-specifications/actions/workflows/validate.yml/badge.svg)](https://github.com/GreicodexJM/fidex-document-specifications/actions/workflows/validate.yml)
[![JSON Schema](https://img.shields.io/badge/JSON%20Schema-2020--12-green)](https://json-schema.org/draft/2020-12/schema)
[![GS1 Compliant](https://img.shields.io/badge/GS1-LATAM%20Compliant-orange)](docs/04-gs1-identifiers.md)

</div>

> 🇪🇸 [Versión en español](README.es.md)

---

## What is this repository?

This repository is the **canonical source of truth** for all business document payload formats exchanged over the [FideX AS5 protocol](https://github.com/greicodex/fidex-protocol). It defines, validates, and documents the JSON payload structure for each B2B document type in the Venezuelan pharmaceutical supply chain.

The FideX standard bridges enterprise B2B EDI (GS1/AS5) with Venezuelan fiscal requirements (SENIAT/SUDEBAN), enabling secure, traceable, and legally compliant document exchange between laboratories, distributors (droguerías), and pharmacies.

## Finance Profile 1.0 (Draft, Unreleased)

The repository now also defines finance documents for businesses of all sizes,
using ISO 20022, SWIFT, GS1 and UN/EDIFACT concepts in the existing FideX JSON envelope.
Read the [finance specification](docs/14-finance-profile.md) and
[standards mapping, connector requirements and delivery roadmap](docs/15-finance-interoperability.md).
For bank-to-corporate treasury, the [ISO 20022 alignment](docs/17-iso20022-alignment.md)
maps payment instructions, payment status and account reports field by field to
`pain.001`, `pain.002` and `camt.052/053/054`.
All have Spanish counterparts. These are draft contracts, not live bank integrations
or a claim of standards certification.

| Document | `document_type` | Schema |
|---|---|---|
| Bank account directory | `FIDEX_BANK_ACCOUNT_JSON` | [bank-account](schemas/bank-account/fidex-bank-account.schema.json) |
| Statement / intraday / notification | `FIDEX_ACCOUNT_REPORT_JSON` | [account-report](schemas/account-report/fidex-account-report.schema.json) |
| Individual / batch payment | `FIDEX_PAYMENT_INSTRUCTION_JSON` | [payment-instruction](schemas/payment-instruction/fidex-payment-instruction.schema.json) |
| Payment status / return | `FIDEX_PAYMENT_STATUS_JSON` | [payment-status](schemas/payment-status/fidex-payment-status.schema.json) |
| Request to pay | `FIDEX_COLLECTION_REQUEST_JSON` | [collection-request](schemas/collection-request/fidex-collection-request.schema.json) |
| Invoice and retention allocation | `FIDEX_REMITTANCE_ADVICE_JSON` | [remittance-advice](schemas/remittance-advice/fidex-remittance-advice.schema.json) |
| Bank-to-ERP reconciliation | `FIDEX_RECONCILIATION_JSON` | [reconciliation](schemas/reconciliation/fidex-reconciliation.schema.json) |
| Native-currency cash position | `FIDEX_CASH_POSITION_JSON` | [cash-position](schemas/cash-position/fidex-cash-position.schema.json) |

Finance amounts are exact decimal strings in their actual currency. Existing
supply-chain pricing remains unchanged. Start with
[a supplier payment](examples/payment-instruction/01-payment-instruction.json),
or run `make validate-finance`. `make validate-all` includes both supply-chain and finance examples.

---

## 📋 Document Types (v1.1 — Full Fiscal Cycle)

| Document | `document_type` enum | `doc_type` / `retention_type` | Venezuelan Name | Description |
|---|---|---|---|---|
| Customer Master | `GS1_CUSTOMER_MASTER_JSON` | — | Ficha de Cliente | Pharmacy/distributor master data with SICM health permits |
| Product Catalog | `GS1_CATALOG_JSON` | `DELTA_UPDATE` / `FULL_SYNC` | Catálogo / Lista de Precios | SKUs, multi-tier pricing, real-time inventory |
| Purchase Order | `GS1_ORDER_JSON` | `PURCHASE_ORDER` | Orden de Compra | Buyer-initiated order request |
| Quote / Proposal | `GS1_ORDER_JSON` | `QUOTE` | Presupuesto | Vendor's priced response to a purchase order |
| Confirmed Order | `GS1_ORDER_JSON` | `ORDER_CONFIRMED` | Orden Confirmada | Buyer confirms the vendor's presupuesto |
| Despatch Advice | `GS1_DESADV_JSON` (deprecated alias `GS1_DESPATCH_ADVICE_JSON`) | `DESPATCH_ADVICE` | Nota de Entrega / ASN | Advance Ship Notice with one or many SSCC packages, lot tracking and an optional foreign-trade extension |
| Invoice | `GS1_INVOICE_JSON` | `INVOICE` | Factura | Fiscal document with SENIAT multi-currency compliance |
| **Credit Note** | `GS1_INVOICE_JSON` | **`CREDIT_NOTE`** | **Nota de Crédito** | **Reduces a prior invoice (returns, price adjustments)** |
| **Debit Note** | `GS1_INVOICE_JSON` | **`DEBIT_NOTE`** | **Nota de Débito** | **Increases a prior invoice (missed charges, corrections)** |
| **IVA Retention** | `GS1_RETENTION_JSON` | **`RETENTION_IVA`** | **Comp. Retención IVA** | **75% VAT withholding by Contribuyentes Especiales (Prov. 049/056)** |
| **ISLR Retention** | `GS1_RETENTION_JSON` | **`RETENTION_ISLR`** | **Comp. Retención ISLR** | **Income tax withholding per Decreto 1808 Tabla 26** |
| **Customs Declaration Data** | `FIDEX_CUSTOMS_DECLARATION_JSON` | **`CUSTOMS_DECLARATION_DATA`** | **Datos para la DUA** | **Draft: neutral data set to prepare a customs declaration** |
| **Customs Clearance Notice** | `FIDEX_CUSTOMS_CLEARANCE_JSON` | **`CUSTOMS_CLEARANCE_NOTICE`** | **Aviso de Desaduanamiento** | **Draft: duties paid, release date and landed cost per product and lot** |

Foreign trade and customs (draft, unreleased): see [docs/16-foreign-trade-customs.md](docs/16-foreign-trade-customs.md).

---

## 🗂 Repository Structure

```
fidex-document-specs/
├── README.md                          # This file
├── CHANGELOG.md                       # Version history
├── Makefile                           # Developer commands
├── package.json                       # ajv-cli + prettier
│
├── memory-bank/                       # Project context (GOS standard)
│   ├── 01_PROJECT_CHARTER.md
│   ├── 02_ARCHITECTURE_PRINCIPLES.md
│   ├── 03_AGENTIC_WORKFLOW.md
│   ├── activeContext.md               # Current version, focus, patterns  (v1.4)
│   ├── progress.md                    # What works, what's left, known issues (v1.4)
│   └── techContext.md                 # Tech stack, constraints, CI/CD  (v1.4)
│
├── docs/                              # Narrative & conceptual documentation
│   ├── 01-overview.md                 # Architecture & design philosophy
│   ├── 02-routing-envelope.md         # kontext_routing deep-dive
│   ├── 03-security-jose.md            # JWS/JWE Sign-then-Encrypt
│   ├── 04-gs1-identifiers.md          # GTIN, GLN, SSCC, SICM explained
│   ├── 05-venezuelan-fiscal.md        # IVA, IGTF, SENIAT, BCV rates
│   ├── 06-document-lifecycle.md       # Order→Quote→Confirm→Invoice flow
│   ├── 07-credit-debit-notes.md       # v1.1 — CN/DN fiscal mechanics
│   ├── 08-tax-retention.md            # v1.1 — IVA & ISLR retention
│   ├── 09-erp-mapping/               # v1.2 — ERP integration mapping
│   │   ├── 00-index.md               # ERP comparison matrix & architecture
│   │   ├── 01-odoo-17-18.md          # Odoo 17/18 JSON-RPC + REST mapping
│   │   ├── 02-profit.md              # Profit Plus v12 SQL/COM SDK mapping
│   │   ├── 03-saint.md               # Saint Enterprise v6+ REST mapping
│   │   ├── 04-galac.md               # Galac Software v5+ fiscal mapping
│   │   └── 05-sap-business-one.md    # SAP B1 Service Layer mapping
│   ├── 10-government-observer-node.md # v1.5 — Privacy-preserving SENIAT bridge
│   ├── 11-dlt-merkle-anchoring.md     # v1.5 — Two-stage J-MDN + hourly Merkle rollup
│   ├── 12-jsonata-maps.md             # v1.5 — JSONata transformation maps reference
│   └── es/                            # 🇪🇸 Spanish documentation (v1.3/v1.4)
│       ├── 01-descripcion-general.md
│       ├── 02-sobre-de-enrutamiento.md
│       ├── 03-seguridad-jose.md
│       ├── 04-identificadores-gs1.md
│       ├── 05-fiscal-venezolano.md
│       ├── 06-ciclo-de-documentos.md
│       ├── 07-notas-credito-debito.md
│       ├── 08-retenciones-fiscales.md
│       └── 09-integracion-erp/        # All 5 ERPs translated
│
├── schemas/                           # JSON Schema 2020-12 definitions
│   ├── _common/                       # Reusable $ref components
│   │   ├── kontext-routing.schema.json
│   │   ├── party.schema.json
│   │   ├── address.schema.json
│   │   ├── product-identity.schema.json
│   │   ├── pharma-attributes.schema.json
│   │   ├── tax-line.schema.json
│   │   ├── fiscal-totals-ves.schema.json
│   │   ├── fiscal-control.schema.json
│   │   ├── related-documents.schema.json
│   │   └── retention-detail.schema.json   # v1.1 — retention line item
│   ├── customer-master/
│   │   └── gs1-customer-master.schema.json
│   ├── catalog/
│   │   └── gs1-catalog.schema.json
│   ├── order/
│   │   └── gs1-order.schema.json
│   ├── despatch-advice/
│   │   └── gs1-despatch-advice.schema.json
│   ├── invoice/
│   │   └── gs1-invoice.schema.json        # v1.1 — added CREDIT_NOTE/DEBIT_NOTE if/then
│   ├── retention/                         # v1.1 NEW
│   │   └── gs1-retention.schema.json
│   └── jmdn/                              # v1.6 NEW — J-MDN receipt schema
│       └── gs1-jmdn.schema.json
│
└── examples/                          # Valid, runnable payload examples
    ├── customer-master/
    │   └── 01-pharmacy-independent.json
    ├── catalog/
    │   ├── 01-delta-update.json
    │   └── 02-full-sync-baseline.json
    ├── order/
    │   ├── 01-purchase-order.json
    │   ├── 02-quote-presupuesto.json
    │   └── 03-order-confirmed.json
    ├── despatch-advice/
    │   └── 01-asn-standard.json
    ├── invoice/
    │   ├── 01-invoice-standard.json
    │   ├── 02-invoice-with-fiscal-control.json
    │   ├── 03-credit-note.json             # v1.1 NEW
    │   └── 04-debit-note.json              # v1.1 NEW
    ├── retention/                          # v1.1 NEW
    │   ├── 01-retention-iva.json
    │   └── 02-retention-islr.json
    ├── jmdn/                               # v1.6 NEW — J-MDN receipt examples
    │   ├── 01-technical-receipt.json
    │   └── 02-fiscal-receipt.json
    └── _invalid/                           # Negative test fixtures (must FAIL)
        ├── invoice/01-credit-note-no-related.json
        ├── invoice/02-empty-document-number.json   # v1.6 NEW
        ├── order/01-order-confirmed-no-quote.json
        ├── retention/01-bad-period-format.json
        ├── despatch-advice/01-bad-sscc.json        # v1.6 NEW
        └── jmdn/01-fiscal-no-merkle.json           # v1.6 NEW
```

---

## 🚀 Quick Start

### Validate all examples against their schemas

```bash
# Install dependencies
npm install

# Validate everything (positive + negative tests)
make validate-all

# Validate only positive examples
make validate

# Validate a single example
make validate-one FILE=examples/invoice/01-invoice-standard.json
```

### Explore the lifecycle

Read [`docs/06-document-lifecycle.md`](docs/06-document-lifecycle.md) to understand the full Venezuelan B2B order-to-cash flow and [`docs/07-credit-debit-notes.md`](docs/07-credit-debit-notes.md) / [`docs/08-tax-retention.md`](docs/08-tax-retention.md) for the v1.1 fiscal correction documents:

```
Buyer                         Vendor (Laboratorio)
  │                                │
  │── PURCHASE_ORDER ─────────────►│  "Orden de Compra"
  │                                │
  │◄── QUOTE (Presupuesto) ────────│  Vendor prices the request
  │                                │
  │── ORDER_CONFIRMED ────────────►│  Buyer accepts the quote
  │                                │
  │◄── DESPATCH_ADVICE (ASN) ──────│  Goods are shipped
  │                                │
  │◄── INVOICE (Factura) ──────────│  Fiscal document issued
  │                                │
  │◄── CREDIT/DEBIT NOTE ──────────│  Post-invoice correction (v1.1)
  │                                │
  │◄── RETENTION COMPROBANTE ──────│  Tax withholding receipt (v1.1)
  │                                │
```

---

## 🏗 Design Principles

1. **Separation of Concerns** — The `kontext_routing` envelope carries transport metadata; `payload` carries business logic. The AS5 Hub routes without parsing sensitive content.

2. **English Enums, Bilingual Docs** — All machine-readable values are in English (`PENDING`, `SHIPPED`, `PURCHASE_ORDER`). Documentation and `description` fields are bilingual (EN/ES).

3. **GS1 Compliance** — Mandatory use of `gtin` (Global Trade Item Number) and `gln` (Global Location Number) for pharmaceutical traceability and LATAM regulatory compliance.

4. **Venezuelan Fiscal Isolation** — SENIAT-specific data (`fiscal_totals_ves`, `fiscal_control`) is isolated in dedicated nested objects, keeping the core format internationally viable.

5. **Merkle Root State Sync** — Catalog/inventory documents use `sync_state` with `previous_merkle_root` / `current_merkle_root` for self-healing "Rsync-style" synchronization.

---

## 🔌 ERP Integration (v1.2)

The `docs/09-erp-mapping/` directory provides **field-level mapping tables and API endpoint references** for integrating all 6 FideX document types into each supported ERP:

| ERP | Vendor | Integration Layer | Guide |
|---|---|---|---|
| **Odoo 17 / 18** | Odoo S.A. | JSON-RPC + REST (`/web/dataset/call_kw`, `/api/`) | [01-odoo-17-18.md](docs/09-erp-mapping/01-odoo-17-18.md) |
| **Profit Plus v12** | Softech C.A. (miprofit.com) | SQL Server direct + `ProfitSDK.dll` COM | [02-profit.md](docs/09-erp-mapping/02-profit.md) |
| **Saint Enterprise v6+** | Business Technology (saintve.com) | REST API `/api/v1/` | [03-saint.md](docs/09-erp-mapping/03-saint.md) |
| **Galac Software v5+** | Galac Software C.A. | XML import + REST `/api/v1/` *(fiscal only)* | [04-galac.md](docs/09-erp-mapping/04-galac.md) |
| **SAP Business One 10.0** | SAP SE | Service Layer REST (`https://{server}:50000/b1s/v1/`) | [05-sap-business-one.md](docs/09-erp-mapping/05-sap-business-one.md) |

Start with the [index guide](docs/09-erp-mapping/00-index.md) for an ERP comparison matrix, integration architecture, and the Venezuelan fiscal field reference (RIF, SICM, BCV rate, IGTF, IVA/ISLR retention).

---

## 🔗 Related Repositories

- **FideX Protocol (AS5)**: `greicodex/fidex-protocol` — Transport layer, JOSE security, J-MDN receipts
- **FideX Hub**: `greicodex/fidex-hub` — Kontext AS5 routing engine (Go)
- **FideX Odoo Plugin**: `greicodex/fidex-odoo` — AS5 mixin for Odoo ERP

---

## 📜 License

MIT © Greicodex — Open standard for the Venezuelan pharmaceutical supply chain.

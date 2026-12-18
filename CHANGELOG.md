# Changelog

All notable changes to this specification will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- Finance profile 1.0 draft: eight `FIDEX_*_JSON` document families covering bank
  account directories, account reports, payment instructions/status, collection
  requests, remittance advice, reconciliation and cash position.
- Shared finance types with exact decimal-string amounts, native currencies,
  account/party identities, provenance, scoped document references and explicit FX.
- English/Spanish specifications, sourced standards crosswalk, Tesote positioning
  research, connector acceptance requirements and small/medium/large adoption roadmap.
- Positive and negative finance fixtures, including batch outcomes, mobile payments,
  international accounts, partial returns, withholding allocations and ERP posting.

### Changed
- Routing registry accepts the new finance types; existing supply-chain payloads
  and commercial monetary fields retain their prior validation behavior.
- `make validate-finance`, `validate-all` and `validate-one` support finance schemas.
- Negative validation compiles schemas and parses fixtures before asserting rejection,
  preventing schema/load/syntax failures from masquerading as passing negative tests.

Finance remains a draft specification: bank adapters, authorization, arithmetic and
cross-document business validation, and bank-specific conformance are not implemented here.

#### ISO 20022 alignment for corporate-to-bank treasury (2026-12-16)

##### Added
- Optional ISO 20022 fields on the finance draft, so that a bank channel can be fed
  from, and reported back into, FideX documents without inventing or dropping data.
  No existing document becomes invalid and the finance profile version stays 1.0.
- `schemas/_common/finance.schema.json`: types `max35Text`, `uetr`, `lei`, `bic`,
  `externalCode`, `codeOrProprietary`, `localInstrument`, `postalAddress`,
  `organisationIdentifier`, `agent`, `reportedParty`, `paymentType`, `chargeBearer`,
  `creditorReference`, `structuredRemittance`, `bankTransactionCode`,
  `transactionReferences`, `charge`, `statusReason`, `entryTransaction`.
- `party`: `lei`, `bic`, `postal_address`, `country_of_residence`,
  `other_identifiers[]`. `institution`: `name`, `lei`, `clearing_system_code`,
  `clearing_system_proprietary`, `postal_address`. `accountIdentification`:
  `scheme_code`, `issuer`. `account`: `type`, `name`. `balance`: `iso_type`,
  `reported_date` and the `OTHER` type.
- Payment instruction: `initiating_party`, `payment_information_id`, `batch_booking`,
  `payment_type`, `charge_bearer`, `ultimate_debtor`; per payment `instruction_id`,
  `uetr`, `payment_type`, `charge_bearer`, `ultimate_creditor`, `intermediary_agent`,
  `purpose_code`, `remittance_structured[]`.
- Payment status: `original_message_name_id`, `iso_group_status`; per event
  `iso_status`, `iso_status_reasons[]`, original identifiers, `accepted_at`,
  `clearing_system_reference`, `charges[]`.
- Account report: `sequence`; per entry `entry_reference`, `booked_at`,
  `bank_transaction_code`, `charges[]`, `batch`, `transactions[]`.
- `docs/17-iso20022-alignment.md` and `docs/es/17-alineacion-iso20022.md`: element-level
  mapping to `pain.001.001.09`, `pain.002.001.10` and `camt.052/053/054.001.08`,
  code sets, default status interpretation, rules I01-I15, treasury-operation coverage,
  Venezuela notes and the list of elements not covered.
- 5 positive examples and 13 rejection fixtures.

##### Changed
- The BIC pattern follows ISO 9362:2014 and also accepts digits in the first four
  characters. Every previously valid BIC remains valid.

This is a mapping aid, not ISO 20022 JSON and not a conformance claim: no ISO 20022
XML was produced or validated, and no bank reviewed it. Cancellation, statement
requests, direct debit, FX, bank fee reports and account management are not covered.

#### Foreign trade and customs draft (2026-12-10)

##### Added
- Despatch advice: `logistics.packaging.packages[]` describes every logistic unit with
  its own SSCC or package number, type, parent unit, weights, temperature range and
  seal; `lines[].package_allocations[]` says which units hold each line. Optional
  `total_gross_weight` / `total_net_weight`.
- Optional foreign-trade extension on the despatch advice and the invoice:
  `payload.trade` (Incoterm, freight, insurance, other charges, transport document,
  ports, countries) and `lines[].trade` (tariff code, country of origin, weights,
  permits). Domestic documents omit it and validate as before.
- `schemas/_common/trade.schema.json` and `schemas/_common/logistic-unit.schema.json`;
  shared `sscc` definition in `patterns.schema.json`.
- `FIDEX_CUSTOMS_DECLARATION_JSON` (`CUSTOMS_DECLARATION_DATA`): country-neutral data
  set to prepare a customs declaration from an invoice and a despatch advice.
- `FIDEX_CUSTOMS_CLEARANCE_JSON` (`CUSTOMS_CLEARANCE_NOTICE`): duties and taxes
  assessed, release date and landed cost per product and lot, with mandatory
  provenance of the figures.
- Customs documents reference commercial documents by printed number and require an
  invoice reference plus a purchase or consignment order reference; `message_id` is
  optional and informative.
- `docs/16-foreign-trade-customs.md` and `docs/es/16-comercio-exterior-aduanas.md`,
  including a field mapping to an ASYCUDA World declaration XML taken from one public
  non-Venezuelan sample (unverified for Venezuela).
- 7 positive examples and 11 rejection fixtures; `make validate-customs`.

##### Changed
- `GS1_DESADV_JSON` is now the canonical `document_type` of the despatch advice,
  matching the published FideX AS5 protocol registry. `GS1_DESPATCH_ADVICE_JSON`
  remains valid as a deprecated alias; no existing document is rejected.
- `packaging.sscc` is documented as the shorthand for single-unit shipments.

Not done: no national translator exists, the business rules D01-D06, C01-C07 and
L01-L09 are not implemented, and no customs agent has reviewed the draft.

---

## [1.8.0] — 2026-09-03

### Changed
- **BREAKING for producers that relied on the guarantee, not for existing documents** —
  `schemas/_common/product-identity.schema.json`: `gtin` is no longer unconditionally
  `required`. `required` is now `["description"]` plus an `anyOf` demanding **at least one**
  identifier among `gtin`, `buyer_part` and `vendor_part`.

  Rationale: FideX could only express a line whose product carries a GS1 GTIN. That covers
  pharmaceutical trade, which is what the standard was built for, but it makes a whole class
  of legitimate purchase orders **inexpressible** — goods bought against an internal item
  code and a technical datasheet rather than a commercial article: fabric by the metre,
  made-to-measure work, and generic institutional supplies where the buyer specifies "2-ply
  institutional toilet paper" and is indifferent to the brand. A public-sector buyer does not
  purchase a SKU.

  Every document valid under 1.7.0 remains valid under 1.8.0: relaxing a `required` never
  invalidates an existing instance. What is lost is the *unconditional* guarantee that any
  line carries a GTIN — consumers that depended on it (SICM traceability, pharma flows) must
  now assert it themselves, per document profile.

### Added
- `schemas/_common/product-identity.schema.json` — `buyer_part`: the buyer's internal ERP item
  code. `vendor_part` was the only code field and is explicitly the *sender's* SKU, so the
  buyer's key had nowhere to live. That key matters: procurement is published against it and
  the purchase order has to post back against it in the buyer's administrative system.
- `examples/order/04-purchase-order-no-gtin.json` — a public-sector purchase order with no
  GTIN on either line, identified by `buyer_part`.
- `examples/_invalid/order/02-line-without-any-identifier.json` — negative test: a line
  carrying only `description` is rejected. This guards the hole opened by relaxing `gtin`;
  without it, an anonymous line would validate.

### Documentation
- `docs/04-gs1-identifiers.md` and `docs/es/04-identificadores-gs1.md` — the line stating that
  GTIN is *"required in all product line items"* was left false by this change and has been
  corrected. New section **At least one identifier** contrasts the three code fields by whose
  code each one is, and states plainly what the relaxation costs.
- `docs/09-erp-mapping/*` and `docs/es/09-integracion-erp/*` (Odoo, Profit, Saint, SAP B1) —
  each mapping table gains a `buyer_part` row. On an **inbound** purchase order the buyer's own
  code is the lookup key, not `vendor_part`: the tables previously mapped only the sender's code,
  which is the wrong key in that direction.

---

## [1.7.0] — 2026-07-22

### Added
- `schemas/_common/patterns.schema.json` — new `$id`
  `https://schemas.fidex.io/v1/common/patterns`, hosting reusable `$defs` for shared
  identifier patterns extracted verbatim from existing schemas: `rif`, `gln`, `gtin`, `sicm`.
  Each `$def` carries no closing keyword of its own, so downstream consumers can `$ref` a
  single definition (e.g. `.../patterns#/$defs/rif`) without inheriting the
  `unevaluatedProperties: false` closure of any object schema — closing that gap in JSON
  Schema 2020-12, where a closed schema cannot be extended with sibling properties via
  `allOf` + `$ref`.

### Changed
- `schemas/_common/party.schema.json` — `rif`, `gln`, `sicm` now `$ref` the shared `$defs` in
  `patterns.schema.json` instead of repeating the pattern/type inline. Sibling `description`
  preserved per-field. Pure refactor — no validation behavior change.
- `schemas/_common/product-identity.schema.json` — `gtin` now `$ref`s the shared `$def`.
- `schemas/customer-master/gs1-customer-master.schema.json` — `tax_id` (RIF), `gln`, and
  `health_permit.sicm` now `$ref` the shared `$defs`.
- `schemas/jmdn/gs1-jmdn.schema.json` — `receiver_gln` now `$ref`s the shared `gln` `$def`.
- `Makefile` — `validate-jmdn` target now passes `-r "$(SCHEMAS_COMMON_GLOB)"` so ajv can
  resolve the new cross-schema `$ref` to `patterns.schema.json` (J-MDN previously validated
  standalone with no `_common` dependency).
- `package.json` — version bumped `1.6.1` → `1.7.0`.

### Notes
- SSCC (`^[0-9]{18}$`) and the SHA-256 hex pattern (`^[0-9a-f]{64}$`) were investigated as
  candidates (per `memory-bank/activeContext.md`) but **not** extracted: SSCC appears only
  once, in `schemas/despatch-advice/gs1-despatch-advice.schema.json`; the SHA-256 pattern
  appears twice (`payload_hash_sha256`, `merkle_proof.leaf_hash`) but both occurrences live in
  the single `schemas/jmdn/gs1-jmdn.schema.json` file. Neither is duplicated *across* schema
  files, so neither met the bar for extraction this round.
- No pattern discrepancies were found — every duplicated identifier (RIF, GLN, SICM) used the
  exact same regex in every schema it appeared in, so no unification judgment call was needed.
- `make validate-all` results unchanged: 15/15 positive examples pass, 8/8 negative examples
  correctly rejected.

## [1.6.1] — 2026-03-09

### Added
- `AGENTS.md` — universal AI agent entry point: repo orientation, DO/DON'T rules, 5-step
  contribution recipe, validation mechanics.
- `llms.txt` — machine-readable repository index (schema map, example map, key relationships)
  for LLM consumption.
- `GLOSSARY.md` — Venezuelan pharmaceutical and fiscal term definitions (RIF, GTIN, GLN, IVA,
  IGTF, ISLR, SICM, BCV, talonario, etc.).
- `.clinerules` — project-level agent rules: schema authoring conventions, file layout,
  architecture constraints, validation mechanics.
- `docs/13-agent-cookbook.md` — 7 task recipes for AI agents (new document type, new field,
  negative test, debug failure, ERP mapping, version release, examples audit).
- `docs/00-quick-reference.md` — implementor cheat sheet: doc types, schema IDs, regex
  patterns, envelope structure, make commands, J-MDN flow, lifecycle states, design rules,
  bilingual doc index.
- `docs/assets/fidex-as5-logo.png` — official FideX AS5 logo, added to the README hero headers
  alongside the Greicodex avatar.
- `examples/_invalid/customer-master/01-missing-tax-id.json` — negative fixture: missing
  required tax id field.
- `examples/_invalid/catalog/01-invalid-sync-type.json` — negative fixture: invalid `sync_type`
  enum value.
- `examples` arrays added to all 12 schemas (5 `_common`: kontext-routing, address, tax-line,
  related-documents, pharma-attributes; 7 domain: order, invoice, customer-master, catalog,
  despatch-advice, retention, jmdn) — enables IDE autocomplete and AI-assisted generation.

### Changed
- `README.md`, `README.es.md` — centered hero header with FideX + Greicodex logos; updated
  file trees.
- `schemas/jmdn/gs1-jmdn.schema.json` — GLN pattern normalized `^\d{13}$` → `^[0-9]{13}$`.
- `examples/_invalid/README.md` — test matrix and domain coverage table updated for the full
  8-fixture negative suite (all 7 domains covered).
- `package.json` — added `test` / `validate:all` npm scripts; version bumped `1.6.0` → `1.6.1`.

## [1.6.0] — 2026-03-09

### Added
- `schemas/jmdn/gs1-jmdn.schema.json` — J-MDN (JSON Message Disposition Notification) schema.
  Two-stage receipt format: `NETWORK_DELIVERED` (Technical, < 2 s) and `FISCAL_CLEARED`
  (Fiscal, < 61 min). Enforces stage-specific required fields via `if/then/else`. Closes the
  most significant spec gap: Hub implementors now have a machine-readable receipt contract.
- `examples/jmdn/01-technical-receipt.json` — Technical J-MDN example.
- `examples/jmdn/02-fiscal-receipt.json` — Fiscal J-MDN with full `merkle_proof` block.
- `docs/es/10-nodo-observador-gubernamental.md` — Spanish translation of Government Observer
  Node spec: Paradoja de Privacidad, Opción A/B, mapa JSONata, flujo de reencriptación,
  formato ACK del Observador, requisitos criptográficos, tabla de garantías de privacidad.
- `docs/es/11-anclaje-dlt-merkle.md` — Spanish translation of DLT/Merkle anchoring protocol:
  máquina de estados J-MDN, rollup horario, interfaz Solidity IFideXAnchor, estados del
  catálogo (sync_state), tabla de latencias objetivo.
- `docs/es/12-mapas-jsonata.md` — Spanish translation of JSONata maps reference: convención
  maps/, encabezado estándar, ejemplo completo Odoo→FideX, contexto `$env`, manejo de errores,
  testing de mapas, diagrama Hub→ERP.
- `examples/_invalid/invoice/02-empty-document-number.json` — Negative fixture: `document_number`
  set to `""` — validates `minLength: 1` enforcement in invoice schema.
- `examples/_invalid/despatch-advice/01-bad-sscc.json` — Negative fixture: SSCC `"1234567890"`
  (10 digits) — validates `pattern: ^[0-9]{18}$` enforcement in despatch-advice schema.
- `examples/_invalid/jmdn/01-fiscal-no-merkle.json` — Negative fixture: `FISCAL_CLEARED`
  receipt without `merkle_proof` — validates `if/then/else` enforcement in J-MDN schema.

### Changed
- `Makefile` — Added `SCHEMA_JMDN` variable, `validate-jmdn` target, extended `validate` chain
  to include J-MDN; extended `validate-negative` domain loop to include `jmdn`.
- `package.json` — Version bumped `1.5.0` → `1.6.0`.
- `README.md` — Schema version badge updated to `v1.6.0`.

## [1.5.0] — 2026-03-09

### Added
- `docs/10-government-observer-node.md` — Government Observer Node full specification: Option A
  (Metadata-only) and Option B (Targeted Tax Manifest), JSONata extraction map, Observer ACK
  format, re-encryption flow, and cryptographic requirements table.
- `docs/11-dlt-merkle-anchoring.md` — DLT / Merkle Root Anchoring Protocol: Two-stage J-MDN
  state machine (NETWORK_DELIVERED → FISCAL_CLEARED), L2-style hourly rollup batching (99.8%
  gas reduction), `IFideXAnchor` Solidity interface, catalog `sync_state` receiver state
  machine, and latency targets table.
- `docs/12-jsonata-maps.md` — JSONata Transformation Maps Reference: `maps/` directory
  convention, file header standard, full Odoo→FideX example, Hub→ERP routing diagram, `$env`
  runtime context, error handling, and map testing conventions.
- `examples/_invalid/` — Negative test suite (3 fixtures testing `if/then` enforcement and
  `pattern` validation); `make validate-negative` and `make validate-all` Makefile targets.

### Changed
- `gs1-order.schema.json` — Added `if/then` enforcement: `QUOTE` requires `related_order`;
  `ORDER_CONFIRMED` requires both `related_order` and `related_quote`. Mirrors the invoice
  if/then pattern added in v1.1.
- `gs1-catalog.schema.json`, `gs1-customer-master.schema.json`,
  `gs1-despatch-advice.schema.json`, `product-identity.schema.json` — Added `minLength: 1`
  to all required string fields that were missing it.
- `Makefile` — New targets: `validate-negative` (inverted exit-code logic), `validate-all`.
- `package.json` — Version bumped `1.4.0` → `1.5.0`.

## [1.4.0] — 2026-03-09

### Added

#### Spanish Documentation — Foundational Docs 01–04 (`docs/es/`)
Complete Spanish translation of the four foundational architecture documents, closing the gap left in v1.3.0:
- `docs/es/01-descripcion-general.md` — Two-layer architecture, document type registry, payload structure, FideX protocol integration
- `docs/es/02-sobre-de-enrutamiento.md` — `kontext_routing` field-by-field guide, hub routing flow diagram, Separation of Concerns principle
- `docs/es/03-seguridad-jose.md` — JOSE Sign-then-Encrypt pattern, JWKS key management, J-MDN two-stage acknowledgment, Targeted Tax Manifest privacy model, QR onboarding handshake
- `docs/es/04-identificadores-gs1.md` — GTIN/GLN/SSCC/SICM/RIF identifiers with Venezuelan-specific context, SSCC warehouse receiving workflow, SICM hard-block mechanics

#### GitHub Actions CI/CD Pipeline (`.github/workflows/validate.yml`)
- Automated validation on every push to `main`/`develop` and all pull requests to `main`
- Runs `npm ci`, `make validate` (schema + example validation), and `make lint` (prettier format check)
- CI status badge added to `README.md`

#### Memory Bank Completion (GOS Standard)
Three missing Memory Bank files added to complete the GOS project documentation standard:
- `memory-bank/activeContext.md` — Current version, active focus, recent changes, active decisions, key patterns, learnings
- `memory-bank/progress.md` — What works, what's left to build, current status, known issues, decision evolution
- `memory-bank/techContext.md` — Technology stack, development setup, `$id` namespace, technical constraints, file naming conventions, CI/CD details

### Changed

#### `ajv-formats` — Real `date-time` Format Validation Enabled
- Added `ajv-formats: ^3.0.1` to `devDependencies`
- Removed `--validate-formats=false` from Makefile `AJV_FLAGS`
- Added `-c ajv-formats` plugin flag to all validation commands
- All 13 existing examples confirmed passing with format validation active
- `date-time`, `email`, and `uri` fields in all schemas are now actively validated

#### Makefile — `validate-one` Path Normalization
- Added `patsubst ./%,%` to strip `./` prefix before domain extraction
- Resolves failure when shell tab-completion produces `./examples/order/01.json` style paths

#### Schema Hardening — `minLength: 1` on Required Strings
Added `"minLength": 1` to all required `string` fields that could silently accept empty string `""`:
- `schemas/_common/kontext-routing.schema.json` — `tenant_id`, `receiver_id`, `correlation_id`
- `schemas/_common/party.schema.json` — `name`
- `schemas/_common/related-documents.schema.json` — `document_number`, `currency_base`
- `schemas/_common/retention-detail.schema.json` — `related_invoice.document_number`
- `schemas/invoice/gs1-invoice.schema.json` — `document_number`, `related_order`, `currency_base`
- `schemas/retention/gs1-retention.schema.json` — `document_number`

#### Schema Hardening — ISLR Rounding Rule
- `schemas/_common/retention-detail.schema.json` — `amount_retained_usd` description now explicitly specifies **half-up rounding to 2 decimal places** (e.g. `$157.50 × 1% = $1.575 → $1.58`). All parties and ERP implementations must apply the same rule to avoid SENIAT fiscal book reconciliation mismatches.

#### Version Synchronization
- `package.json` version updated from `1.0.0` → `1.3.0` (was never updated from initial value)
- `README.md` schema-version badge updated from `v1.2.0` → `v1.3.0`

### Fixed
- Memory Bank `03_AGENTIC_WORKFLOW.md`: removed stale `_comment` known issue (file never had `_comment`; entry was erroneous)
- Memory Bank `03_AGENTIC_WORKFLOW.md`: marked `docs/erp-mapping/` as resolved (completed in v1.2.0)

### Design Decisions
- `$defs/NonNegativeNumber` pattern considered but deferred: URI-based cross-file `$ref` architecture makes shared `$defs` impractical without adding a new common schema file; the DRY benefit doesn't justify the added schema complexity at this stage
- `ajv-formats` plugin loaded via `-c ajv-formats` flag in ajv-cli v5, which calls `require('ajv-formats')(ajv)` — the correct initialization pattern for the plugin system

---

## [1.3.0] — 2026-03-09

### Added

#### Documentación en Español — Spanish Documentation Layer (`docs/es/`)

Complete Spanish translation of all FideX documentation. All files include a cross-link to the English counterpart.

**Fiscal guides (translated):**
- `docs/es/05-fiscal-venezolano.md` — IVA (16%), IGTF (3%), tasa BCV, RIF format, Número de Control SENIAT, ISLR overview, SICM permit mechanics
- `docs/es/06-ciclo-de-documentos.md` — Full order-to-cash flow diagrams in Spanish, document state machines (Orden/ASN/Factura), `related_documents` chaining, retention direction rules, `correlation_id` grouping
- `docs/es/07-notas-credito-debito.md` — Credit/Debit Note fiscal math (NC/ND), JSON Schema `if/then` enforcement explanation, ERP mapping table (all 5 ERPs), SENIAT Número de Control on NC/ND
- `docs/es/08-retenciones-fiscales.md` — IVA retention mechanics (Prov. 049/056, 75% default), ISLR mechanics (Decreto 1808 Tabla 26), payload examples, filing deadlines (Días 3 y 10), comprobante as crédito fiscal, ERP mapping table

**ERP integration index (translated):**
- `docs/es/09-integracion-erp/00-indice.md` — ERP × document-type matrix (Spanish), integration architecture diagram, Venezuelan fiscal field reference table

**ERP field mapping guides (translated):**
- `docs/es/09-integracion-erp/01-odoo-17-18.md` — Odoo 17/18 JSON-RPC + REST; all 6 document types; `l10n_ve` module notes; custom `x_*` field guidance; multi-currency and SICM blocking
- `docs/es/09-integracion-erp/02-profit.md` — Profit Plus v12 SQL Server / `ProfitSDK.dll` COM; Spanish column names (`cod_cli`, `nro_control`, `comp_ret_iva`); SQL MERGE pattern; fiscal sequence warning
- `docs/es/09-integracion-erp/03-saint.md` — Saint Enterprise v6+ REST API v1; `CampoLibre1–5` / `CampoFecha1–3` strategy; all 6 doc types; IGTF v6.2+ note
- `docs/es/09-integracion-erp/04-galac.md` — Galac Software v5+ fiscal-only scope; XML import format example; Bs-centric field mapping; ISLR `CodigoConcepto` / Decreto 1808 Tabla 26; automatic SENIAT sequence numbering
- `docs/es/09-integracion-erp/05-sap-business-one.md` — SAP B1 10.0 Service Layer REST; UDF (`U_*`) creation guide; batch number flow (ODLN before OINV); retention Option A (OWHT codes) and Option B (UDO `U_RETENCION`)

**Root README (updated):**
- `README.es.md` — Full Spanish README with document types table, repo structure, quick-start commands, order-to-cash diagram, ERP integration table, and design principles
- `README.md` — Added `🇪🇸 [Versión en español](README.es.md)` badge link

### Design Decisions
- All Spanish docs use a `> 🇬🇧 [English version](...)` link at the top for discoverability
- All machine-readable enums remain in English across both language editions
- Galac documented as fiscal-only in Spanish edition (consistent with English v1.2 design decision)
- SAP B1 UDF names (`U_*`) are language-neutral by convention; Spanish docs use the same UDF names as English docs

---

## [1.2.0] — 2026-03-09

### Added

#### ERP Integration Mapping Guides (`docs/09-erp-mapping/`)
New documentation directory with field-level mapping tables and API endpoint references for all 5 target ERPs used in the Venezuelan pharmaceutical supply chain:

- `docs/09-erp-mapping/00-index.md` — Master index: ERP comparison matrix, document family matrix (all 6 FideX types × 5 ERPs), integration architecture diagram, Venezuelan fiscal field reference (RIF, SICM, BCV rate, IGTF, IVA/ISLR retention, comprobante)
- `docs/09-erp-mapping/01-odoo-17-18.md` — **Odoo 17/18** (Odoo S.A.): JSON-RPC + REST API (`/web/dataset/call_kw`, `/api/`), full mapping for all 6 document types to `res.partner`, `product.template`, `sale.order`, `stock.picking`, `account.move` (incl. `l10n_ve` localization fields and `x_*` custom field guidance)
- `docs/09-erp-mapping/02-profit.md` — **Profit Plus v12** (Softech C.A., miprofit.com): SQL Server direct + COM SDK (`ProfitSDK.dll`) mapping to `clientes`, `articulos`, `ped_venta`, `guia_despacho`, `factura`, `comp_ret`; includes SQL MERGE upsert patterns
- `docs/09-erp-mapping/03-saint.md` — **Saint Enterprise v6+** (Business Technology C.A., saintve.com): REST API v1 (`/api/v1/`) mapping to `ClCliente`, `InArticulo`, `VePedido`, `VeDespacho`, `VeFactura`, `VeRetencion`; includes `CampoLibre` field strategy for SICM/GLN/SSCC
- `docs/09-erp-mapping/04-galac.md` — **Galac Software v5+** (Galac Software C.A.): fiscal-only scope (invoices + retentions); XML import format + REST API (`/api/v1/`); Bs-centric field mapping for `FacturasVentas`, `NotasCredito`, `ComprobantesRetencion`; ISLR `CodigoConcepto` / Decreto 1808 Tabla 26 fields
- `docs/09-erp-mapping/05-sap-business-one.md` — **SAP Business One 10.0** (SAP SE): Service Layer REST (`https://{server}:50000/b1s/v1/`) mapping to `OCRD`, `OITM`, `ORDR`, `ODLN`, `OINV`/`ORIN`; UDF creation guide; withholding tax codes (Option A) and User-Defined Object `U_RETENCION` (Option B) for Venezuelan retention compliance

### Design Decisions
- Galac is documented as a **fiscal-only adapter** (no catalog, orders, or despatch); its scope deliberately excludes operational ERP functions
- SAP B1 retention uses **two implementation options** (withholding tax codes vs. UDO) to accommodate different partner localization levels
- Saint `CampoLibre1–5` / `CampoFecha1–3` are the recommended extension points for SICM, GLN, Merkle Root, and SSCC (avoids schema changes in older Saint versions)
- Profit integrations must use `ProfitSDK.dll` for transactional documents (`factura`, `ped_venta`) to preserve legal fiscal sequence; SQL Server direct is safe only for master data

---


## [1.1.0] — 2026-03-09

### Added

#### Credit Notes & Debit Notes (`GS1_INVOICE_JSON`)
- `doc_type: "CREDIT_NOTE"` — Nota de Crédito. Reduces a prior invoice for returns, price adjustments, or billing corrections. Requires `related_documents` back-link.
- `doc_type: "DEBIT_NOTE"` — Nota de Débito. Increases a prior invoice for missed charges, price corrections, or additional quantities. Requires `related_documents` back-link.
- Updated `schemas/invoice/gs1-invoice.schema.json` with JSON Schema `if/then` constraint that structurally enforces `related_documents` when `doc_type` is `CREDIT_NOTE` or `DEBIT_NOTE`
- `examples/invoice/03-credit-note.json` — Credit Note for 5 returned boxes of Amoxicilina (IVA-exempt, linked to INV-2026-00145)
- `examples/invoice/04-debit-note.json` — Debit Note for 10 additional units of Alcohol Antiséptico (IVA 16% + IGTF 3%, linked to INV-2026-00146)
- `docs/07-credit-debit-notes.md` — Conceptual guide covering triggers, fiscal math, routing rules, ERP mapping (Odoo/Profit/Saint), and full transaction flow diagrams

#### Tax Retention (`GS1_RETENTION_JSON`)
- `schemas/retention/gs1-retention.schema.json` — New schema for Venezuelan tax withholding documents covering:
  - `RETENTION_IVA`: 75% VAT withholding by Contribuyentes Especiales (SENIAT Providencia 049/056, Form AR-C)
  - `RETENTION_ISLR`: Income tax withholding per Decreto 1808 Tabla 26 (concept codes, rates by payment type)
- `schemas/_common/retention-detail.schema.json` — New common schema for retention line items with full bilingual field documentation
- `examples/retention/01-retention-iva.json` — IVA retention (75%, $18.00 USD / $810.00 VES) by Droguería X on INV-2026-00146
- `examples/retention/02-retention-islr.json` — ISLR retention (1%, Código 1, $1.58 USD / $71.10 VES) by Droguería X on INV-2026-00145
- `docs/08-tax-retention.md` — Conceptual guide covering who must retain, IVA vs. ISLR calculation mechanics, SENIAT compliance (ISENIAT portal, filing deadlines), comprobante as tax credit, and multi-invoice consolidation rules

### Updated
- `Makefile` — Added `validate-retention` target; `validate` now includes all 6 document types
- `README.md` — Updated version badge to v1.1.0; expanded document types table; updated repository structure
- `schemas/_common/kontext-routing.schema.json` — `GS1_RETENTION_JSON` enum value already present from v1.0 planning; confirmed in routing

### Design Decisions
- Credit/Debit Notes reuse `GS1_INVOICE_JSON` (not a new `document_type`) — the AS5 Hub routing for invoice and notes is identical; `doc_type` differentiates at the payload level
- `related_documents` enforcement uses JSON Schema 2020-12 `if/then` instead of application-level validation — aligns with the Tier 2 (Schema) validation principle
- Retention documents use reversed routing direction (`withholder` as `tenant_id`) — the droguería/Agente de Retención is the sender
- `retention_period` (YYYY-MM) is a top-level required field to prevent cross-period mixing of retention lines in a single comprobante
- ISLR `taxable_base_usd` represents the gross payment (not just IVA) — matches Decreto 1808 basis for income withholding

---


## [1.0.0] — 2026-03-09

### Added
- **Core transaction cycle** covering the full Venezuelan B2B order-to-cash flow
- `GS1_CUSTOMER_MASTER_JSON` schema — customer master with SICM health permits and multi-currency financial profiles
- `GS1_CATALOG_JSON` schema — product catalog supporting `DELTA_UPDATE` and `FULL_SYNC` variants with Merkle Root state vector
- `GS1_ORDER_JSON` schema — covers three Venezuelan order states:
  - `PURCHASE_ORDER` ("Orden de Compra") — buyer-initiated request
  - `QUOTE` ("Presupuesto") — vendor's priced response
  - `ORDER_CONFIRMED` ("Orden Confirmada") — buyer confirmation
- `GS1_DESPATCH_ADVICE_JSON` schema — Advance Ship Notice with SSCC packaging, lot/batch tracking, and driver details
- `GS1_INVOICE_JSON` schema — invoice with `fiscal_totals_ves` block for SENIAT multi-currency compliance
- **Common schemas** (`_common/`): `kontext-routing`, `party`, `address`, `product-identity`, `pharma-attributes`, `tax-line`, `fiscal-totals-ves`, `fiscal-control`, `related-documents`
- **Example payloads** for all document types
- **Documentation** (6 conceptual guides covering architecture, routing, security, GS1 identifiers, Venezuelan fiscal requirements, and document lifecycle)
- `Makefile` with `validate`, `validate-one`, `lint`, and `format` targets
- Memory Bank (`memory-bank/`) conforming to GOS project standards

### Design Decisions
- JSON Schema Draft 2020-12 (`https://json-schema.org/draft/2020-12/schema`)
- All machine-readable enums in English; descriptions bilingual (EN/ES)
- `$id` namespace: `https://schemas.fidex.io/v1/`
- Common schemas referenced via URI `$ref` (loaded with `ajv -r`)

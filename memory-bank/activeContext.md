# Active Context — FideX Document Specifications

## Current Version: v1.8.0; finance profile 1.0 draft (Unreleased)

## ISO 20022 Alignment Added (2026-12-16)

- Goal: let a bank connect its ISO 20022 corporate channel to FideX finance documents
  for treasury operations (payment runs, funding, statements, status).
- Additive and optional: common finance types, payment instruction, payment status and
  account report gained fields for the ISO 20022 elements a bank channel requires or
  returns (UETR, LEI, postal address, payment type, charge bearer, structured
  remittance, ISO status codes and reasons, bank transaction codes, entry details).
  Profile version stays 1.0; only the BIC pattern was widened (ISO 9362:2014).
- Pinned versions: `pain.001.001.09`, `pain.002.001.10`, `camt.052/053/054.001.08`
  (the ISO 2019 release that CGI-MP country rules reference). Latest catalogue
  versions on 2026-12-16 are noted in `docs/17`.
- Read from official sources on 2026-12-16: the five XSDs, the external code sets
  publication "December 2026 (v1)" and the bank transaction code combinations of
  30 November 2025. Not read: Message Definition Reports, CGI-MP usage guidelines,
  any bank implementation guide.
- External code values are deliberately not enumerated in the schemas (they change
  every quarter); only their shape is checked. Rule I04 assigns value validation to
  the adapter.
- `MOBILE_PAYMENT` has no lossless `pain.001.001.09` mapping (no account number).
- Validation with Node 22: 48 positive examples and 61 rejection fixtures pass
  `make validate-all`; `make lint` passes; 914 embedded schema examples validated;
  statement arithmetic checked; each new fixture fails for its intended rule.
- Unverified: whether any Venezuelan bank offers an ISO 20022 corporate channel, the
  member identifier format under clearing code `VE`, the BCV status of ISO 20022.
- Not covered: `camt.055/029` cancellation, `camt.060` statement request, `pain.008`
  direct debit, `fxtr`, `acmt`, `camt.086`; field-level alignment of
  `collection-request` (`pain.013`) and `remittance-advice` (`remt.001`).

Next: obtain one bank's corporate implementation guide, confirm the pinned versions
and section 17.10, then build the translator and its I01-I15 validator in the
connector repository.

## Foreign Trade and Customs Draft Added (2026-12-10)

- Despatch advice supports several packages (`packaging.packages[]`, each with SSCC or
  package number) and per-line `package_allocations[]`. Existing documents stay valid.
- Optional foreign-trade extension (`payload.trade`, `lines[].trade`) on the despatch
  advice and the invoice: Incoterm, freight, insurance, transport document, ports,
  countries, tariff code, origin, weights, permits. Types in `_common/trade` and
  `_common/logistic-unit`; money reuses the finance decimal-string type.
- Two draft documents: `FIDEX_CUSTOMS_DECLARATION_JSON` and
  `FIDEX_CUSTOMS_CLEARANCE_JSON`. They reference commercial documents by printed
  number (invoice + purchase/consignment order required), never by `message_id`.
- `GS1_DESADV_JSON` is the canonical despatch advice type (matches the published
  protocol registry); `GS1_DESPATCH_ADVICE_JSON` is a deprecated alias still accepted.
- Validation with Node 22: 43 positive examples and 48 rejection fixtures pass
  `make validate-all`; `make lint` passes; 262 embedded schema examples validated;
  example arithmetic checked.
- Unverified: the ASYCUDA mapping in `docs/16` comes from one public non-Venezuelan
  sample; no Venezuelan SIDUNEA file, assessment notice or tariff table was available.
- Downstream not updated: `kontext-domain` generated L2 routing schema still lists only
  the deprecated name; the protocol registry has no `FIDEX_*_JSON` types and lists
  `GS1_RECADV_JSON`, which has no schema here.

Next: obtain a real SIDUNEA declaration XML and an assessment notice from a customs
agent, confirm section 16.6, then start the translator in its own repository.

## Finance Draft Added (2026-10-01)

- Added eight `FIDEX_*_JSON` finance document families and shared finance primitives.
- Preserves the four-field routing envelope, existing supply-chain schemas and URI references.
- Finance amounts use decimal strings in native currency; the commercial USD pricing convention is not a bank-account constraint.
- Finance documents use `fidex-` filenames because they are FideX profiles, not certified GS1 messages.
- English and Spanish finance specification, mapping guide, connector acceptance rules and product roadmap accompany the schemas.
- Baseline verified with Node 22: 16 positive and 9 negative examples (older counts below are historical).
- Final validation: 36 positive examples (20 finance) and 37 rejection fixtures (28 finance) pass `make validate-all`; `make lint` passes.
- Audited 170 finance property definitions and validated all 178 embedded schema examples. Sample statement, FX and remittance arithmetic and 14 new-guide internal links verified.
- `validate-one` handles `fidex-` filenames and `./` paths; the negative runner fails on schema-compiler/tool errors instead of treating them as expected rejection.
- Bank adapters, business-rule validation, authorization and standards conformance testing remain implementation work outside this specification repository.

Next: review the draft with a pilot bank/ERP team, select a contracted bank feed,
pin its exact interface/profile, and implement acceptance rules F01-F14 in the
adapter repository. See `docs/15-finance-interoperability.md`. No release version
was bumped, no bank integration was deployed, and no standards certification is claimed.

The historical v1.7 notes below predate the released v1.8 product-identifier change.

---

## Current Focus

**Last completed**: v1.7.0 — `schemas/_common/patterns.schema.json` added (`$id`
`https://schemas.fidex.io/v1/common/patterns`), hosting reusable `$defs` for `rif`, `gln`,
`gtin`, `sicm` extracted verbatim from `party.schema.json`, `product-identity.schema.json`,
`customer-master`, and `jmdn` schemas. Downstream repos can now `$ref` a single `$def` without
inheriting `unevaluatedProperties: false` — the 2020-12 closed-schema extension gap is closed.
`party.schema.json`, `product-identity.schema.json`, `gs1-customer-master.schema.json`, and
`gs1-jmdn.schema.json` refactored to `$ref` the shared defs (pure refactor, no validation
behavior change). `Makefile`'s `validate-jmdn` target updated to load `_common` schemas since
J-MDN now depends on `patterns.schema.json`. SSCC and SHA-256 were investigated but not
extracted — neither pattern is duplicated *across* schema files (SSCC appears once; SHA-256
appears twice but both occurrences are within the single `jmdn` schema). `make validate-all`
stays green: 15 positive ✅ + 8 negative ✅ (unchanged from baseline).

**Next (v1.8.0 candidates)**:
- Logo optimization (`pngquant` — 766K → ~80K)
- `docs/es/00-referencia-rapida.md` — Spanish quick-reference translation
- Revisit SSCC/SHA-256 `$defs` if/when a second schema needs to duplicate those patterns

---

## Recent Changes

| Version | Date | Change |
|---|---|---|
| v1.7.0 | 2026-07-22 | `schemas/_common/patterns.schema.json` — shared `$defs` (RIF, GLN, GTIN, SICM); refactored `party`, `product-identity`, `customer-master`, `jmdn` schemas to `$ref` them |
| v1.6.1 | 2026-03-09 | AI agent tooling: AGENTS.md, llms.txt, GLOSSARY.md, .clinerules, agent cookbook, `examples` on all schemas |
| v1.6.0 | 2026-03-09 | J-MDN schema, Spanish docs 10–12, 8 negative fixtures, quick-reference, logos |
| v1.5.0 | 2026-03-09 | Observer Node spec, DLT anchoring, JSONata maps, negative test suite |
| v1.4.0 | 2026-03-09 | GitHub Actions CI/CD, `ajv-formats`, Spanish docs 01–04, Memory Bank completion |
| v1.3.0 | 2026-03-09 | Spanish documentation layer added (`docs/es/05–09`, `README.es.md`) |
| v1.2.0 | 2026-03-09 | ERP integration mapping guides for Odoo, Profit, Saint, Galac, SAP B1 |
| v1.1.0 | 2026-03-09 | Credit/Debit Notes + IVA/ISLR Tax Retention added |
| v1.0.0 | 2026-03-09 | Initial release — 6 document types, 10 common schemas, full docs |

---

## Active Decisions & Considerations

### Resolved in v1.6 ✅
- `schemas/jmdn/gs1-jmdn.schema.json` with `if/then/else` stage enforcement
- Spanish translations docs 10–12 (EN/ES parity restored)
- 8 negative test fixtures across all 7 schema domains
- `docs/00-quick-reference.md` implementor cheat sheet
- FideX + Greicodex logos in README headers
- GLN pattern normalized to `^[0-9]{13}$` across all schemas
- `npm test` added to `package.json`

### Resolved in v1.7 ✅
- `schemas/_common/patterns.schema.json` — centralized RIF/GLN/GTIN/SICM `$defs`; SSCC/SHA-256
  investigated but left inline (not duplicated across schema files)
- `party`, `product-identity`, `customer-master`, `jmdn` schemas refactored to `$ref` the
  shared `$defs`
- `Makefile` `validate-jmdn` target updated to load `_common` schemas

### Next (v1.8 candidates)
- `docs/es/00-referencia-rapida.md` — Spanish quick-reference translation
- Logo optimization (766K PNG → WebP ~80K)

### Resolved in v1.5 ✅
- `gs1-order.schema.json` `if/then` enforcement for QUOTE/ORDER_CONFIRMED
- `minLength: 1` on remaining required string fields (catalog, customer-master, despatch-advice, product-identity)
- Government Observer Node spec (`docs/10`)
- DLT/Merkle anchoring protocol (`docs/11`)
- JSONata transformation maps reference (`docs/12`)
- Negative test suite (`examples/_invalid/`, `make validate-negative`, `make validate-all`)

---

## Important Patterns & Preferences

1. **All enum values in English** — never add Spanish enum values even for Venezuelan-specific fields
2. **`unevaluatedProperties: false`** on all domain schemas — strict by default, prevents undocumented fields
3. **`$ref` via URI** (`https://schemas.fidex.io/v1/common/...`) — ajv loads all common schemas with `-r` flag
4. **Bilingual descriptions** — every `description` field ends with ` / ` and Spanish translation
5. **Version badge in README** — must match `package.json` version and latest CHANGELOG entry
6. **Fiscal isolation** — Venezuelan fields (`fiscal_totals_ves`, `fiscal_control`) always optional; document valid without them
7. **EN/ES parity** — every new English doc in `docs/` must have a Spanish counterpart in `docs/es/`

---

## Learnings & Insights

- The `if/then` approach works well in both invoice and order schemas; requires `--strict=false` in ajv due to `allOf` sub-schema type inference
- `unevaluatedProperties: false` on the root level document correctly rejects undeclared root-level keys
- The `DOMAIN` extraction heuristic in `validate-one` is sufficient for all standard `examples/{domain}/` paths but fails on `./` prefixed paths — fixed with `patsubst`
- `retention_period` as a required YYYY-MM field is a SENIAT compliance requirement — never make it optional
- Negative test examples in `examples/_invalid/` must be structurally valid JSON but semantically invalid — they confirm the schema rules work as intended
- The `validate-negative` Makefile target uses inverted exit-code logic: ajv exit 0 (valid) = test failure; ajv exit 1 (invalid) = test pass

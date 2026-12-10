# 16 — Foreign Trade and Customs

Status: **Draft, Unreleased**. Written on 2026-12-10. Repository release remains
v1.8.0. [Español](es/16-comercio-exterior-aduanas.md).

## Purpose and Boundaries

FideX was built for domestic pharmaceutical trade. An importer also has to
nationalise the goods before it can sell them, and today that step is done by
retyping the commercial invoice into the customs system. This draft lets the same
FideX documents feed that step and bring its result back to the ERP:

1. the **despatch advice** now describes several packages, each with its own SSCC;
2. the despatch advice and the invoice accept an **optional foreign-trade extension**;
3. a neutral **customs declaration data** document carries what a customs
   declaration needs and a commercial invoice does not have;
4. a **customs clearance notice** returns the duties actually paid and the landed
   cost per product and lot.

What this draft is not:

- It is not a customs declaration. `FIDEX_CUSTOMS_DECLARATION_JSON` is the input of
  a national translator. The customs agent who signs the declaration remains
  responsible for classification, valuation and filing.
- It is not a binding of the WCO Data Model and claims no conformance to it. Field
  names follow concepts common to customs declarations.
- It contains no country-specific logic. Mapping to a national system (for example
  ASYCUDA/SIDUNEA in Venezuela) belongs in a separate translator repository.
- Tax rates, tax codes, exchange rates, office names and permit numbers in the
  examples are illustrative. They are not legal values.

The schemas are normative for **structure**. MUST and MUST NOT below define
additional requirements that JSON Schema cannot check.

## 16.1 Despatch Advice: Several Packages

`payload.logistics.packaging` keeps `total_packages` and the single `sscc`, so every
existing document stays valid. Three things were added:

| Field | Meaning |
|---|---|
| `packaging.packages[]` | One entry per logistic unit ([`logistic-unit`](../schemas/_common/logistic-unit.schema.json)): `sscc` or `package_number`, `package_type`, `parent_sscc`, `gross_weight`, `net_weight`, `temperature_range`, `seal_number` |
| `packaging.total_gross_weight`, `total_net_weight` | Optional shipment weights |
| `lines[].package_allocations[]` | Which units hold the line and how much of it: `sscc` or `package_number`, plus `qty` |

A unit is identified by its SSCC when it is GS1-labelled and by the marks printed on
it (`package_number`) when it is not, which is common on shipments from suppliers
outside the GS1 pharmaceutical chain. A carton inside a pallet points to the pallet
with `parent_sscc`.

Rules a validator MUST apply beyond the schema:

| ID | Rule |
|---|---|
| D01 | `total_packages` equals the number of entries of `packages` without `parent_sscc` |
| D02 | Every `sscc` and `package_number` is unique within the document |
| D03 | The quantities of `package_allocations` of a line add up to `qty.shipped` |
| D04 | Every allocation references a unit present in `packages` |
| D05 | When `packaging.sscc` and `packages` are both present, that SSCC is one of the units |
| D06 | `parent_sscc` references a unit present in `packages` and never the unit itself |

Examples: [several packages, domestic](../examples/despatch-advice/02-asn-multi-package.json),
[import shipment](../examples/despatch-advice/03-asn-import-trade-extension.json).

## 16.2 Optional Foreign-Trade Extension

Domestic documents omit it. It follows the same extensible-object approach as
`fiscal_control`: an isolated object that never changes the meaning of the core
fields. Types live in [`schemas/_common/trade.schema.json`](../schemas/_common/trade.schema.json).

| Where | Object | Content |
|---|---|---|
| `payload.trade` of the despatch advice and the invoice | `tradeTerms` | `incoterm`, `freight`, `insurance`, `other_charges`, `transport_mode`, `transport_document`, `port_of_loading`, `port_of_discharge`, `country_of_export`, `country_of_destination` |
| `lines[].trade` of the despatch advice and the invoice | `tradeItem` | `tariff_code`, `country_of_origin`, `gross_weight`, `net_weight`, `permits` |

Conventions:

- **Money** uses the exact decimal-string type of the finance profile
  (`{"value": "400.00", "currency": "USD"}`), because freight and insurance are often
  charged in a currency other than the invoice currency. The existing commercial
  fields of the invoice keep their numeric USD convention.
- **Weights** are numbers with a UN/ECE Recommendation 20 unit (`KGM`, `GRM`, `LBR`, `TNE`).
- **Countries** are ISO 3166-1 alpha-2; **ports** are UN/LOCODE.
- **Tariff code**: `hs_code` is the six-digit Harmonized System subheading, which is
  international. `national_code` is the full code of the importing country's tariff.
  Its length and meaning are national, so the schema only checks that it is 8 to 12
  digits. A translator MUST NOT derive `national_code` from `hs_code`.
- **Incoterm**: the 2020 rules plus `DAT` from the 2010 edition.

Classifying a product is done once and reused. The tariff code and the sanitary
permit depend on the product, not on the shipment, so an implementation should keep
them in its product master keyed by GTIN and copy them into each document.

## 16.3 Document References

Customs documents reference commercial documents by the **number printed on
them**, never by a transport identifier. An invoice that entered through a PDF or
message parser never had an AS5 `message_id`, but it always has an invoice number
and the number of the purchase or consignment order it answers.

`payload.references[]` uses `documentReference`: `doc_type`, `document_number`,
and optionally `issuer_name`, `issued_at` and `message_id`. The schema requires:

- at least one reference with `doc_type` `INVOICE`, and
- at least one reference with `doc_type` `PURCHASE_ORDER` or `CONSIGNMENT_ORDER`.

`message_id` is informative. A receiver MUST match on `doc_type`,
`document_number` and issuer, and MUST NOT reject a reference because
`message_id` is absent.

## 16.4 `FIDEX_CUSTOMS_DECLARATION_JSON` — Customs Declaration Data

**Who sends it**: importer, or the exporter on its behalf.
**Who receives it**: the customs agent, or the translator that prepares the
declaration for the agent.
**`doc_type`**: `CUSTOMS_DECLARATION_DATA`.
Schema: [`fidex-customs-declaration.schema.json`](../schemas/customs-declaration/fidex-customs-declaration.schema.json).

| Block | Content |
|---|---|
| `document_info` | `document_number`, `created_at`, `status`, `flow` (`IMPORT`/`EXPORT`), `procedure_code`, `customs_office` |
| `references` | Invoice and order, see 16.3 |
| `parties` | `exporter`, `importer`, `declarant` — each with country, and RIF or a foreign tax identifier |
| `trade` | `tradeTerms`; `incoterm` and `country_of_export` are required |
| `valuation` | `invoice_total`, `customs_value`, `apportionment_basis`, optional `exchange_rate` |
| `packaging` | Package count, weights, logistic units, containers |
| `lines[]` | Product, customs wording, `trade` (tariff code and origin required), quantity, lots, and the value split into invoice, freight, insurance, other and customs value |

Status:

| Status | Meaning | Additionally required by the schema |
|---|---|---|
| `DRAFT` | Data still missing; typical right after parsing an invoice | — |
| `READY_FOR_FILING` | Complete for the agent to file | `packaging`, `trade.transport_document`, `parties.declarant`, `valuation.customs_value` |
| `FILED` | The agent lodged a declaration built from it | same as above |
| `CANCELLED` | Withdrawn | — |

Rules beyond the schema:

| ID | Rule |
|---|---|
| C01 | The line `value.invoice` amounts add up to `valuation.invoice_total` |
| C02 | Freight, insurance and other costs are distributed across lines by `apportionment_basis`; the distributed amounts add up exactly to the totals in `trade`, with any rounding remainder assigned to the last line |
| C03 | `value.customs_value` of a line equals its invoice value adjusted by the distributed costs according to the Incoterm; costs the Incoterm already includes in the invoice value are not added again |
| C04 | The line customs values add up to `valuation.customs_value` |
| C05 | The lot quantities of a line add up to `qty.declared` |
| C06 | The line gross weights add up to `packaging.total_gross_weight` |
| C07 | A document in `READY_FOR_FILING` carries `national_code` on every line |

Examples: [ready for filing](../examples/customs-declaration/01-import-ready-for-filing.json),
[draft from a parsed invoice](../examples/customs-declaration/02-draft-from-parsed-invoice.json).

## 16.5 `FIDEX_CUSTOMS_CLEARANCE_JSON` — Customs Clearance Notice

**Who sends it**: the customs agent, or the translator that reads the customs output.
**Who receives it**: the importer's ERP.
**`doc_type`**: `CUSTOMS_CLEARANCE_NOTICE`.
Schema: [`fidex-customs-clearance.schema.json`](../schemas/customs-clearance/fidex-customs-clearance.schema.json).

| Block | Content |
|---|---|
| `document_info` | `document_number`, `created_at`, `status`, `assessed_at`, `released_at` |
| `declaration` | `registration_number`, `registration_date`, `customs_office`, `flow`, `procedure_code`, `selectivity_channel` |
| `references` | Invoice and order, see 16.3; may also reference the `CUSTOMS_DECLARATION_DATA` |
| `parties` | `importer`, `declarant`, optional `exporter` |
| `exchange_rate` | Rate customs applied |
| `assessment` | `customs_value`, `duties_taxes[]`, `total_duties_taxes`, `other_costs[]`, `total_landed_cost` |
| `payment` | Reference, instant, amount, bank |
| `lines[]` | Product, tariff code, quantity, lots, customs value, duties and taxes, and `landed_cost` (`total`, `per_unit`) |
| `source_evidence` | Where the figures came from: `format`, `extraction`, `filename`, `sha256` |

Each duty or tax keeps two identifiers: `tax_type` is a neutral category
(`IMPORT_DUTY`, `VAT`, `CUSTOMS_FEE`, `EXCISE`, `OTHER`) and `tax_code` is the code
exactly as the customs system prints it, so nothing is lost in translation.

`source_evidence` is mandatory. A notice produced by reading a PDF
(`DOCUMENT_PARSER`) or typed by a person (`MANUAL_ENTRY`) does not have the
reliability of one mapped from structured output (`XML_MAPPING`), and the receiving
ERP needs to know which one it got before it posts costs.

Status: `PAID` and `RELEASED` require `payment`; `RELEASED` also requires
`document_info.released_at`.

Rules beyond the schema:

| ID | Rule |
|---|---|
| L01 | `assessment.total_duties_taxes` equals the sum of `assessment.duties_taxes[].amount` |
| L02 | `assessment.total_landed_cost` equals customs value plus duties and taxes plus `other_costs` |
| L03 | The line customs values add up to `assessment.customs_value` |
| L04 | For each `tax_code`, the line amounts add up to the declaration-level amount |
| L05 | `landed_cost.total` of a line equals its customs value plus its duties and taxes plus `other_costs_allocated` |
| L06 | The line `landed_cost.total` amounts add up to `assessment.total_landed_cost` |
| L07 | `landed_cost.per_unit` equals `landed_cost.total` divided by `qty.cleared` |
| L08 | The lot quantities of a line add up to `qty.cleared` |
| L09 | All amounts of `assessment` and `lines` are in the same currency |

Recoverable taxes are not separated here. Whether a tax is a cost or a credit
depends on the importer's fiscal position, so the ERP decides which `tax_type`
values enter the inventory cost.

Example: [released import](../examples/customs-clearance/01-import-released.json).

## 16.6 Mapping to an ASYCUDA World Declaration

SIDUNEA is the Spanish name of ASYCUDA, the UNCTAD customs system. ASYCUDA World
can save and load a declaration as an XML file. The table maps the neutral document
to the element names **observed in a public sample** of such a file.

> The sample is a 2016 import declaration from another country, found in a public
> repository. The XML layout is configured by each national deployment. This
> mapping has **not** been verified against a Venezuelan SIDUNEA file and MUST be
> confirmed against a real one before a translator is written.

| FideX field | ASYCUDA element (as observed) |
|---|---|
| `document_info.flow` | `Property/Sad_flow` (`I` / `E`) |
| `document_info.procedure_code` | `Identification/Type/Type_of_declaration` + `Declaration_gen_procedure_code`; per item `Tarification/Extended_customs_procedure`, `National_customs_procedure` |
| `document_info.customs_office` | `Identification/Office_segment/Customs_clearance_office_code`, `…_name` |
| `parties.exporter` | `Traders/Exporter/Exporter_code`, `Exporter_name` |
| `parties.importer` | `Traders/Consignee/Consignee_code`, `Consignee_name` |
| `parties.declarant` | `Declarant/Declarant_code`, `Declarant_name`, `Declarant_representative` |
| `document_info.document_number` | `Declarant/Reference/Number` |
| `trade.country_of_export` | `General_information/Country/Export/Export_country_code` |
| `trade.country_of_destination` | `General_information/Country/Destination/Destination_country_code` |
| `trade.incoterm` | `Transport/Delivery_terms/Code`, `Place`; per item `IncoTerms/Code`, `Place` |
| `trade.transport_document.vessel_or_flight` | `Transport/Means_of_transport/Departure_arrival_information/Identity` |
| `trade.transport_mode` | `Transport/Means_of_transport/Border_information/Mode` (numeric code) |
| `trade.port_of_loading` | `Transport/Place_of_loading/Code` |
| `valuation.invoice_total` | `Valuation/Gs_Invoice/Amount_foreign_currency`, `Currency_code` |
| `trade.freight` | `Valuation/Gs_external_freight/Amount_foreign_currency`, `Currency_code` |
| `trade.insurance` | `Valuation/Gs_insurance/Amount_foreign_currency`, `Currency_code` |
| `trade.other_charges` | `Valuation/Gs_other_cost` |
| `valuation.exchange_rate.rate` | `…/Currency_rate` of each amount |
| `valuation.customs_value` | `Valuation/Total_CIF` (national currency) |
| `packaging.total_packages` | `Property/Nbers/Total_number_of_packages` |
| `packaging.total_gross_weight` | `Valuation/Weight/Gross_weight` |
| `packaging.containers[]` | `Container/Container_identity`, `Container_type` |
| `lines[]` | `Item` (repeated); count in `Property/Nbers/Total_number_of_items` |
| `lines[].trade.tariff_code.national_code` | `Item/Tarification/HScode/Commodity_code` + `Precision_1` |
| `lines[].trade.country_of_origin` | `Item/Goods_description/Country_of_origin_code` |
| `lines[].goods_description` | `Item/Goods_description/Description_of_goods`, `Commercial_Description` |
| `lines[].trade.gross_weight`, `net_weight` | `Item/Valuation_item/Weight_itm/Gross_weight_itm`, `Net_weight_itm` |
| `lines[].value.invoice` | `Item/Valuation_item/Item_Invoice/Amount_foreign_currency` |
| `lines[].value.freight`, `insurance` | `Item/Valuation_item/item_external_freight`, `item_insurance` |
| `lines[].value.customs_value` | `Item/Valuation_item/Total_CIF_itm` (national currency) |
| `lines[].qty` | `Item/Tarification/Supplementary_unit/Suppplementary_unit_quantity` |
| package count and marks of a line | `Item/Packages/Number_of_packages`, `Marks1_of_packages`, `Kind_of_packages_code` |
| `references[]`, `lines[].trade.permits[]` | `Item/Attached_documents/Attached_document_code`, `…_reference`, `…_date` |
| clearance `declaration.registration_number` | `Identification/Registration/Number`, `Date` |
| clearance `assessment.duties_taxes[]` | `Global_taxes/Global_tax_item`, `Financial/Amounts/Totals_taxes` |
| clearance `lines[].duties_taxes[]` | `Item/Taxation/Taxation_line`: `Duty_tax_code`, `Duty_tax_Base`, `Duty_tax_rate`, `Duty_tax_amount` |

Two things the sample shows that matter for a translator:

- ASYCUDA distributes freight and insurance itself with a per-item coefficient
  (`Alpha_coeficient_of_apportionment`). A translator should supply the totals and
  the weights and let the system distribute, or reproduce its rounding exactly.
- The sample has no element for lots or expiry dates. They travel only in the FideX
  documents, which is why the clearance notice re-attaches them to each line.

## 16.7 Document Type Names

The despatch advice had two names: the FideX AS5 protocol registry
(`draft-greicodex-fidex-protocol`) calls it `GS1_DESADV_JSON`, and this repository
called it `GS1_DESPATCH_ADVICE_JSON`. The protocol registry is published and cannot
be edited, so its name is now canonical here:

- New senders MUST use `GS1_DESADV_JSON`.
- Receivers MUST keep accepting `GS1_DESPATCH_ADVICE_JSON` until a future major
  version removes it. [`04-asn-deprecated-document-type.json`](../examples/despatch-advice/04-asn-deprecated-document-type.json)
  keeps the alias under test.

Still open: the protocol registry lists `GS1_RECADV_JSON` (receiving advice), for
which this repository has no schema; and the protocol registry does not yet list the
`FIDEX_*_JSON` finance and customs types.

## 16.8 Open Points

- No Venezuelan SIDUNEA declaration file, assessment notice or tariff table was
  available. Section 16.6 and the `national_code` length are therefore unverified
  for Venezuela.
- Whether the assessment reaches the importer as structured data or only as a
  printed document is unknown; it decides whether the clearance notice can be
  produced with `XML_MAPPING` or needs `DOCUMENT_PARSER`.
- Export declarations use the same schema with `flow` `EXPORT`, but no export
  example was written or reviewed.
- Rules D01–D06, C01–C07 and L01–L09 are not implemented anywhere; a validator
  for them belongs with the translator.
- No customs agent or importer has reviewed this draft.

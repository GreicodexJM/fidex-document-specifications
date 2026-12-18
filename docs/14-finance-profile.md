# FideX Finance Profile 1.0

Status: **Draft, Unreleased**. Reviewed on 2026-10-01. Repository release remains
v1.8.0. [Español](es/14-perfil-financiero.md) ·
[Standards, connectors and roadmap](15-finance-interoperability.md) ·
[ISO 20022 alignment](17-iso20022-alignment.md).

## Purpose and Boundaries

One FideX JSON contract should connect a business's ERP, treasury tools and bank
adapters, from a single-account small business to a multi-entity enterprise. The
first profile covers account visibility, payments, requests to pay, remittance,
reconciliation and cash position. It extends the existing supply-chain documents
through references rather than introducing another invoice format.

The schemas are normative for **structure**. MUST and MUST NOT in this document
define additional finance-profile requirements for implementations. They are not
claims about a bank's capabilities or legal requirements. Passing JSON Schema
validation alone does not confer execution authority or standards certification.
This repository supplies contracts and examples, not banking connections, payment
execution, a reconciliation engine, or an authorization service.

The design borrows business semantics from ISO 20022, GS1 and UN/EDIFACT. FideX JSON
is a separate representation, not official ISO 20022 JSON or a lossless encoding of
every SWIFT/EDIFACT field. See the sourced mapping guide before building adapters.

## Document Catalogue

All finance schemas are in `schemas/{domain}/fidex-{domain}.schema.json`, with
`$id` `https://schemas.fidex.io/v1/{domain}/schema`. The `FIDEX_` prefix avoids
representing these new profiles as GS1-certified message types.

| Routing `document_type` | Domain | Producer -> consumer | Business meaning |
|---|---|---|---|
| `FIDEX_BANK_ACCOUNT_JSON` | `bank-account` | Account connector -> ERP/treasury | Account registry updates, ownership and supported operations |
| `FIDEX_ACCOUNT_REPORT_JSON` | `account-report` | Bank connector -> ERP/treasury | Statement, intraday report or debit/credit notification |
| `FIDEX_PAYMENT_INSTRUCTION_JSON` | `payment-instruction` | Authorized corporate endpoint -> bank connector | One or many credit transfers or supported mobile payments |
| `FIDEX_PAYMENT_STATUS_JSON` | `payment-status` | Bank connector -> originating endpoint | Per-payment observations, rejection, settlement or return |
| `FIDEX_COLLECTION_REQUEST_JSON` | `collection-request` | Creditor endpoint -> payer/collection provider | Request to pay identified business documents |
| `FIDEX_REMITTANCE_ADVICE_JSON` | `remittance-advice` | Payer -> payee | Allocation of a payment to invoices, notes and withholdings |
| `FIDEX_RECONCILIATION_JSON` | `reconciliation` | Reconciliation endpoint -> ERP/treasury | Entry-to-document matches and independent ERP posting outcomes |
| `FIDEX_CASH_POSITION_JSON` | `cash-position` | Treasury endpoint -> authorized consumer | Account positions in native currencies with source timestamps |

Every family has valid and rejection fixtures. Begin with
[`01-payment-instruction.json`](../examples/payment-instruction/01-payment-instruction.json),
then follow the status, report, remittance and reconciliation examples carrying
`PAYRUN-001`, `PAY-001`, `BANK-PAY-001` and `ENTRY-001`. Alternative scenario examples
are independently illustrative; references such as `REPORT-US-001` are placeholders,
not additional documents promised by the fixture suite. All bank details are synthetic.

## Envelope and Identity

Keep exactly the existing two keys: `kontext_routing` and `payload`. Routing contains
only `tenant_id`, `receiver_id`, `document_type` and `correlation_id`. Do not add bank
accounts, credentials, amounts, language preferences, or a second transport ID there.
Transport IDs and JWS/JWE protection remain responsibilities of the AS5 protocol.

Each payload includes `document_info.version = "1.0"`, `document_number` and
`created_at`. Both the finance profile version and an adapter's bank-message version
are independent of the repository package version and AS5 transport version.

| Key | Scope and required behavior |
|---|---|
| `document_number` | Unique and immutable within authenticated sender + routing document type |
| `correlation_id` | Groups a business workflow; MUST NOT be used as a payment deduplication key |
| `idempotency_key` | Unique within authenticated business tenant + receiving connector + operation family; stable across AS5 retries |
| `account_id`, `party_id`, `beneficiary_id` | Tenant registry identities, resolved only in that tenant; never globally trusted account authority |
| `payment_id` | Unique within the referenced instruction; collections have one item with this key |
| `end_to_end_id` | Originator-assigned payment reference, preserved where supported; duplicate checks follow the bank profile |
| `entry_id` | Stable within tenant + account across reports and pages; a bank reference alone may not be unique |
| `event_id` | Unique within authenticated source + original sender + original document + payment item |
| Document reference | `issuer_id` + `doc_type` + `document_number`, preventing collisions between suppliers |

The receiver MUST bind `tenant_id` to the authenticated AS5 sender and validate
delegation when a connector acts for another entity. Payload identifiers and
`authorization_reference` are references to trusted records, not proof of permission.

## Common Types and Locale

[`finance.schema.json`](../schemas/_common/finance.schema.json) defines reusable
`$defs`. Existing `party` and RIF definitions are reused through URI references.
The finance reference type is intentionally separate from the fiscal
`related-documents` type: it does not require copying original totals as JSON numbers.

| Concept | Representation and rule |
|---|---|
| Money | `{ "value": "7087.50", "currency": "VES" }`; exact unsigned decimal string, at most 18 integer and 8 fractional digits |
| Sign | `CREDIT`/`DEBIT` for bank entries and balances; never negative money values |
| Payment | Strictly positive amount; no zero payment, numeric JSON value, thousands separator, comma decimal or exponent |
| Currency | ISO 4217 alphabetic code; currency membership and permitted scale are business checks |
| Dates | `YYYY-MM-DD` for bank dates; RFC 3339 with offset for instants; display locale is outside the wire format |
| Party | Stable `party_id`, optional existing `details` (name/RIF/GLN), optional international `tax_identifiers` |
| Account | Tenant ID, owner, currency, institution and one identification scheme: `IBAN`, `VE_ACCOUNT`, `LOCAL` or `TOKEN` |
| Institution | Registered ID and country; BIC and national clearing code only when applicable |
| Provenance | `system_id`, original `message_id`, format, received instant and exact `format_version` for standards messages |

Amounts MUST retain the account or settlement currency. The supply-chain USD base
convention remains a commercial-pricing convention; finance does not force a VES or
EUR bank account through USD. Calculations MUST use decimal arithmetic, not binary
floating point. The adapter's published profile MUST pin currency minor units and
rounding rules. This profile defaults to round-half-up at the target currency's minor
unit for a declared FX conversion; a different bank rule requires an explicit adapter
profile and reconciliation of the difference. Bank-reported amounts MUST NOT be
recalculated or rounded on import.

No pharma identifier is mandatory for finance. RIF, local account numbers and mobile
payment details are used only where applicable. `VE_ACCOUNT` checks 20-digit syntax;
IBAN and BIC patterns check syntax. Check digits, directory membership, actual account
ownership and national clearing requirements MUST be verified by the adapter.
The `MOBILE_PAYMENT` profile is limited to VES and an explicit Venezuelan destination.
Its normalized tax ID uses the existing RIF representation; adapters must confirm and
translate the bank's accepted identity scheme. No claim of bank participation is made.

Localized labels and `es-VE` formatting belong in applications. Wire names and enums
remain English. Phone numbers use international notation. Identifiers remain strings
so leading zeros are preserved. Credentials, OTPs, access tokens, private keys and card
security data MUST NOT appear in any document; `TOKEN` means an account reference,
not an authentication token.

## Account Visibility and Cash Position

`bank-account` is an upsert feed. Omission does not delete an account; an explicit
`CLOSED` or `BLOCKED` record conveys availability. Capabilities describe supported
operations, not the user's granted permissions. Each currency pocket is a separate
account record. Reconnection must preserve the tenant's stable account identity.

`account-report` represents one account/currency per document, with a `report_id`,
report interval, page number and last-page flag. Each page has its own document number.
Statement pages repeat report-level opening and closing booked balances. An importer
MUST assemble all pages and deduplicate entries before declaring a statement complete.
Never sum repeated balances. Statement entries MUST be booked; intraday reports may
contain pending entries. An empty statement is valid. A notification requires entries
and does not imply complete coverage of an interval.

From the account owner's perspective, credits increase a balance and debits decrease
it. A debit balance is an overdraft. A reversal's reported direction already determines
its sign; `is_reversal` MUST NOT invert it again. Preserve the original reference when
available. Balance validation applies to a complete booked statement:

`signed closing = signed opening + booked credits - booked debits`.

Imports MUST preserve original evidence and provenance in authorized storage. If the
source has no stable entry key, the connector profile must define persistent identity
assignment and ambiguous-duplicate handling; amount/date/description alone is unsafe.
A pending-to-booked update must retain or explicitly correlate identity in the adapter.
Do not count the same entry again when it reappears in an intraday or final statement.

`cash-position` cites account report documents and retains each balance's `as_of`.
It is a selected snapshot, not a guarantee of all accounts or live data. Aggregate
only the same balance type and currency. Booked and available balances are alternatives,
not amounts to add. FX-converted consolidated totals and forecasts are deferred; a
consumer may calculate them separately with an explicit rate source and timestamp.

## Payment and Collection Lifecycle

A payment instruction has one debtor account and execution date, and one or more
payments. Each item has its own ID, end-to-end reference, creditor, destination,
method and amount. The adapter MUST reject unsupported currency, method or destination
combinations before execution. The draft supports same-currency transfers; an FX
valuation attached to remittance does not authorize a bank FX trade.

Before submission, the endpoint MUST check account ownership/delegation, beneficiary
resolution, limits, bank service availability and approval policy. A small business
may use a bank-authorized single approver; an enterprise may require multiple independent
approvers. Approval evidence is maintained by the authorization service and bound to
the exact instruction contents. Changing an amount, destination or item invalidates
prior approval. Autonomous or AI-generated recommendations do not grant authority.

1. Persist and validate the operation and idempotency key before attempting bank submission.
2. A repeated key with identical contents returns the existing operation and known status.
3. The same key with different contents MUST fail with `IDEMPOTENCY_CONFLICT`.
4. A timeout after possible submission creates an `UNKNOWN` observation. Query bank evidence;
   do not generate a new key or blindly resubmit. Persist the bank mapping across restarts.
5. Batches may partly succeed. Retry only items proven not to have executed, under the
   published connector recovery procedure. Delivery does not make a batch atomic.

The adapter contract MUST publish its canonical-content comparison method and retention
period for deduplication records. It MUST NOT silently execute a reused archived key;
retain a tombstone or reject the old scope after detailed records expire.

| Status | Meaning and evidence |
|---|---|
| `RECEIVED` | Business endpoint has accepted the request into its workflow |
| `PENDING_APPROVAL` | Required approval has not been established |
| `SUBMITTED` | Sent to the bank; outcome is not yet known |
| `ACCEPTED` | Bank accepted processing; not proof of settlement |
| `PROCESSING` | Bank processing is ongoing |
| `SETTLED` | Bank-profile evidence establishes settlement; bank reference and settled amount required |
| `REJECTED` | Rejected item; reason required |
| `CANCELLED` | Cancellation confirmed by the authoritative endpoint; never inferred from a request |
| `RETURNED` | Later full/partial return with new reference, original bank reference, amount and reason |
| `UNKNOWN` | Outcome uncertain; reason required and duplicate execution prohibited |

These are observations, not a requirement that every bank emits every intermediate
state. An endpoint may jump from `SUBMITTED` to `SETTLED` with adequate evidence.
Events are immutable. Duplicate or late observations must not regress settled state;
contradictory evidence requires investigation. Returns retain the original settlement
and cumulatively cannot exceed the settled amount. `payment-status` carries partial
updates: an omitted batch item acquires no inferred status.

An AS5 technical J-MDN acknowledges delivery, not bank acceptance, approval, settlement,
or ERP posting. The fiscal receipt lifecycle of existing fiscal documents does not
create a finance-payment state or prerequisite. Remittance advice is also not proof
that money moved. The bank connector is the authority for normalized bank outcomes.

`collection-request` is a creditor's request to pay, optionally with a provider's HTTPS
payment URL. It does not authorize debiting the payer. A provider must authorize and
correlate any resulting payment independently and may return `payment-status` using
the original collection document and `payment_id`. A correlation string alone cannot
prove a collection settled. Late confirmed receipts remain financial facts after a
request expires. Direct debit, mandates, recurring execution and cancellation requests
are roadmap items, not implicitly enabled by this document.

## Remittance and Reconciliation

An allocation names its business document issuer, type and number. In the ordinary
invoice-payment flow, invoices/debit notes contribute `ADD`; credit notes and actual
withholding vouchers contribute `SUBTRACT`. Amounts remain positive magnitudes. A
refund is a separate payment with explicit parties, not a negative supplier payment.

Every remittance uses one settlement currency and one intended date. The decimal sum
of ADD less SUBTRACT allocations MUST equal `settlement_amount`. A partial payment
allocates only the portion paid, not the original full invoice total. Withholding
references point to the existing `GS1_RETENTION_JSON` documents; a payment deduction
does not create a tax voucher or imply a tax rate.

For a cross-currency invoice allocation, supply both `document_amount` and
`exchange_rate`. The source currency matches the document amount; the target matches
the settlement amount. The product of source amount and rate, rounded under the
declared profile, equals the allocation's settlement amount. The example connects the
existing USD 157.50 invoice to VES 7087.50 at an **illustrative contractual rate of 45**;
it is not a current BCV quotation or fiscal-rate recommendation. Fiscal amounts remain
in the original invoice/retention schemas, not recalculated bank data.

Reconciliation supports one entry to many documents and the same document paid across
several entries. An entry's net allocations plus `unallocated_amount` must equal its
bank magnitude in the same currency. `MATCHED` requires allocations and zero residual;
`PARTIAL` requires allocations and a positive residual. `UNMATCHED` has a reason and
no allocations. `DISPUTED` records an unresolved decision with a reason. Matching and
posting are independent: `POSTED` requires an ERP reference, while `FAILED` needs a
reason. Posting an unmatched entry to suspense, where supported by an ERP profile,
does not make it matched or settle an invoice.

The ERP adapter MUST prevent duplicate journal/payment creation and cumulative
over-allocation of an invoice. It must verify document existence, ownership, direction
and outstanding balance, including notes, returns and retentions. A confidence score
or similar text/amount match alone is insufficient evidence for an authorized posting.

## Validation Responsibilities

`make validate-all` checks JSON syntax and schema fixtures, including required fields,
closed objects, decimal syntax, method constraints and state-dependent requirements.
Schema success is **structural conformance only**. Before a pilot, the implementer MUST
add and run the following behavioral acceptance cases in its adapter/ERP test suite:

| Rule | Acceptance case and expected behavior |
|---|---|
| F01 Authorization | Another tenant's account or beneficiary is rejected; claimed approval text alone never executes |
| F02 Money | Unsupported currency, excessive currency scale, mixed account currencies and implicit FX are rejected |
| F03 Idempotency | Same operation retried produces one bank submission; changed contents conflict; restart preserves the result |
| F04 Uncertain outcome | Timeout after bank acceptance enters investigation; no second transfer is sent |
| F05 Batch identity | Duplicate payment IDs/end-to-end IDs are rejected under the connector policy; partial rejection leaves other items intact |
| F06 Reports | Missing/duplicate pages or contradictory report metadata block completeness; valid empty statement passes |
| F07 Balances | Opening 20000.00 less debit 7087.50 equals closing 12912.50; a one-cent discrepancy is flagged |
| F08 FX | USD 157.50 x illustrative 45.00 equals VES 7087.50; missing, reversed or mismatched currencies fail |
| F09 Allocations | 116.00 invoice - 6.00 credit - 10.00 retention equals 100.00; over-allocation or nonexistent document fails |
| F10 State evidence | J-MDN and bank acceptance cannot set SETTLED; duplicate/late events cannot regress it; returns preserve original evidence |
| F11 ERP idempotency | Replayed reconciliation yields one ERP posting; failed posting cannot be presented as POSTED |
| F12 Time and freshness | Reversed report intervals, future observation times and expired request execution are rejected; late receipts are still recorded |
| F13 Identity and source | Invalid IBAN/national checksum, unknown institution or untrusted provenance cannot become an executable destination |
| F14 Cash aggregation | Duplicate accounts or duplicate balance types are rejected; VES/USD and available/booked are never summed together |

These rules depend on other records, arithmetic, authority or external state and are
not claimed as enforced by the schemas. Bank-specific field lengths, purposes,
addresses, fees, cutoffs and regulatory data require a pinned connector profile.

## Evolution

Additions to the registry are backwards-compatible for existing supply-chain payloads.
Older receivers still need an explicit capability update to accept new routing types.
Negotiate document families, finance-profile version and bank-profile versions during
onboarding. Closed schemas reject unknown properties; do not silently discard them.
New required fields or changed monetary semantics require a new finance profile with
versioned schemas, migration examples and bilateral capability negotiation. The draft
must not be called production-ready until the relevant adapter acceptance cases pass.

The [ISO 20022 alignment](17-iso20022-alignment.md) of 2026-12-16 followed this rule:
it added only optional fields to the common finance types, the payment instruction,
the payment status and the account report, so the profile version stays 1.0. Its one
change to an existing constraint widens the BIC pattern to ISO 9362:2014. Rules
I01-I15 of that chapter apply in addition to F01-F14 whenever a document is converted
to or from an ISO 20022 message.

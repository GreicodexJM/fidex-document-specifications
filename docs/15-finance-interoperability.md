# Finance Interoperability and Delivery Roadmap

Status: **Draft, Unreleased**. Research date: 2026-10-01.
[Español](es/15-interoperabilidad-financiera.md) · [Finance contract](14-finance-profile.md) ·
[ISO 20022 alignment](17-iso20022-alignment.md).

## Product Direction

The proposed value is one business integration that carries a payment all the way
from an existing invoice through bank evidence to an ERP posting. Small businesses
should start with a small required dataset; larger businesses add accounts, entities,
approval policies and connectors without changing the basic document model.

Tesote's public site describes consolidated bank visibility, reconciliation,
bidirectional ERP integration and AI assistance, and markets payment/collection
workflows. Its navigation labels payments and collections as forthcoming, while
other sections describe them in operational terms. Treat availability as unverified
until demonstrated. Its published bank counts are vendor claims, not an independently
verified coverage list. These observations come from its
[public site](https://www.tesote.com), not access to its product or internal architecture.

The following are FideX design choices, not claims that competitors lack them:

| Customer outcome | FideX contract | Product work beyond these schemas |
|---|---|---|
| See balances and movements together | Bank account, account report, cash position | Reliable feeds, consent/onboarding, completeness and freshness monitoring |
| Pay suppliers from ERP data | Payment instruction/status plus remittance | Bank-authorized execution, approval policies, limits, duplicate prevention |
| Collect against identified invoices | Collection request and payment status | Provider payment page/link, independent payer authorization, incoming evidence |
| Close the books faster | Reconciliation referencing existing invoices and retentions | Matching engine, exceptions queue, idempotent ERP posting |
| Support multiple legal entities | Account owner and tenant-scoped identities | Delegated access and entity isolation, enterprise administration |
| Automate finance tasks | Structured facts, references and immutable observations | Auditable recommendations and explicitly authorized actions |

Open contracts, documented mappings and an auditable supply-chain-to-payment trail
are the proposed competitive foundation. Connector coverage and operational reliability
must be earned bank by bank; AS5 alone does not provide access to any bank or network.

## Standards Roles

ISO 20022 is the main semantic reference for corporate payments and cash reporting.
Its catalogue distinguishes customer initiation (`pain`) from cash management (`camt`)
and interbank clearing/settlement (`pacs`). We model the corporate boundary here; a
corporate payment instruction is not an interbank `pacs.008`. Message versions must
be selected from the [official ISO 20022 catalogue](https://www.iso20022.org/iso-20022-message-definitions)
and the receiving institution's actual implementation guide.

SWIFT supplies services and usage profiles as well as MT standards; it is not a
single alternative schema. Its corporate guidance covers payment initiation/status
and cash reporting, and distinguishes corporate MT support from interbank migration.
Use the [SWIFT corporate guidance](https://www.swift.com/standards/iso-20022/iso-20022-faqs/corporates)
for the selected service, not a blanket assumption that all MT messages disappeared.

GS1 supplies business identification and order-to-cash semantics. This repository's
existing invoice and retention references remain the commercial side of finance.
GS1's [EANCOM REMADV guide](https://www.gs1.org/sites/default/files/docs/eancom/s4/remadv.pdf)
is a remittance reference; a GLN does not replace a bank account or BIC.

UN/EDIFACT provides established corporate finance message semantics. The
[PAYMUL definition](https://service.unece.org/trade/untdid/d96a/trmd/paymul_d.htm)
describes multiple payments; [FINSTA](https://service.unece.org/trade/untdid/d95a/trmd/finsta_d.htm)
describes an account statement; [BANSTA](https://service.unece.org/trade/untdid/d17a/trmd/bansta_c.htm)
describes banking status. [REMADV](https://service.unece.org/trade/untdid/d20a/trmd/remadv_c.htm)
links payment allocations to commercial documents. These links use specific available
directories to establish meaning, not to mandate a directory for all banks. Some
UNECE/GS1 direct downloads were inaccessible during review; indexed official excerpts
were available. Full directory/MIG review remains a connector acceptance requirement.

## Semantic Crosswalk

This is a conceptual mapping, not an executable translator or equivalence claim.
For payment instructions, payment status and account reports, the element-level
mapping to pinned `pain.001`, `pain.002` and `camt.052/053/054` versions is in the
[ISO 20022 alignment](17-iso20022-alignment.md); the rows below remain the reference
for the other families and for SWIFT MT and EDIFACT.
In particular, acceptance codes, grouping, statement pagination and bank-specific
requirements cannot be resolved by renaming fields.

| FideX family | ISO 20022 reference | SWIFT MT / EDIFACT reference | Limits |
|---|---|---|---|
| Bank account | Account-management concepts; no account-opening operation | Bank account registry/API | Imported master data, not a claim to implement `acmt` processes |
| Account report: STATEMENT | `camt.053` | MT940 / FINSTA | Preserve account, sequence, balances, entries and source references |
| Account report: INTRADAY | `camt.052` | MT942 / FINSTA where profiled | Pending/booked distinction and coverage must survive conversion |
| Account report: NOTIFICATION | `camt.054` | Bank debit/credit advices | Event notification, not a complete statement |
| Payment instruction | `pain.001` | MT101 / PAYMUL | One FideX debtor account/date; split multi-group source messages with preserved references |
| Payment status | `pain.002` plus relevant settlement evidence | BANSTA; MT support depends on service | No generic acceptance-to-SETTLED mapping |
| Collection request | `pain.013` request-to-pay concepts | Provider-specific request/link | Not `pain.008` direct debit; payer authority is separate |
| Remittance advice | `remt.001` concepts | REMADV / GS1 EANCOM REMADV | Allocation explanation does not prove settlement |
| Reconciliation | Application result using bank evidence | ERP-specific | No universal standards-equivalent message asserted |
| Cash position | Derived from account reports | Treasury-specific | Snapshot in native currencies, not an FX trade or forecast |

### Illustrative Field Mapping

Paths below are semantic examples; repeatability and availability vary by exact XSD,
directory and usage guideline. An adapter must pin and test its chosen versions.

| FideX field | Typical source/target concept | Required treatment |
|---|---|---|
| `document_info.document_number` | `GrpHdr/MsgId`, EDIFACT BGM identifier | Preserve original separately when one bank message becomes several documents |
| `requested_execution_date` | `PmtInf/ReqdExctnDt` | Respect the target version's date/date-time choice and bank cutoff |
| `debtor_account_id` | `PmtInf/DbtrAcct` | Resolve authorized account registry; never transmit an internal ID as the bank account number |
| `payments[].end_to_end_id` | `CdtTrfTxInf/PmtId/EndToEndId` | Preserve where supported; do not invent a bank-originated reference |
| `payments[].amount` | `CdtTrfTxInf/Amt/InstdAmt` and currency attribute | Exact decimal conversion; no floating-point arithmetic |
| `payments[].creditor` / `destination` | `Cdtr`, `CdtrAcct`, `CdtrAgt` | Resolve required names, addresses, clearing codes and account scheme |
| `events[].native_status` | `TxSts`, reason information, proprietary bank status | Retain raw value and interpret under a named service profile |
| `entries[].bank_reference` | `Ntry/AcctSvcrRef` or detailed transaction reference | Preserve source reference; assign stable `entry_id` separately when needed |
| Entry amount/direction/status | `Ntry/Amt`, `CdtDbtInd`, `Sts` | Keep entry and transaction-detail granularity explicit |
| Entry booking/value date | `BookgDt`, `ValDt` | Retain date meaning; do not substitute ingestion time |
| `balances[]` | `Bal/Tp`, amount, direction, date | Normalize only recognized balance types; preserve source evidence |
| `allocations[].document` | Structured remittance / REMADV document references | Scope by issuer and retain references to invoices, notes and retentions |

`ACCP`, `ACTC` or `ACSP` must never be treated as universal proof of creditor
settlement. Even a settlement-like source code needs the bank service's documented
meaning and level of detail. Group acceptance must not become settlement events for
all items. Unknown codes become `UNKNOWN` with provenance and investigation.

## Connector Contract

Business endpoint -> AS5 protected exchange -> authorized bank adapter -> bank's
contracted API, file/host-to-host channel or network service. The routing hub reads
only the routing envelope. An adapter may transform data only as an explicitly
authorized endpoint that can decrypt its payload. A bank does not need to speak AS5
if its authorized adapter does.

Before enabling any connector, publish and agree:

1. Bank, country, account products, environment and contracted channels; named operations,
   currencies and destinations supported. Connection transport is separate from payload format.
2. Exact API/XSD/MT release/EDIFACT directory and usage guideline, mapping version, finance
   profile version, and the direction supported. `source.format_version` records imported versions.
3. Required bank-only fields and their source: payload, controlled account/beneficiary master,
   or documented policy. Missing required data produces an explicit rejection. Never invent
   addresses, purpose codes, charges, dates or identity details to make an output validate.
4. Normalization of status, amounts, currency precision, dates, timezones, account identification,
   entry identity, grouping and pagination. Grouped entries must not be duplicated as both
   aggregate rows and detail rows in accounting totals.
5. A field-loss register: source path, retained location, mapping rule and reason for any
   nonrepresentation. Keep original artifacts in controlled evidence storage; reference them by
   source message ID. Reject outbound operations whose required semantics cannot be represented.
6. Consent, authentication and secret storage outside payloads; account ownership, beneficiary
   verification, approvals, limits and operational controls appropriate to the bank service.
7. Idempotency scope/retention, crash recovery, unknown outcomes, partial batches, duplicate
   webhooks and status-query procedures. No promise of exactly-once behavior without bank evidence.
8. Full-report availability, latency/freshness targets, outage/recovery behavior, cutoffs, support
   responsibility and audit retention. Do not advertise polling or file imports as real time.

Some cross-border profiles require structured or hybrid party addresses. SWIFT's
[address guidance](https://www.swift.com/standards/iso-20022/removal-unstructured-address)
illustrates why a minimal FideX payload may need verified master-data enrichment.
This draft does not claim it can directly emit every bank-required field. A connector
must either resolve those fields authoritatively or require a versioned profile extension.

For ERP integration, align to the existing [ERP guides](09-erp-mapping/00-index.md).
Resolve `party_id` to the ERP partner, `account_id` to its bank journal/account,
invoice references to existing receivables/payables, and `erp_posting_reference` to
the created payment/journal entry. Read outstanding balances before allocating;
preserve ERP identifiers and errors. Mapping documentation is not a working connector.

## Adoption Profiles

These are proposed deployment bundles, not different schemas or claims of installed
product features. Each customer enables only supported capabilities.

| Business size | Initial operational scope | Extra implementation controls |
|---|---|---|
| Small | Account feed, clear balances, invoice matching, single approved payment | Guided account setup, existing bank approval, visible exceptions |
| Medium | Several banks, supplier batches, requests to pay, ERP posting | Maker/checker where required, shared exception queue, connector monitoring |
| Large | Multiple entities, higher volumes, treasury snapshots, several ERP instances | Delegation, policy-based approval, segregation of duties, recovery and service targets |

## Delivery Sequence

| Stage | Deliverable | Exit evidence |
|---|---|---|
| 0: Contract review | These eight document families and bilingual guide | Schema suite passes; banking and ERP stakeholders review business rules |
| 1: Bank visibility | One contracted bank feed and one ERP adapter | Complete statements, correct balances, durable entry IDs, outage recovery |
| 2: Reconciliation | Invoice/retention matching and ERP write-back | Partial payments and exceptions resolved; replay creates no duplicate postings |
| 3: Outbound payments | One approved payment rail, then batches | Approval binding, timeout investigation and partial-batch tests pass in bank sandbox |
| 4: Collections | One provider-backed request-to-pay flow | Payer authorization, invoice correlation and late/duplicate receipts verified |
| 5: Enterprise breadth | More banks/countries/entities, cash snapshots | Per-connector certification, ownership isolation, load/recovery and freshness evidence |

Prioritize a bank with documented, contracted access and an ERP already used by a
pilot customer. Start with Venezuela and native VES/USD; add each other jurisdiction
through its own bank profile. Do not commit to an unsupported bank list or schedule.

Later specification families: direct-debit instructions and mandates (`pain.008` and
mandate lifecycle), cancellation requests and outcomes (`camt.055`/`camt.029` where
applicable), fees/charges and richer remittance, bank transaction-code taxonomy,
FX quotes/trades, forecasts, intercompany cash management, loans, trade finance and
securities. Each needs its own semantics, requirements and acceptance examples.
Payroll can use generic batch transfers only when the bank profile's purpose,
privacy and payroll requirements are fully supported; this draft is not a payroll standard.

## Evidence Required Before Claiming Compatibility

Validate actual outbound artifacts against the bank's pinned schema/MIG and usage
rules; run accepted and rejected examples in its sandbox or agreed test channel.
Test source-to-FideX-to-source round trips for the subset claimed as lossless, and
document all losses for the rest. Run F01-F14 from the finance profile. Record bank,
adapter build, mapping version, test date and evidence. Claim only that tested scope.

Tesote's positioning motivates product outcomes. ISO 20022, SWIFT, GS1 and UNECE
provide semantic references. Neither establishes that this draft is compliant,
connected, licensed to use a network, or ready to move production funds.

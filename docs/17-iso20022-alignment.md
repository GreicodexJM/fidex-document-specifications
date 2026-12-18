# 17 — ISO 20022 Alignment for Corporate-to-Bank Treasury

Status: **Draft, Unreleased**. Written on 2026-12-16. Finance profile 1.0 draft;
repository release remains v1.8.0. [Español](es/17-alineacion-iso20022.md) ·
[Finance contract](14-finance-profile.md) · [Standards and connectors](15-finance-interoperability.md).

## Purpose and Boundaries

Chapter 15 maps the finance documents to ISO 20022 at the level of concepts. That is
not enough for a bank: a bank's corporate channel expects specific elements, lengths
and codes, and the first version of the finance schemas had no place for several of
them. This chapter closes that gap for the messages a corporate treasury exchanges
with its bank:

1. the finance schemas gained **optional** fields that carry the ISO 20022 elements a
   bank channel normally requires or returns;
2. every such field is mapped to an exact element path of a **pinned message version**;
3. rules I01–I15 state when a FideX document can be converted without inventing or
   dropping data.

A bank can use this in two ways, with the same mapping:

- **Adapter in front of the bank channel.** The bank keeps its ISO 20022 file or
  host-to-host channel. An authorized FideX endpoint converts in both directions.
- **Native endpoint.** The bank accepts and emits FideX JSON and maps it internally to
  the ISO 20022 messages of its own payment engine.

What this chapter is not:

- **Not ISO 20022 JSON.** FideX JSON is a separate representation with its own field
  names. It is neither generated from the ISO 20022 repository nor registered with it.
- **Not a certification or a conformance claim.** No message produced from these
  documents has been validated against an XSD, a bank's implementation guide or a
  bank's test channel. Section "Evidence required" in
  [chapter 15](15-finance-interoperability.md#evidence-required-before-claiming-compatibility)
  still applies in full.
- **Not a translator.** This repository contains schemas, examples and mapping
  tables. It contains no code that writes or reads ISO 20022 XML.
- **Not a replacement for a bank's implementation guide.** ISO 20022 leaves most
  elements optional; each bank narrows them. Where this chapter and a bank's guide
  disagree, the guide decides.

All additions are optional. Every document that was valid before this chapter is
still valid, and a domestic integration that needs none of this can ignore it.

## 17.1 Pinned Versions

| FideX document | ISO 20022 message | Version mapped here | Latest in the catalogue (2026-12-16) |
|---|---|---|---|
| `FIDEX_PAYMENT_INSTRUCTION_JSON` | CustomerCreditTransferInitiation | `pain.001.001.09` | `pain.001.001.13` |
| `FIDEX_PAYMENT_STATUS_JSON` | CustomerPaymentStatusReport | `pain.002.001.10` | `pain.002.001.15` |
| `FIDEX_ACCOUNT_REPORT_JSON`, `STATEMENT` | BankToCustomerStatement | `camt.053.001.08` | `camt.053.001.14` |
| `FIDEX_ACCOUNT_REPORT_JSON`, `INTRADAY` | BankToCustomerAccountReport | `camt.052.001.08` | `camt.052.001.14` |
| `FIDEX_ACCOUNT_REPORT_JSON`, `NOTIFICATION` | BankToCustomerDebitCreditNotification | `camt.054.001.08` | `camt.054.001.14` |

Why the 2019 versions and not the latest: the Common Global Implementation Market
Practice group (CGI-MP), which harmonises corporate-to-bank usage, maintains its
country rules against the "ISO 2019 version" (its document centre lists an August 2026
update of them), and these are the versions banks most commonly publish for corporate
channels. That a given bank uses them is **not** assumed: a connector MUST pin the
version its bank publishes and re-check every path of this chapter against it.

Verification record for this chapter:

| Source | What was read | Date |
|---|---|---|
| ISO 20022 message archive, XSD of each version in the "Version mapped here" column | Element names, order, cardinality, lengths, patterns, internal code lists | 2026-12-16 |
| ISO 20022 message catalogue | Latest version identifiers | 2026-12-16 |
| ISO 20022 external code sets, publication "December 2026 (v1)", file `3Q2026_externalcodesets_v1.xsd` | Presence of every external code cited in this chapter and used in the examples; definition of the status, balance, purpose and service-level codes it describes | 2026-12-16 |
| ISO 20022 Bank Transaction Code combinations, dated 30 November 2025 | The domain/family/sub-family combinations cited here | 2026-12-16 |

Not read: the Message Definition Reports (which hold the cross-element rules), any
CGI-MP usage guideline, and any bank's implementation guide. Statements that depend on
them are marked as such.

## 17.2 What Changed in the Schemas

| Schema | Added (all optional) |
|---|---|
| [`_common/finance`](../schemas/_common/finance.schema.json) | Types `max35Text`, `uetr`, `lei`, `bic`, `externalCode`, `codeOrProprietary`, `localInstrument`, `postalAddress`, `organisationIdentifier`, `agent`, `reportedParty`, `paymentType`, `chargeBearer`, `creditorReference`, `structuredRemittance`, `bankTransactionCode`, `transactionReferences`, `charge`, `statusReason`, `entryTransaction` |
| `party` | `lei`, `bic`, `postal_address`, `country_of_residence`, `other_identifiers[]` |
| `institution` | `name`, `lei`, `clearing_system_code`, `clearing_system_proprietary`, `postal_address`; `bic` now follows ISO 9362:2014 |
| `accountIdentification` | `scheme_code`, `issuer` (not allowed with `IBAN`) |
| `account` | `type`, `name` |
| `balance` | `iso_type`, `reported_date`; new `type` value `OTHER` |
| [`payment-instruction`](../schemas/payment-instruction/fidex-payment-instruction.schema.json) | Instruction: `initiating_party`, `payment_information_id`, `batch_booking`, `payment_type`, `charge_bearer`, `ultimate_debtor`. Payment: `instruction_id`, `uetr`, `payment_type`, `charge_bearer`, `ultimate_creditor`, `intermediary_agent`, `purpose_code`, `remittance_structured[]` |
| [`payment-status`](../schemas/payment-status/fidex-payment-status.schema.json) | Report: `original_message_name_id`, `iso_group_status`. Event: `iso_status`, `iso_status_reasons[]`, `original_payment_information_id`, `original_instruction_id`, `original_end_to_end_id`, `original_uetr`, `accepted_at`, `clearing_system_reference`, `charges[]` |
| [`account-report`](../schemas/account-report/fidex-account-report.schema.json) | Report: `sequence`. Entry: `entry_reference`, `booked_at`, `bank_transaction_code`, `charges[]`, `batch`, `transactions[]` |

The only change to an existing constraint is the BIC pattern, which now also accepts
digits in the first four characters, as ISO 9362:2014 and the `BICFIDec2014Identifier`
type do. Every BIC that was valid before is still valid.

`bank-account`, `cash-position`, `collection-request`, `remittance-advice` and
`reconciliation` have no schema change of their own. `bank-account` benefits from the
new `account`, `institution` and `party` fields.

## 17.3 Common Types

| FideX type | ISO 20022 type | Constraint checked by the schema |
|---|---|---|
| `max35Text` | `Max35Text` | 1 to 35 characters |
| `uetr` | `UUIDv4Identifier` | Lowercase UUID version 4 |
| `lei` | `LEIIdentifier` | 18 alphanumerics and 2 digits; check digits are not verified |
| `bic` | `BICFIDec2014Identifier`, `AnyBICDec2014Identifier` | 8 or 11 characters, ISO 9362:2014 layout |
| `externalCode` | Any `External…1Code` of 1 to 4 characters | Uppercase alphanumeric, 1 to 4 characters; the value itself is **not** checked |
| `codeOrProprietary` | `Cd` / `Prtry` choice | Exactly one of `code` or `proprietary` |
| `localInstrument` | `LocalInstrument2Choice` | `code` up to 35 characters, or `proprietary` |
| `postalAddress` | `PostalAddress24` | Field lengths; at most 7 `address_lines` of 70 characters |
| `organisationIdentifier` | `GenericOrganisationIdentification1` | `id` up to 35; one scheme at most |
| `agent` | `FinancialInstitutionIdentification18` | A clearing system requires `member_id` |
| `paymentType` | `PaymentTypeInformation26` | `instruction_priority` is `HIGH` or `NORM` |
| `chargeBearer` | `ChargeBearerType1Code` | `DEBT`, `CRED`, `SHAR`, `SLEV` |
| `creditorReference` | `CreditorReferenceInformation2` | With `type_code` `SCOR` and `issuer` `ISO`, the reference has the ISO 11649 `RF` layout |
| `structuredRemittance` | `StructuredRemittanceInformation16` | Document type from `DocumentType6Code`, or proprietary |
| `bankTransactionCode` | `BankTransactionCodeStructure4` | Domain, family and sub-family travel together |
| `transactionReferences` | `TransactionReferences6` | Each reference up to 35 characters |
| `charge` | `ChargesRecord3` | Amount required |
| `statusReason` | `StatusReasonInformation12`, `PaymentReturnReason5` | `code` or `proprietary`, not both |
| `money` (existing) | `ActiveOrHistoricCurrencyAndAmount` | See rule I03: FideX allows more decimals than ISO 20022 |

Two party shapes exist on purpose. `party` is a record of the tenant's master data and
requires `party_id`. `reportedParty` and `agent` describe a counterparty exactly as a
bank message reports it, where no master record may exist; `party_id` is filled only
when the adapter resolved it.

## 17.4 Payment Instruction ↔ `pain.001.001.09`

Paths are relative to `Document/CstmrCdtTrfInitn`. One FideX instruction becomes one
message with one `PmtInf` block, because a FideX instruction has one debtor account
and one execution date.

### Group header and payment information

| FideX field | Element | Notes |
|---|---|---|
| `document_info.document_number` | `GrpHdr/MsgId` | `Max35Text`; rule I01 |
| `document_info.created_at` | `GrpHdr/CreDtTm` | |
| — (derived) | `GrpHdr/NbOfTxs` | Number of `payments[]`; required by the XSD |
| — (derived) | `GrpHdr/CtrlSum`, `PmtInf/CtrlSum` | Decimal sum of `payments[].amount.value`; optional in the XSD |
| `initiating_party` | `GrpHdr/InitgPty` | Required by the XSD. When absent, the adapter uses the registry record of the authenticated tenant |
| `payment_information_id` | `PmtInf/PmtInfId` | Falls back to `document_number` |
| — (constant) | `PmtInf/PmtMtd` | `TRF`. Cheques (`CHK`) are not covered |
| `batch_booking` | `PmtInf/BtchBookg` | |
| `payment_type` | `PmtInf/PmtTpInf` | See below |
| `requested_execution_date` | `PmtInf/ReqdExctnDt/Dt` | The `DtTm` branch is not used |
| `debtor_account_id` → registry | `PmtInf/Dbtr`, `DbtrAcct`, `DbtrAgt` | All three required by the XSD; resolved from the `bank-account` record. Rule I06 |
| `ultimate_debtor` | `PmtInf/UltmtDbtr` | Payments on behalf of another group entity |
| `charge_bearer` | `PmtInf/ChrgBr` | |
| `idempotency_key`, `authorization_reference` | — | FideX controls. They never leave the adapter |

### Each payment (`PmtInf/CdtTrfTxInf`)

| FideX field | Element | Notes |
|---|---|---|
| `instruction_id` | `PmtId/InstrId` | Falls back to `payment_id` |
| `end_to_end_id` | `PmtId/EndToEndId` | Required by the XSD and by FideX |
| `uetr` | `PmtId/UETR` | |
| `payment_type` | `PmtTpInf` | Not allowed when set on the instruction; rule I05 |
| `amount` | `Amt/InstdAmt` and its `Ccy` attribute | Rule I03. `EqvtAmt` is not covered |
| `charge_bearer` | `ChrgBr` | Not allowed when set on the instruction; rule I05 |
| `intermediary_agent` | `IntrmyAgt1/FinInstnId` | `IntrmyAgt2` and `IntrmyAgt3` are not covered |
| `destination.institution` | `CdtrAgt/FinInstnId` | `bic` → `BICFI`; `clearing_system_code` or `clearing_system_proprietary` + `national_bank_code` → `ClrSysMmbId`; `name` → `Nm`; `lei` → `LEI` |
| `creditor` | `Cdtr` | `details.name` → `Nm`; `postal_address` → `PstlAdr`; `lei`, `bic`, `other_identifiers[]`, `tax_identifiers[]` → `Id/OrgId` |
| `destination.account` | `CdtrAcct/Id` | `IBAN` → `IBAN`; other schemes → `Othr/Id` (34 characters at most) with `scheme_code` → `Othr/SchmeNm/Cd` and `issuer` → `Othr/Issr` |
| `ultimate_creditor` | `UltmtCdtr` | |
| `purpose_code` | `Purp/Cd` | |
| `purpose` | `Purp/Prtry` | 35 characters at most on an ISO 20022 channel |
| `remittance` | `RmtInf/Ustrd` | One occurrence of 140 characters |
| `remittance_structured[]` | `RmtInf/Strd` | See below |
| `destination.beneficiary_id` | — | Resolved by the adapter to `Cdtr`, `CdtrAcct` and `CdtrAgt` from the beneficiary master |
| `destination.mobile_payment` | — | Outside the mappable subset; rule I07 |

### Nested types

| FideX | Element |
|---|---|
| `payment_type.instruction_priority` | `PmtTpInf/InstrPrty` |
| `payment_type.service_level` | `PmtTpInf/SvcLvl/Cd` or `Prtry` (the XSD allows several; FideX carries one) |
| `payment_type.local_instrument` | `PmtTpInf/LclInstrm/Cd` or `Prtry` |
| `payment_type.category_purpose` | `PmtTpInf/CtgyPurp/Cd` or `Prtry` |
| `party.lei` | `Id/OrgId/LEI` |
| `party.bic` | `Id/OrgId/AnyBIC` |
| `party.other_identifiers[]` | `Id/OrgId/Othr` (`Id`, `SchmeNm/Cd` or `Prtry`, `Issr`) |
| `party.tax_identifiers[]` | `Id/OrgId/Othr` with `SchmeNm/Cd` `TXID`; how `country` and `scheme` fill `Issr` is a bank-profile rule |
| `party.details.rif` | `Id/OrgId/Othr` with `SchmeNm/Cd` `TXID` |
| `party.details.gln` | `Id/OrgId/Othr` with `SchmeNm/Cd` `GS1G` |
| `party.country_of_residence` | `CtryOfRes` |
| `postal_address.*` | `PstlAdr/Dept`, `SubDept`, `StrtNm`, `BldgNb`, `BldgNm`, `Flr`, `PstBx`, `Room`, `PstCd`, `TwnNm`, `TwnLctnNm`, `DstrctNm`, `CtrySubDvsn`, `Ctry`, `AdrLine` |
| `remittance_structured[].referred_documents[]` | `Strd/RfrdDocInf`: `Tp/CdOrPrtry/Cd` or `Prtry`, `Tp/Issr`, `Nb`, `RltdDt` |
| `remittance_structured[].amounts` | `Strd/RfrdDocAmt`: `DuePyblAmt`, `CdtNoteAmt`, `RmtdAmt` |
| `remittance_structured[].creditor_reference` | `Strd/CdtrRefInf`: `Tp/CdOrPrtry/Cd`, `Tp/Issr`, `Ref` |
| `remittance_structured[].additional_information[]` | `Strd/AddtlRmtInf` (3 at most) |

FideX commercial document types map to `DocumentType6Code` as `INVOICE` → `CINV`,
`CREDIT_NOTE` → `CREN`, `DEBIT_NOTE` → `DEBN`. A withholding voucher has no code in
that list and travels as `type_proprietary`. The full allocation of a payment still
belongs in `FIDEX_REMITTANCE_ADVICE_JSON`; structured remittance inside the payment
is what reaches the creditor through the banking chain.

Example: [supplier batch](../examples/payment-instruction/05-iso20022-supplier-batch.json),
[intercompany funding](../examples/payment-instruction/06-iso20022-treasury-intercompany.json).

## 17.5 Payment Status ↔ `pain.002.001.10`

Paths are relative to `Document/CstmrPmtStsRpt`.

| FideX field | Element | Notes |
|---|---|---|
| `source.message_id` | `GrpHdr/MsgId` | |
| `source.format_version` | — | `pain.002.001.10`, the exact version received |
| `original_document_number` | `OrgnlGrpInfAndSts/OrgnlMsgId` | |
| `original_message_name_id` | `OrgnlGrpInfAndSts/OrgnlMsgNmId` | For example `pain.001.001.09` |
| `iso_group_status` | `OrgnlGrpInfAndSts/GrpSts` | Rule I08: never copied to payments |
| `events[].original_payment_information_id` | `OrgnlPmtInfAndSts/OrgnlPmtInfId` | |
| `events[].original_instruction_id` | `TxInfAndSts/OrgnlInstrId` | |
| `events[].original_end_to_end_id` | `TxInfAndSts/OrgnlEndToEndId` | |
| `events[].original_uetr` | `TxInfAndSts/OrgnlUETR` | |
| `events[].iso_status` | `TxInfAndSts/TxSts` | Verbatim |
| `events[].iso_status_reasons[]` | `TxInfAndSts/StsRsnInf`: `Rsn/Cd` or `Prtry`, `AddtlInf` | Verbatim |
| `events[].accepted_at` | `TxInfAndSts/AccptncDtTm` | |
| `events[].bank_reference` | `TxInfAndSts/AcctSvcrRef` | |
| `events[].clearing_system_reference` | `TxInfAndSts/ClrSysRef` | |
| `events[].charges[]` | `TxInfAndSts/ChrgsInf` | In this version the element carries only `Amt` and `Agt`; `direction`, `included`, `type` and `bearer` stay empty |
| `events[].payment_id` | — | Resolved by the adapter from the original identifiers |
| `events[].status` | — | Normalised by the connector profile; table below |
| `events[].reason` | — | FideX reason; `code` may repeat the first ISO reason code |

`PmtInfSts`, `NbOfTxsPerSts`, `OrgnlTxRef` and `TrckrData` have no FideX field.

### Default interpretation of `TxSts`

`iso_status` always keeps the code the bank sent. `status` is the FideX normalisation.
The table is a **default**: a bank's service description decides what each code proves,
and a connector profile MUST confirm or override every row it relies on.

| `iso_status` | Meaning in the code set | Default FideX `status` |
|---|---|---|
| `RCVD` | Received by the bank | `SUBMITTED` |
| `ACTC` | Technical validation passed | `ACCEPTED` |
| `ACCP` | Customer profile check passed | `ACCEPTED` |
| `ACWC` | Accepted, but the bank will change something, such as the date | `ACCEPTED`; inspect the reasons |
| `ACFC` | Funds check positive | `ACCEPTED` |
| `PATC` | Some of several required authorisations are done | `PENDING_APPROVAL` |
| `ACFW` | Funds checked, confirmation by the initiating party outstanding | `PENDING_APPROVAL` |
| `ACSP` | Accepted for execution, settlement in process | `PROCESSING` |
| `ACPD` | Released by the debtor agent and accepted by the clearing | `PROCESSING` |
| `ACWP` | Accepted without posting to the creditor's account | `PROCESSING` |
| `PDNG` | Pending; further checks will follow | `PROCESSING` |
| `ACSC` | Settlement completed on the **debtor's** account | `PROCESSING`; `SETTLED` only if the connector profile declares debit-side completion as its settlement evidence |
| `ACCC` | Settlement completed on the **creditor's** account | `SETTLED` |
| `RJCT` | Rejected | `REJECTED` |
| `CANC` | Cancelled | `CANCELLED` |
| `BLCK` | Blocked: neither posted nor returned | `UNKNOWN`; investigate |
| `PRES`, `CPUC`, `ACIS`, `RCVC`, `RVNA`, `RVNM`, `RVMC`, `RVNC`, `RVCM` | Request-to-pay, cash pick-up, cheque and verification-of-payee codes | No default |

`PART` exists only in the group status set. Its definition is that some transactions
were accepted and others have not reached an accepted status. It carries no
information about any single payment.

Example: [status with ISO codes](../examples/payment-status/05-iso20022-status-codes.json).

## 17.6 Account Report ↔ `camt.052`, `camt.053`, `camt.054` (`.001.08`)

The three messages share their entry structure. Paths are relative to
`BkToCstmrStmt/Stmt` (`camt.053`), `BkToCstmrAcctRpt/Rpt` (`camt.052`) or
`BkToCstmrDbtCdtNtfctn/Ntfctn` (`camt.054`). One FideX account report holds one such
block; a message with several blocks becomes several documents.

### Report level

| FideX field | Element | Notes |
|---|---|---|
| `source.message_id` | `GrpHdr/MsgId` | |
| `report_id` | `Id` | |
| `page.number`, `page.last` | `StmtPgntn/PgNb`, `LastPgInd` (`RptPgntn`, `NtfctnPgntn`) | |
| `sequence.electronic` | `ElctrncSeqNb` | A gap reveals a missing statement |
| `sequence.legal` | `LglSeqNb` | |
| `period.from`, `period.to` | `FrToDt/FrDtTm`, `ToDtTm` | |
| `account_id` → registry | `Acct` | Resolved through the `bank-account` record |
| `balances[]` | `Bal` | Required in `camt.053`, optional in `camt.052`, absent in `camt.054` |
| `balances[].iso_type` | `Bal/Tp/CdOrPrtry/Cd` or `Prtry` | Verbatim |
| `balances[].amount`, `direction` | `Bal/Amt`, `Bal/CdtDbtInd` | `CRDT` ↔ `CREDIT`, `DBIT` ↔ `DEBIT` |
| `balances[].reported_date`, `as_of` | `Bal/Dt/Dt` or `Bal/Dt/DtTm` | Rule I10 |

`TxsSummry`, `Intrst`, `RltdAcct`, `RptgSrc`, `CpyDplctInd`, `Bal/CdtLine` and
`Bal/Avlbty` have no FideX field.

### Balance types

| `iso_type.code` | Name in the code set | FideX `type` |
|---|---|---|
| `OPBD` | Opening booked | `OPENING_BOOKED` |
| `CLBD` | Closing booked | `CLOSING_BOOKED` |
| `ITBD` | Interim booked | `INTERIM_BOOKED` |
| `CLAV` | Closing available | `AVAILABLE` |
| `ITAV` | Interim available | `AVAILABLE` |
| `PRCD` | Previously closed booked | `OTHER`; `OPENING_BOOKED` only if the bank profile states that it is the opening balance of the statement |
| `OPAV`, `FWAV`, `XPCD`, `INFO` | Opening available, forward available, expected, information | `OTHER` |

### Entry level (`Ntry`)

| FideX field | Element | Notes |
|---|---|---|
| `entry_reference` | `NtryRef` | |
| `amount`, `direction` | `Amt`, `CdtDbtInd` | |
| `is_reversal` | `RvslInd` | |
| `status` | `Sts/Cd` | `BOOK` ↔ `BOOKED`, `PDNG` ↔ `PENDING`; rule I11 for `INFO` and `FUTR` |
| `booking_date`, `booked_at` | `BookgDt/Dt` or `BookgDt/DtTm` | With `DtTm`, `booked_at` keeps the instant and `booking_date` its date |
| `value_date` | `ValDt/Dt` | |
| `bank_reference` | `AcctSvcrRef` | |
| `bank_transaction_code` | `BkTxCd`: `Domn/Cd`, `Domn/Fmly/Cd`, `Domn/Fmly/SubFmlyCd`, `Prtry/Cd`, `Prtry/Issr` | Required by the XSD; rule I12 |
| `charges[]` | `Chrgs/Rcrd`: `Amt`, `CdtDbtInd`, `ChrgInclInd`, `Tp`, `Br` | |
| `batch` | `NtryDtls/Btch`: `MsgId`, `PmtInfId`, `NbOfTxs`, `TtlAmt` | |
| `transactions[]` | `NtryDtls/TxDtls` | Table below; rule I09 |
| `description` | `AddtlNtryInf` | |
| `entry_id` | — | Stable identity assigned under the connector profile |
| `end_to_end_id`, `counterparty` | — | Convenience copies for an entry with a single transaction |

### Transaction details (`NtryDtls/TxDtls`)

| FideX field | Element |
|---|---|
| `references.*` | `Refs`: `MsgId`, `AcctSvcrRef`, `PmtInfId`, `InstrId`, `EndToEndId`, `UETR`, `TxId`, `MndtId`, `ChqNb`, `ClrSysRef` |
| `amount`, `direction` | `Amt`, `CdtDbtInd` |
| `instructed_amount` | `AmtDtls/InstdAmt/Amt` |
| `bank_transaction_code` | `BkTxCd` |
| `charges[]` | `Chrgs/Rcrd` |
| `counterparty`, `counterparty_account` | `RltdPties`: `Cdtr` and `CdtrAcct` for a debit entry, `Dbtr` and `DbtrAcct` for a credit entry |
| `ultimate_counterparty` | `RltdPties/UltmtCdtr` or `UltmtDbtr` |
| `counterparty_agent` | `RltdAgts/CdtrAgt` or `DbtrAgt` |
| `purpose` | `Purp/Cd` or `Prtry` |
| `remittance_unstructured[]` | `RmtInf/Ustrd` |
| `remittance_structured[]` | `RmtInf/Strd` |
| `return_reason` | `RtrInf/Rsn/Cd` or `Prtry`, `RtrInf/AddtlInf` |
| `additional_information` | `AddtlTxInf` |

The currency exchange of `AmtDtls` (`CcyXchg`), `Intrst`, `Tax`, `RltdDts`, card,
cash-deposit and securities elements have no FideX field.

Example: [statement with entry details](../examples/account-report/04-iso20022-statement-entry-details.json).

## 17.7 Code Sets

ISO 20022 keeps most business codes outside the message schemas and republishes them
every quarter. FideX therefore checks only the **shape** of an external code
(`externalCode`), never its value. Rule I04 says who checks the value.

| FideX field | External code set | Codes used in this chapter |
|---|---|---|
| `payment_type.service_level.code` | `ExternalServiceLevel1Code` | `NURG` non-urgent (typically low-value clearing), `URGP` urgent (typically real-time gross settlement) |
| `payment_type.category_purpose.code` | `ExternalCategoryPurpose1Code` | `SUPP`, `SALA`, `TAXS`, `INTC` intra-company, `TREA` treasury |
| `payment_type.local_instrument.code` | `ExternalLocalInstrument1Code` | `INST` |
| `purpose_code`, `transactions[].purpose.code` | `ExternalPurpose1Code` | `SUPP`, `INTC`, `TREA` |
| `iso_status` | `ExternalPaymentTransactionStatus1Code` | Section 17.5 |
| `iso_group_status` | `ExternalPaymentGroupStatus1Code` | `PART` |
| `iso_status_reasons[].code` | `ExternalStatusReason1Code` | `AC01` |
| `return_reason.code` | `ExternalReturnReason1Code` | `AC04` |
| `balances[].iso_type.code` | `ExternalBalanceType1Code` | Section 17.6 |
| `bank_transaction_code.*` | `ExternalBankTransactionDomain1Code`, `…Family1Code`, `…SubFamily1Code` | `PMNT`/`ICDT`/`DMCT`, `PMNT`/`RCDT`/`DMCT` |
| `account.type.code` | `ExternalCashAccountType1Code` | `CACC` |
| `accountIdentification.scheme_code` | `ExternalAccountIdentification1Code` | `BBAN` |
| `other_identifiers[].scheme_code` | `ExternalOrganisationIdentification1Code` | `TXID`, `GS1G` |
| `clearing_system_code` | `ExternalClearingSystemIdentification1Code` | `VE` |
| `charges[].type.code` | `ExternalChargeType1Code` | `COMM` |

Internal lists that are part of the XSD are enumerated in the FideX schema:
`ChargeBearerType1Code`, `Priority2Code`, `DocumentType6Code`, `DocumentType3Code`.

## 17.8 Rules

MUST and MUST NOT apply to an adapter that converts between FideX and ISO 20022.
JSON Schema checks I05 and the shape part of I01 and I04; the rest needs code.

| ID | Rule |
|---|---|
| I01 | **Lengths.** A value mapped to a `Max35Text` element (`document_number` → `MsgId`, `payment_id` → `InstrId` when `instruction_id` is absent, `report_id`, references) MUST be 35 characters or fewer, a party name 140 or fewer, an account `Othr/Id` 34 or fewer. A longer value MUST be rejected before submission. It MUST NOT be truncated |
| I02 | **Character set.** A bank channel may accept fewer characters than UTF-8 JSON. The connector profile MUST publish the accepted set and its transliteration table (for example for `ñ` and accented vowels). A value outside the set without a published transliteration MUST be rejected |
| I03 | **Amounts.** The pinned XSDs accept at most 18 digits in total and 5 decimals. FideX `decimal` accepts up to 8 decimals. An amount with more decimals than the currency's minor unit, or more than the XSD accepts, MUST be rejected. It MUST NOT be rounded |
| I04 | **Code values.** The adapter MUST validate every external code against one pinned publication of the external code sets and record which one. Outbound, an unknown code MUST be rejected. Inbound, an unknown code MUST be preserved and flagged, never replaced |
| I05 | **One level.** `payment_type` and `charge_bearer` are set either on the instruction or on its payments, never both. `purpose` and `purpose_code` exclude each other. The schema enforces this. It mirrors mutual-exclusion rules of the message definition, which were not re-read for this draft |
| I06 | **Debtor data.** `Dbtr`, `DbtrAcct` and `DbtrAgt` are resolved from the registered account. If the record lacks what the bank requires (name, account number, agent identifier), the instruction MUST be rejected. A `TOKEN` identification MUST NOT be sent as an account number |
| I07 | **Mobile payment.** `destination.mobile_payment` has no account number, and `CdtrAcct/Id` is required whenever `CdtrAcct` is present. A phone number can travel as an account proxy (`Prxy`, type `MBNO` or `TELE`) only next to an account identifier. A mobile payment is therefore outside the mappable subset unless a bank profile defines its representation |
| I08 | **Status.** `iso_status` and `iso_status_reasons` carry the bank's values verbatim. `status` is set from the connector profile's interpretation. A group or payment-information status MUST NOT create or change the status of any payment |
| I09 | **Entry and transactions.** `transactions[]` details an entry; it is not additional money. A consumer MUST count the entry or its transactions, never both. When all transactions of the entry are present, their amounts add up to the entry amount; a shortfall means details are missing, not that money is |
| I10 | **Balance dates.** When the source gives a balance date without a time, `reported_date` carries it verbatim and `as_of` is set by the connector profile's published convention. The convention MUST be the same for every statement of the account |
| I11 | **Entry status.** `INFO` and `FUTR` entries do not change a booked or pending balance. They MUST NOT be imported as `entries[]`. Their omission is recorded in the connector's field-loss register |
| I12 | **Bank transaction code.** `BkTxCd` is required in every `Ntry`. A FideX report without `bank_transaction_code` cannot be written as a `camt` message. Inbound, the code MUST be preserved exactly, including a proprietary code |
| I13 | **Identifiers are not invented.** The adapter MUST NOT generate an `EndToEndId`, `UETR` or creditor reference on behalf of the originator. A missing required one is a rejection |
| I14 | **Evidence.** The original ISO 20022 message is kept in controlled storage and referenced by `source.message_id`; `source.format_version` records the exact version. A FideX document is a normalised view, never the legal record of the bank message |
| I15 | **Scope of a claim.** A connector may call a document "ISO 20022 mappable" only for the fields of this chapter, the pinned version and the bank profile it tested. Anything in section 17.11 is outside that claim |

## 17.9 Treasury Operations

| Operation | How it is expressed | State |
|---|---|---|
| Supplier payment run | Payment instruction; `category_purpose` `SUPP`; structured remittance | Mapped |
| Payroll | Payment instruction; `category_purpose` `SALA` | Mapped in structure; privacy and payroll rules of the bank profile are not covered |
| Tax payment | Payment instruction; `category_purpose` `TAXS` | Mapped in structure; the `Tax` element is not covered |
| Funding between own or group accounts | Payment instruction; `category_purpose` `INTC` or `TREA` | Mapped |
| Payment on behalf of a group entity | `ultimate_debtor` | Mapped |
| Urgent or non-urgent execution | `payment_type.service_level` `URGP` / `NURG`, `instruction_priority` | Mapped |
| Charge allocation | `charge_bearer` | Mapped |
| Payment tracking | `uetr`, `payment-status` | Mapped; tracker data of the status report is not |
| End-of-day statement | Account report `STATEMENT` | Mapped |
| Intraday position | Account report `INTRADAY` | Mapped |
| Debit and credit advice | Account report `NOTIFICATION` | Mapped |
| Cash position | `cash-position`, derived from account reports | No ISO 20022 message; unchanged |
| Sweeps and zero balancing | Reported by the bank as entries with bank transaction codes such as `CAMT`/`ACCB`/`SWEP` or `ZABA` | Reported only. Setting up or instructing a sweep is not covered |
| Cancellation or recall of a payment | `camt.055` request, `camt.029` answer | Not covered |
| Statement on demand | `camt.060` | Not covered |
| Direct debit and mandates | `pain.008`, mandate messages | Not covered |
| Foreign exchange deal | `fxtr` messages | Not covered |
| Payment in another currency than the account | `EqvtAmt`, `XchgRateInf` | Not covered; the finance profile carries same-currency transfers only |
| Bank fee analysis | `camt.086` | Not covered |
| Account opening, signatories | `acmt` messages | Not covered |
| Request to pay | `collection-request`, conceptually `pain.013` | Not aligned field by field in this chapter |
| Remittance advice | `remittance-advice`, conceptually `remt.001` | Not aligned field by field in this chapter |

## 17.10 Venezuela

What is established:

- The external code set `ExternalClearingSystemIdentification1Code` contains the code
  `VE`, named "VenezuelaClearingSystemID". A Venezuelan bank can therefore be
  identified as `ClrSysMmbId/ClrSysId/Cd` `VE` with a member identifier, without a BIC.
  The examples use it with the four-digit bank code.
- A `VE_ACCOUNT` is not an IBAN. It maps to `Othr/Id` (20 digits fit the 34-character
  limit), and the examples qualify it with `scheme_code` `BBAN`.
- A RIF maps to an organisation identifier with scheme `TXID`.

What is not verified:

- Whether the four-digit bank code is the member identifier that Venezuelan
  institutions expect under code `VE`. The code set gives the code, not the format of
  the member identifier.
- Whether any Venezuelan bank offers an ISO 20022 corporate channel, and with which
  version. No Venezuelan bank's implementation guide was reviewed.
- The state of ISO 20022 in the national payment system. Search results point to a
  Banco Central de Venezuela presentation about modernising the payment system on
  ISO 20022 XML; the documents could not be opened on 2026-12-16, so their date, scope
  and current status are unknown. An interbank migration, if in force, would not by
  itself create a corporate channel.
- How pago móvil, crédito inmediato and débito inmediato are represented, if at all,
  in ISO 20022 by Venezuelan banks. See rule I07.
- The character set that Venezuelan bank channels accept for names with `ñ` and
  accents. See rule I02.

Confirm each point with the bank before building its connector.

## 17.11 Not Covered

Elements of the pinned messages for which FideX has no field. A connector that needs
one of them requires a versioned profile extension; it MUST NOT smuggle the value into
a free-text field.

| Message | Elements |
|---|---|
| `pain.001.001.09` | `Authstn`, `FwdgAgt`, `PoolgAdjstmntDt`, `DbtrAgtAcct`, `InstrForDbtrAgt`, `ChrgsAcct`, `ChrgsAcctAgt`, `Amt/EqvtAmt`, `XchgRateInf`, `ChqInstr`, `IntrmyAgt2`, `IntrmyAgt3`, agent accounts, `InstrForCdtrAgt`, `RgltryRptg`, `Tax`, `RltdRmtInf`, `SplmtryData`, private-person identification (`PrvtId`), `CtctDtls`, `BrnchId`, several `SvcLvl` occurrences, item-level `UltmtDbtr` |
| `pain.002.001.10` | `PmtInfSts` and its reasons, `NbOfTxsPerSts`, `OrgnlTxRef`, `TrckrData`, `StsId`, group-level reasons, `ChrgsInf/Agt` |
| `camt.05x.001.08` | `TxsSummry`, `Intrst`, `RltdAcct`, `RptgSrc`, `CpyDplctInd`, `Bal/CdtLine`, `Bal/Avlbty`, `Ntry/Avlbty`, `AmtDtls/…/CcyXchg`, `TechInptChanl`, `CardTx`, `Tax`, `RltdDts`, securities and cash-deposit elements, entries with status `INFO` or `FUTR` |

Also outside this chapter: the Business Application Header (`head.001`), which some
networks require around a message and which the AS5 envelope does not replace;
message signing and transport of the bank channel; and the messages listed as
"Not covered" in section 17.9.

## 17.12 Examples and Fixtures

| File | Shows |
|---|---|
| [`payment-instruction/05-iso20022-supplier-batch.json`](../examples/payment-instruction/05-iso20022-supplier-batch.json) | Two supplier payments in USD with initiating party, LEI, structured addresses, UETR, shared charges, structured remittance with an ISO 11649 reference, IBAN and non-IBAN accounts, an intermediary agent and payment on behalf of a subsidiary |
| [`payment-instruction/06-iso20022-treasury-intercompany.json`](../examples/payment-instruction/06-iso20022-treasury-intercompany.json) | Urgent intra-company funding in VES between two Venezuelan banks identified by clearing code |
| [`payment-status/05-iso20022-status-codes.json`](../examples/payment-status/05-iso20022-status-codes.json) | A `pain.002.001.10` with group status `PART`: one payment in process, one rejected with reason `AC01` |
| [`account-report/04-iso20022-statement-entry-details.json`](../examples/account-report/04-iso20022-statement-entry-details.json) | A `camt.053.001.08` statement: sequence numbers, balance codes, a batch entry with two transactions, a fee with a proprietary code and an incoming transfer with structured remittance |
| [`bank-account/03-iso20022-account-attributes.json`](../examples/bank-account/03-iso20022-account-attributes.json) | Account type, account name, clearing code and owner identifiers |

All parties, accounts, identifiers and amounts are synthetic. The LEI and BIC values
have the right shape and are not registered. Thirteen rejection fixtures cover the new
constraints; see [`examples/_invalid/README.md`](../examples/_invalid/README.md).

## 17.13 Open Points

- No ISO 20022 XML has been produced from these documents or validated against an XSD.
- No bank or treasury team has reviewed this chapter.
- The Message Definition Reports were not read; cross-element rules beyond I05 may
  exist and constrain combinations this chapter allows.
- The newer versions (section 17.1) were not compared with the pinned ones.
- Rules I01–I15 are documented only. Their validator belongs with the connector.
- The FideX AS5 protocol registry does not list the `FIDEX_*_JSON` finance types yet.

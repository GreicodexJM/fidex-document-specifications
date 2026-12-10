# Negative Test Examples (`examples/_invalid/`)

These examples are **intentionally invalid**. Each one is designed to trigger a specific schema validation rule. They are used by `make validate-negative` to confirm that the schemas correctly **reject** malformed payloads.

## Test Matrix

| File | Schema Tested | Rule Violated | Expected Error |
|---|---|---|---|
| `invoice/01-credit-note-no-related.json` | `gs1-invoice.schema.json` | `if/then` enforcement | CREDIT_NOTE without `related_documents` → must fail |
| `invoice/02-empty-document-number.json` | `gs1-invoice.schema.json` | `minLength: 1` | `document_number: ""` violates minimum length → must fail |
| `order/01-order-confirmed-no-quote.json` | `gs1-order.schema.json` | `if/then` enforcement | ORDER_CONFIRMED without `related_order`/`related_quote` → must fail |
| `retention/01-bad-period-format.json` | `gs1-retention.schema.json` | `retention_period` pattern | `"2026-3"` does not match `^[0-9]{4}-(0[1-9]|1[0-2])$` → must fail |
| `customer-master/01-missing-tax-id.json` | `gs1-customer-master.schema.json` | `required` field | `tax_id` removed from `customer_details` → must fail |
| `catalog/01-invalid-sync-type.json` | `gs1-catalog.schema.json` | `enum` violation | `catalog_type: "BOGUS_SYNC"` not in allowed enum values → must fail |
| `despatch-advice/01-bad-sscc.json` | `gs1-despatch-advice.schema.json` | `pattern` violation | SSCC `"1234567890"` (10 digits) does not match `^[0-9]{18}$` → must fail |
| `jmdn/01-fiscal-no-merkle.json` | `gs1-jmdn.schema.json` | `if/then/else` enforcement | `FISCAL_CLEARED` without `merkle_proof` violates else-branch → must fail |

## Packages, Foreign Trade and Customs Rejection Matrix (Unreleased)

| File | Rule violated |
|---|---|
| `despatch-advice/02-package-without-identifier.json` | A package needs an SSCC or a package number |
| `despatch-advice/03-unknown-incoterm.json` | Incoterm code must be a known rule |
| `despatch-advice/04-tariff-code-with-separator.json` | `hs_code` is six digits without separators |
| `customs-declaration/01-no-order-reference.json` | References must include a purchase or consignment order |
| `customs-declaration/02-ready-without-transport-document.json` | READY_FOR_FILING requires the transport document |
| `customs-declaration/03-line-without-tariff-code.json` | Every line needs a tariff code |
| `customs-declaration/04-no-invoice-reference.json` | References must include the commercial invoice |
| `customs-clearance/01-released-without-payment.json` | RELEASED requires the payment |
| `customs-clearance/02-numeric-money.json` | Money value must be a decimal string |
| `customs-clearance/03-no-source-evidence.json` | The provenance of the figures is mandatory |
| `customs-clearance/04-released-without-release-date.json` | RELEASED requires `released_at` |

## Finance Profile Rejection Matrix (Unreleased)

The finance fixtures test structural rules. Cross-document arithmetic, authority,
idempotency and bank evidence require the behavioral acceptance cases F01-F14 in
`docs/14-finance-profile.md`; they are not JSON Schema tests.

| File | Rule violated |
|---|---|
| `bank-account/01-invalid-ve-account.json` | VE_ACCOUNT must contain 20 digits |
| `bank-account/02-credentials-not-allowed.json` | Account object rejects a password field |
| `account-report/01-statement-without-closing.json` | Statement requires a closing booked balance |
| `account-report/02-booked-without-booking-date.json` | BOOKED entry requires booking_date |
| `account-report/03-negative-amount.json` | Money magnitude must be unsigned |
| `account-report/04-pending-in-statement.json` | Statement cannot contain pending entries |
| `account-report/05-standard-without-version.json` | Standards provenance requires exact format_version |
| `payment-instruction/01-numeric-money.json` | Money value must be a decimal string |
| `payment-instruction/02-zero-payment.json` | Payment amount must be positive |
| `payment-instruction/03-no-idempotency-key.json` | Instruction requires idempotency_key |
| `payment-instruction/04-mobile-without-destination.json` | Mobile payment requires explicit mobile destination |
| `payment-instruction/05-empty-batch.json` | Batch requires at least one payment |
| `payment-instruction/06-ambiguous-destination.json` | Destination must select exactly one addressing mode |
| `payment-instruction/07-wrong-routing-type.json` | Envelope type must match the selected domain schema |
| `payment-instruction/08-unknown-nested-field.json` | Payment item rejects undeclared nested fields |
| `payment-status/01-settled-without-bank-reference.json` | SETTLED requires bank reference |
| `payment-status/02-rejection-without-reason.json` | REJECTED requires a reason |
| `payment-status/03-return-without-original.json` | RETURNED requires original bank reference |
| `payment-status/04-rejected-with-settlement.json` | Non-SETTLED event cannot assert settled_amount |
| `collection-request/01-no-document-reference.json` | Collection requires business document references |
| `collection-request/02-insecure-payment-url.json` | Payment URL must use HTTPS |
| `remittance-advice/01-fx-without-source-amount.json` | Exchange rate requires document_amount |
| `remittance-advice/02-empty-allocations.json` | Remittance requires allocations |
| `reconciliation/01-matched-with-residual.json` | MATCHED requires zero residual |
| `reconciliation/02-posted-without-erp-reference.json` | POSTED requires ERP posting reference |
| `reconciliation/03-unmatched-with-allocations.json` | UNMATCHED cannot contain actual allocations |
| `cash-position/01-no-positions.json` | Cash position requires at least one account |
| `cash-position/02-opening-is-not-current.json` | Cash position excludes historical opening balances |

## Running

```bash
make validate-negative
```

Current suite: 37 rejection fixtures (9 supply-chain and 28 finance). Before each
domain, the runner compiles the schema; before each rejection check, it parses JSON.
Infrastructure or syntax errors fail the suite rather than count as intended rejections.

Example output excerpt:
```
→ Running negative validation tests...
✅  examples/_invalid/invoice/01-credit-note-no-related.json correctly rejected by schema
✅  examples/_invalid/invoice/02-empty-document-number.json correctly rejected by schema
✅  examples/_invalid/order/01-order-confirmed-no-quote.json correctly rejected by schema
✅  examples/_invalid/retention/01-bad-period-format.json correctly rejected by schema
✅  examples/_invalid/customer-master/01-missing-tax-id.json correctly rejected by schema
✅  examples/_invalid/catalog/01-invalid-sync-type.json correctly rejected by schema
✅  examples/_invalid/despatch-advice/01-bad-sscc.json correctly rejected by schema
✅  examples/_invalid/jmdn/01-fiscal-no-merkle.json correctly rejected by schema

✅  All negative examples correctly rejected by schemas.
```

## Adding New Negative Tests

1. Create a file under `examples/_invalid/{domain}/`
2. The `{domain}` must match an existing schema directory:
   existing supply-chain domains or a finance domain from `FINANCE_DOMAINS` in the Makefile
3. Document the violated rule in this README's test matrix above
4. Run `make validate-negative` to confirm the example fails as expected
5. Run `make validate-all` to confirm all positive examples still pass

## Domain Coverage

| Domain | Positive Examples | Negative Fixtures | Coverage |
|---|---|---|---|
| `customer-master` | 1 | 1 | required field |
| `catalog` | 2 | 1 | enum violation |
| `order` | 4 | 2 | if/then and product identity |
| `despatch-advice` | 1 | 1 | pattern (SSCC) |
| `invoice` | 4 | 2 | if/then + minLength |
| `retention` | 2 | 1 | pattern (period) |
| `jmdn` | 2 | 1 | if/then/else |
| `bank-account` | 2 | 2 | account syntax and closed account object |
| `account-report` | 3 | 5 | balances, booking, amount, report type and source version |
| `payment-instruction` | 4 | 8 | exact money, idempotency presence, destinations, batches and closed objects |
| `payment-status` | 4 | 4 | settlement, rejection and return evidence fields |
| `collection-request` | 1 | 2 | document references and HTTPS |
| `remittance-advice` | 2 | 2 | allocations and paired FX fields |
| `reconciliation` | 2 | 3 | residual, posting reference and match state |
| `cash-position` | 2 | 2 | nonempty positions and current balance types |

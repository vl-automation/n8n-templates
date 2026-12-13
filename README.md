# Deterministic n8n Finance & Operations Validation Templates

Four self-contained, read-only n8n workflow templates built for accounts payable, procurement, and Web3/DAO treasury teams. Each template runs offline with zero external APIs or credentials, uses exact integer or `BigInt` math (zero floating-point drift), and follows official n8n Creators sticky-note standards.

## Templates

| # | Workflow JSON | What it checks | Configurable parameters (`Set` node) | Synthetic test result |
|---|---|---|---|---|
| 1 | [3way_match_validator_workflow.json](./3way_match_validator_workflow.json) | Supplier invoices vs purchase orders and split goods receipts (`PRICE_VARIANCE`, `OVER_BILLED`, `MISSING_GRN`, `DUPLICATE_INVOICE`, `UNKNOWN_PO`, `UNKNOWN_SKU`) | Integer cents & posting order inside Code node | 6 invoice lines · 1 matched · 5 to review · **6 exceptions** |
| 2 | [crypto_payout_reconciler_workflow.json](./crypto_payout_reconciler_workflow.json) | Approved payout register vs wallet/Safe transfers with lowercase EVM normalization and 8-decimal `BigInt` math (`AMOUNT_MISMATCH`, `MISSING_PAYOUT`, `FAILED_TRANSFER`, `DUPLICATE_TRANSFER`, `UNAPPROVED_TRANSFER`) | `amountToleranceUnits`, `ignoreIncoming`, `excludeFailedTransfers` | 4 payouts · 2 matched · 1 incoming ignored · **5 exceptions** |
| 3 | [supplier_catalog_validator_workflow.json](./supplier_catalog_validator_workflow.json) | Supplier order lines vs master SKU price and packaging catalog (`PRICE_MISMATCH`, `PACK_SIZE_MISMATCH`, `DUPLICATE_SKU`, `UNKNOWN_SKU`) | `priceToleranceCents`, `allowPackMultiples`, `flagDuplicateSkus` | 6 order lines · 2 matched · **4 exceptions** |
| 4 | [universal_csv_koinly_validator_workflow.json](./universal_csv_koinly_validator_workflow.json) | Universal CSV pre-import validation for Koinly: required 5 headers, real UTC dates, Deposit/Withdrawal/Trade pairs, decimal format, and exact duplicates | `checkDuplicates`, `maxErrors` | 7 rows checked · 3 valid · **4 exceptions** |

## Quick start in n8n

1. Download any workflow JSON above.
2. In n8n, create a new workflow and choose **Import from File**.
3. Click **Execute Workflow** — no credentials or external services are needed to run the built-in synthetic batch.
4. Inspect the final **Format ... report** node for both `report` (human-readable summary) and `exceptions` (structured JSON rows).

## Ready-to-paste n8n Creator Portal submission copy

### 1. Three-Way Invoice Match Validator
- **Title:** Check supplier invoices against purchase orders and goods receipts (3-way match)
- **Category:** Finance / Operations
- **Short summary:** Run a deterministic, read-only accounts payable three-way match before ERP posting. Uses integer-cent arithmetic to flag unit price variance, cumulative over-billing across split GRNs, missing receipts, duplicate invoice lines, and unknown PO or SKU references without external APIs.
- **How to test:** Import the JSON, click **Execute Workflow**, and inspect **Format exception report** (expects 6 invoice lines, 1 matched, 5 to review, 6 exceptions).

### 2. Crypto Payout Reconciler (BigInt 8-Decimal)
- **Title:** Reconcile approved crypto payouts against wallet exports with BigInt precision
- **Category:** Finance / Web3 Operations
- **Short summary:** Compare an approved payout batch against wallet or multisig transaction exports offline. Normalizes EVM addresses (`0x...`) to lowercase, uses 8-decimal `BigInt` math to eliminate float drift, filters incoming deposits, excludes failed transactions from paid totals, and flags missing, duplicate, unapproved, or mismatched transfers.
- **How to test:** Import the JSON, optionally adjust tolerance or filter toggles in **Configure reconciliation rules**, click **Execute Workflow**, and inspect **Format reconciliation report** (expects 4 payouts, 2 matched, 1 incoming ignored, 5 exceptions).

### 3. Supplier Order vs Catalog Validator
- **Title:** Validate supplier order lines against a SKU catalog for price and pack size
- **Category:** Operations / Procurement
- **Short summary:** Audit extracted supplier order lines against a master SKU price and pack-size catalog before ERP import. Uses integer cents to flag price variance, pack-size or pack-multiple discrepancies, duplicate SKUs, and unknown SKUs without auto-substituting prices from similar parts.
- **How to test:** Import the JSON, adjust `priceToleranceCents` or `allowPackMultiples` in **Configure validation rules**, click **Execute Workflow**, and inspect **Format catalog exception report** (expects 6 order lines, 2 matched, 4 exceptions).

### 4. Universal CSV Validator for Koinly
- **Title:** Validate Universal CSV files for Koinly before crypto tax import
- **Category:** Finance / Crypto Ops
- **Short summary:** Run an offline pre-import audit on Universal CSV files before uploading transaction history. Verifies all five required headers (`Date`, `Sent Amount`, `Sent Currency`, `Received Amount`, `Received Currency`), validates real UTC calendar timestamps, checks deposit/withdrawal/trade pairs and decimal formatting, and catches exact duplicate rows.
- **How to test:** Import the JSON, optionally toggle `checkDuplicates` or `maxErrors` in **Configure CSV validation rules**, click **Execute Workflow**, and inspect **Format CSV validation report** (expects 7 rows checked, 3 valid, 4 exceptions).

---

All four workflows are read-only snapshots with synthetic fixtures. Review your n8n execution data retention settings before connecting real production exports.

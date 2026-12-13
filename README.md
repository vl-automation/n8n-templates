# Deterministic n8n Finance & Operations Validation Templates

Four self-contained, read-only 8-node n8n workflow templates built for accounts payable, procurement, and Web3/DAO treasury teams. Each template runs offline with zero external APIs or credentials, uses exact integer or `BigInt` math (zero floating-point drift), branches cleanly on exceptions to generate a downloadable CSV review file, and follows official n8n Creators sticky-note standards.

## Architecture (8 connected nodes per workflow)

```text
Manual Trigger -> Edit Fields (Configure Rules) -> Code (Load Sample Input) -> Code (Run Validation Engine) -> IF (Has Exceptions?)
                                                                                                                ├─ True  -> Split Out Exceptions -> Convert Exceptions to CSV File
                                                                                                                └─ False -> All Lines Matched (NoOp)
```

## Templates

| # | Workflow JSON | What it checks | Configurable rules (`Edit Fields`) | CSV output & synthetic test result |
|---|---|---|---|---|
| 1 | [3way_match_validator_workflow.json](./3way_match_validator_workflow.json) | Supplier invoices vs purchase orders and split goods receipts (`PRICE_VARIANCE`, `OVER_BILLED`, `MISSING_GRN`, `DUPLICATE_INVOICE`, `UNKNOWN_PO`, `UNKNOWN_SKU`) | `priceToleranceCents`, `excludeDuplicateTotals` | `three_way_match_exceptions.csv` (**6 exceptions** across 6 invoice lines) |
| 2 | [crypto_payout_reconciler_workflow.json](./crypto_payout_reconciler_workflow.json) | Approved payout register vs wallet/Safe transfers with lowercase EVM normalization and 8-decimal `BigInt` math (`AMOUNT_MISMATCH`, `MISSING_PAYOUT`, `FAILED_TRANSFER`, `DUPLICATE_TRANSFER`, `UNAPPROVED_TRANSFER`) | `amountToleranceUnits`, `ignoreIncoming`, `excludeFailedTransfers` | `crypto_payout_exceptions.csv` (**5 exceptions**, 1 incoming ignored) |
| 3 | [supplier_catalog_validator_workflow.json](./supplier_catalog_validator_workflow.json) | Supplier order lines vs master SKU price and packaging catalog (`PRICE_MISMATCH`, `PACK_SIZE_MISMATCH`, `DUPLICATE_SKU`, `UNKNOWN_SKU`) | `priceToleranceCents`, `allowPackMultiples`, `flagDuplicateSkus` | `supplier_catalog_exceptions.csv` (**4 exceptions** across 6 order lines) |
| 4 | [universal_csv_koinly_validator_workflow.json](./universal_csv_koinly_validator_workflow.json) | Universal CSV pre-import validation for Koinly: required 5 headers, real UTC dates, Deposit/Withdrawal/Trade pairs, decimal format, and exact duplicates | `checkDuplicates`, `maxErrors` | `universal_csv_exceptions.csv` (**4 exceptions** across 7 sample rows) |

## Quick start in n8n

1. Download any workflow JSON above.
2. In n8n, create a new workflow and choose **Import from File**.
3. Click **Execute Workflow** — no credentials or external services are needed to run the built-in synthetic batch.
4. Open **Convert Exceptions to CSV File** to preview or download the generated exception CSV file (`data` binary property). To test your own data, swap only **Load Sample Input** for your ERP, CSV, or Google Sheets node.

## Ready-to-paste n8n Creator Portal submission copy

### 1. Three-Way Invoice Match Validator
- **Title:** Check supplier invoices against purchase orders and goods receipts (3-way match)
- **Category:** Finance / Operations
- **Short summary:** Automate an offline accounts payable three-way match before ERP posting. Configures cent-level price tolerance in Edit Fields, separates sample data loading from deterministic integer-cent matching across split GRNs, branches on exceptions, splits flagged records, and exports `three_way_match_exceptions.csv`.
- **How to test:** Import the JSON, click **Execute Workflow**, and inspect **Convert Exceptions to CSV File** (expects 6 exception rows in `three_way_match_exceptions.csv`).

### 2. Crypto Payout Reconciler (BigInt 8-Decimal)
- **Title:** Reconcile approved crypto payouts against wallet exports with BigInt precision
- **Category:** Finance / Web3 Operations
- **Short summary:** Compare an approved payout batch against wallet or multisig transaction exports offline. Normalizes EVM addresses (`0x...`) to lowercase, uses 8-decimal `BigInt` math to eliminate float drift, filters incoming deposits, excludes failed transactions from paid totals, branches on exceptions, and exports `crypto_payout_exceptions.csv`.
- **How to test:** Import the JSON, optionally adjust tolerance or filter toggles in **Configure Reconciliation Rules**, click **Execute Workflow**, and inspect **Convert Exceptions to CSV File** (expects 5 exception rows and 1 ignored incoming deposit).

### 3. Supplier Order vs Catalog Validator
- **Title:** Validate supplier order lines against a SKU catalog for price and pack size
- **Category:** Operations / Procurement
- **Short summary:** Audit extracted supplier order lines against a master SKU price and pack-size catalog before ERP import. Uses integer cents to flag price variance, pack-size or pack-multiple discrepancies, duplicate SKUs, and unknown SKUs without auto-substituting prices, then branches to export `supplier_catalog_exceptions.csv`.
- **How to test:** Import the JSON, adjust `priceToleranceCents` or `allowPackMultiples` in **Configure Validation Rules**, click **Execute Workflow**, and inspect **Convert Exceptions to CSV File** (expects 4 exception rows).

### 4. Universal CSV Validator for Koinly
- **Title:** Validate Universal CSV files for Koinly before crypto tax import
- **Category:** Finance / Crypto Ops
- **Short summary:** Run an offline pre-import audit on Universal CSV files before uploading transaction history. Verifies all five required headers (`Date`, `Sent Amount`, `Sent Currency`, `Received Amount`, `Received Currency`), validates real UTC calendar timestamps, checks deposit/withdrawal/trade pairs and decimal formatting, catches exact duplicate rows, and branches to export `universal_csv_exceptions.csv`.
- **How to test:** Import the JSON, optionally toggle `checkDuplicates` or `maxErrors` in **Configure CSV Rules**, click **Execute Workflow**, and inspect **Convert Exceptions to CSV File** (expects 4 exception rows).

---

All four workflows are read-only snapshots with synthetic fixtures. Review your n8n execution data retention settings before connecting real production exports.

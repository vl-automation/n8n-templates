# Check supplier invoices against purchase orders and goods receipts

A free n8n workflow for accounts payable teams and automation builders. Run a three-way match before posting invoices. The workflow flags excess unit prices, cumulative overbilling, missing receipts, repeated invoice lines and unknown order or item references.

## Try it

1. Download [the workflow JSON](./3way_match_validator_workflow.json). In n8n, open a new workflow and choose **Import from File**.
2. Select **Execute Workflow**. The manual trigger loads a fictional batch. No credentials, external packages or service calls are required.
3. Open **Format exception report**. Expect 6 invoice lines, 1 match, 5 lines to review and 6 exceptions. Invoice I2 line 1 fails two checks. Use `report` for a readable list or `exceptions` for structured output.

## Adapt the sample

Replace the sample node with one combined stream. Each item needs string fields `supplier`, `po`, `sku`, `kind` and a positive integer `qty`.

| kind | Additional fields |
|---|---|
| PO | Unit price in integer USD `cents` |
| GRN | Receipt ID `grn` as a string |
| INV | String identifiers `invoice` and `line`, plus unit price in integer USD `cents` |

Use one PO line per supplier, order and SKU. Include all relevant receipts and invoices in posting order. The first occurrence of each supplier, invoice and line counts toward billed quantity. The limit is the lower of received and ordered units. Invalid inputs and ambiguous receipts stop the run.

This is a read-only snapshot. It does not store duplicate history across runs, approve payments or post to an ERP. Review your n8n execution data settings before using real exports.

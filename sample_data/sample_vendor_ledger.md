# Sample Synthetic Bilateral Vendor Audit Case (`Vendor Alpha Corp`)

> 100% synthetic example illustrating the 8-section audit workflow without real company data.

## Internal ERP Summary (Synthetic)
- Account: `Vendor Alpha Corp` (Supplier)
- Period: `2026-08-01` to `2026-08-31`
- Opening Balance (Internal): `$1,000.00`
- Invoices (Credits to Vendor): `FC-0001 ($5,000.00)`, `FC-0002 ($3,200.00)`
- Payment Orders (Debits to Vendor): `PO-101 ($4,000.00)`, `PO-102 ($1,500.00)`
- Closing Balance (Internal ERP): `$3,700.00`

## Counterparty Vendor Statement (Synthetic)
- Opening Balance (Vendor): `$1,000.00`
- Invoices: `FC-0001 ($5,000.00)`, `FC-0002 ($3,200.00)`
- Receipts Recorded by Vendor: `REC-881 ($4,000.00)` (matches `PO-101`)
- Unrecorded by Vendor: `PO-102 ($1,500.00)` (in transit / receipt not sent)
- Closing Balance (Vendor Statement): `$5,200.00`

## Expected Gap Waterfall Diagnosis
- **Counterparty Balance:** `$5,200.00`
- **Internal ERP Balance:** `$3,700.00`
- **Bilateral Gap:** `-$1,500.00`
- **Explained By:** `PO-102 ($1,500.00)` issued in ERP on `2026-08-29`, pending vendor receipt confirmation.
- **Audit Status:** `PENDING RECONCILIATION — ACTION REQUIRED (Send PO-102 proof to Vendor Alpha Corp)`

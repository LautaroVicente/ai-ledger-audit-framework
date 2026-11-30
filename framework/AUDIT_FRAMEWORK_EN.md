# AI Accounting & Current Account Audit Framework (English Guide)

## Core Principle
Never trust an ERP summary balance blindly. Reconstruct every account from raw movements:

$$\text{Opening Balance} + \text{Debits} - \text{Credits} = \text{Closing Balance}$$

If a counterparty statement exists, perform **bilateral reconciliation** using exact decimal arithmetic and produce a **gap waterfall** explaining 100% of the difference between internal records and external statements.

## Audit Status Classification
- **RECONCILED (`CUENTA CONCILIADA`)**: Reconstructed balance matches system & counterparty within rounding tolerance.
- **DISCREPANCY DETECTED (`DIFERENCIA DETECTADA`)**: Missing invoices, unrecorded receipts, unallocated advances, or rejected-check offsets explain the gap.
- **INCOMPLETE (`CONCILIACIÓN INCOMPLETA`)**: Missing opening balance or truncated statement period.

## Required 8-Section Output Structure
1. Account Identification & Period
2. Balance Reconstruction & Verification
3. Bilateral Gap Waterfall (when counterparty ledger exists)
4. Root-Cause Discrepancy Breakdown (unrecorded receipts, missing payment orders, unallocated advances)
5. Open Items / Aging Composition
6. Linked / Cross-Account Offsets (e.g., rejected checks paid via another branch)
7. Data Quality Warnings (truncated exports, duplicate entries, unlinked credit memos)
8. Actionable Next Steps for Accounting & Vendor Follow-up

> Golden Rule: Never fabricate or force balancing entries to make totals match.

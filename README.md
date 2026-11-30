[English](README.md) | [Español](README.es.md)

# AI Ledger & Current Account Audit Framework (`ai-ledger-audit-framework`)

Structured **AI Agent specification and bilateral reconciliation prompt framework** designed to audit client, supplier, and inter-branch current accounts by enforcing raw movement reconstruction rather than trusting ERP summary balances.

---

## 1. Context & Problem
ERP account summaries frequently mask unallocated advances, missing vendor receipts, unrecorded payment orders, truncated date exports, or cross-branch rejected-check offsets. Auditing a single supplier ledger manually—cross-checking internal ERP rows against external counterparty statements line by line—took roughly **2 hours per account**.

---

## 2. Solution & Implementation
Created a strict, anti-hallucination accounting audit specification (`framework/AUDIT_FRAMEWORK_EN.md`, `framework/AUDIT_FRAMEWORK_ES.md`, `framework/AUDIT_PROMPT_ES.txt`) built around deterministic accounting invariants:

- **Zero-Trust Reconstruction Principle:**
  $$\text{Opening Balance} + \text{Debits} - \text{Credits} = \text{Closing Balance}$$
- **Account-Type Classification:** Distinct debit/credit semantics for **Customers** (invoices vs. credit notes, withholdings, delivery-note cancellation rules), **Suppliers** (invoices vs. payment orders, advances, tax withholdings), and **Internal / Inter-Branch Accounts**.
- **Bilateral Gap Waterfall:** Categorizes 100% of internal-vs-external differences into opening gaps, vendor-only receipts, ERP-only payment orders, tax/rounding deltas, and linked-account offsets—strictly forbidding fabricated balancing entries.
- **Standardized 8-Section Audit Verdict:** Outputs reproducible reports classifying accounts as `RECONCILED`, `DISCREPANCY DETECTED`, or `INCOMPLETE`.

---

## 3. Impact & Results
- **Time Saved:** Cut manual reconciliation time by **~2 hours per audited account**.
- **Production Usage:** Applied across **7 supplier accounts over 23 iterative audit runs**, successfully uncovering:
  - Bilateral gaps caused by receipts recorded only in vendor systems vs. payment orders pending transmission.
  - Unallocated payments/advances and historical truncated exports.
  - Cross-account offsets involving rejected checks settled across related company entities.

---

## 4. How to Use

### Project Structure
```text
ai-ledger-audit-framework/
├── framework/
│   ├── AUDIT_FRAMEWORK_EN.md   # English specification & 8-section output standard
│   ├── AUDIT_FRAMEWORK_ES.md   # Full Spanish operational agent rules (AGENTS.md)
│   └── AUDIT_PROMPT_ES.txt     # Standalone audit system prompt
├── sample_data/
│   └── sample_vendor_ledger.md # Synthetic bilateral reconciliation case
└── .gitignore
```

### Usage
1. Load `framework/AUDIT_FRAMEWORK_EN.md` (or `framework/AUDIT_PROMPT_ES.txt`) as system instructions for your AI coding/analysis agent (or pair it with deterministic decimal ledger scripts).
2. Provide an internal ERP movement export and counterparty statement (see `sample_data/sample_vendor_ledger.md` for a synthetic example).
3. Review the structured 8-section verdict and gap waterfall before posting any ERP adjustments.

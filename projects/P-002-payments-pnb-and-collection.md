# P-002 · Payments, payment reference (PNB) and debt collection

- **Status:** Proposed
- **Goal:** G-010 · A building can collect what it is owed, and everyone can see what was paid
- **Areas:** accounting | finance | platform
- **Repositories:** (to be created)
- **Updated:** 2026-12-22

## Scope
Delivers the payment reference (model HR01 with check digit), idempotent import of bank statements (CAMT.053), automatic matching only where the target is beyond doubt (M1 to M4) with manual allocation otherwise, overpayments, the manual-posting fee, the debt overview and reminders.

Left out: guessing a payer by name, history or machine learning (MAT-01); open-banking API; interest and instalments (later); outgoing payment orders (pain.001) and expenses.

## Decisions
- Specification v1.1 (18 December 2026), chapters 8-11, 14 and 20 (PNB, MAT, MAN, BNK; AC-05 to AC-08).
- Model HR01 and its check digit are confirmed (v1.1). Still open: the bank's reference test vectors and real CAMT statements.

## Tasks
- T-006 · Payment reference, model HR01 with check digit
- T-007 · CAMT.053 statement import
- T-018 · Automatic matching and allocation of payments
- T-008 · Debt overview and reports
- T-009 · Manual posting with a configurable fee
- T-010 · Reminders for overdue debts

## Done when
A payment from a real statement is matched or left for a person with the rule recorded, nothing is posted twice, and the representative can read who owes without correspondence.

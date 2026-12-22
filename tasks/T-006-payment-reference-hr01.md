# T-006 · Payment reference, model HR01 with check digit

- **Status:** Proposed
- **Project:** P-002 · Payments, payment reference (PNB) and debt collection
- **Area:** accounting
- **Link:** none yet (work repository not created)
- **Updated:** 2026-12-22

## What
Generate and decode the reference from the global ID, the period (GGMM) and the check digit; the universal reference with 0000; validation on issue and on reading, with no automatic correction; an old reference stays readable and is never reassigned (PNB-01 to PNB-04). The bank's reference test vectors are needed.

## Acceptance
AC-05 (reference part): valid monthly and universal references pass the bank's test vectors, an invalid one does not post, the century of GGMM is handled.

## Owner's word


## Blocked by


# T-007 · CAMT.053 statement import

- **Status:** Proposed
- **Project:** P-002 · Payments, payment reference (PNB) and debt collection
- **Area:** accounting
- **Link:** none yet (work repository not created)
- **Updated:** 2026-12-22

## What
Store the original XML and its SHA-256; parse without DTD or XXE; dry run; transactional import with rollback; re-import without duplicates; a batch entry is not multiplied; only booked credits with a reliable organisation account become payments, once each (BNK-01 to BNK-05). Real statements are needed before production.

## Acceptance
AC-07: the same statement imported twice leaves no duplicate; an error rolls back; the balance reconciles.

## Owner's word


## Blocked by


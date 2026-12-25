# T-001 · Core model without domain terms

- **Status:** Proposed
- **Project:** P-001 · Generic financial core in its own database schema
- **Area:** finance
- **Link:** none yet (work repository not created)
- **Updated:** 2026-12-22

## What
Model persons (natural or legal), organisations, accounts (IBAN) and billing units. Units and groups share one global ID space, never recycled, with a central registry that also catches manual collisions (CORE-05 to CORE-08, CORE-11).

## Acceptance
IDs of units and groups never collide, also across organisations (AC-02); no schema among core, fin, bank, pay, doc, notify, iam contains a term specific to a building or a club.

## Owner's word


## Blocked by


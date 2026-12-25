# T-016 · Monthly charge calculation

- **Status:** Proposed
- **Project:** P-001 · Generic financial core in its own database schema
- **Area:** finance
- **Link:** none yet (work repository not created)
- **Updated:** 2026-12-22

## What
Simulation, review, confirmation of charges, then issuing (FIN-01 to FIN-04). Keys: per unit, weight from area or share, special key. The total of a distribution is exact, remaining cents are assigned deterministically, a rerun creates no duplicates, and confirmed amounts change only by correction.

## Acceptance
AC-03: a distribution of 500.00 EUR over all keys adds up exactly; coefficients default to 1; recalculation creates no duplicates; zero total weight blocks confirmation.

## Owner's word


## Blocked by


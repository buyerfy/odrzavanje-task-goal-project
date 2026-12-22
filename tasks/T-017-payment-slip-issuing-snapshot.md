# T-017 · Payment slip as an immutable snapshot

- **Status:** Proposed
- **Project:** P-001 · Generic financial core in its own database schema
- **Area:** platform
- **Link:** none yet (work repository not created)
- **Updated:** 2026-12-22

## What
The slip copies all its data at issue and holds no links to business entities; UPDATE and DELETE are refused in the database; the PDF with the Croatian 2D barcode is created in the same operation; a retry does not issue a duplicate; resending is not reissuing (FIN-05 to FIN-08).

## Acceptance
AC-04: a slip for several items and units; changing a name, address, coefficient or group does not change the old slip; UPDATE and DELETE are refused.

## Owner's word


## Blocked by


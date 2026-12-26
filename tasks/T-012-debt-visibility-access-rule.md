# T-012 · Access rule for a named person's debt

- **Status:** Proposed
- **Project:** P-003 · Who sees whose debts, by role
- **Area:** access
- **Link:** none yet (work repository not created)
- **Updated:** 2026-12-26

## What
Enforce on the server, by organisation, who sees a debt: everyone in the building (its co-owners, the representative and the manager, see [`T-011`](T-011-record-debt-visibility-decision.md)) sees it, and nobody outside the organisation sees anything (UI-01, UI-04). Rights are never granted merely because an ID is known.

## Acceptance
AC-10 (isolation part): a user of one organisation, or with a guessed ID, sees nothing of another; an IDOR test passes.

## Owner's word
„Vidljivost dugova je takva da je uvidljiva svima, to je čak i praksa.” (26 December 2026)

## Blocked by


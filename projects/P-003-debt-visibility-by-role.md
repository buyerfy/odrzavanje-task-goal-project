# P-003 · Who sees whose debts, by role

- **Status:** Proposed
- **Goal:** G-003 · Every person sees exactly what their role in the building allows, and it can be proven
- **Areas:** access | legal-gdpr
- **Repositories:** (to be created)
- **Updated:** 2026-12-22

## Scope
Delivers the rule for who sees a named person's debt, in the core and in the screens: the representative and the manager see all debts, the obligor sees their own, and every record is checked for organisation on the server.

Left out: what the council and the other co-owners see of other people's debts (still an owner decision); transparency of the building's other finances.

## Decisions
- Specification v1.1 (18 December 2026), UI-01 and UI-04: the representative and the manager see all debts (decided).
- Decision record in `docs/decisions/` of the work repository, to be linked here.

## Tasks
- T-011 · Record the decision on who sees all debts
- T-012 · Access rule for a named person's debt
- T-013 · Legal check of debt visibility

## Done when
Each role sees exactly the debts its rule allows, a test with another organisation's data and a guessed ID shows nothing, and a lawyer has answered the legal check.

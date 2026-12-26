# P-001 · Generic financial core in its own database schema

- **Status:** Proposed
- **Goal:** G-002 · Every co-owner can see what their building spends on upkeep, and what they themselves owe or are owed
- **Areas:** finance | accounting | platform
- **Repositories:** (to be created)
- **Updated:** 2026-12-26

## Scope
Delivers the shared core (schemas core, fin, bank, pay, doc, notify, iam): persons, organisations and accounts, billing units with one global ID shared with groups, charges, monthly charge calculation, payment slips as immutable snapshots, groups and alternative delivery. On top of it, a thin layer for buildings (zk) and, as a check that the core is generic, a minimal layer for clubs (sport).

Left out: organisation of trips and other one-off events; double-entry books, VAT, annual accounts; training and competition records of clubs; e-invoice (phase II).

## Decisions
- Specification v1.1 (18 December 2026), chapters 1-7, 15 and 17 (CORE, ZK, GRP, PLAN, FIN, DB; AC-01 to AC-04, AC-11).
- 26 December 2026, the owner confirmed that the core also serves other programmes, clubs among them (see [`T-005`](../tasks/T-005-owner-confirms-scope-and-schema.md)). The schema still needs the owners' approval.
- Decision records go to `docs/decisions/` of the work repository once it exists, and are linked here.

## Tasks
- T-001 · Core model without domain terms
- T-002 · Database schemas and migration for the core
- T-003 · Building domain layer (zk)
- T-004 · Minimal club domain layer (sport)
- T-005 · Owners confirm the scope and the schema of the core
- T-016 · Monthly charge calculation
- T-017 · Payment slip as an immutable snapshot

## Done when
The same charge calculation, matching and payment slip run for a building and for a club with the same code and no branching by organisation type (AC-11), and the core schemas hold no term specific to a building or a club.

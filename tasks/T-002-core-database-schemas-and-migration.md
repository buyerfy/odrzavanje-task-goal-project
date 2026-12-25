# T-002 · Database schemas and migration for the core

- **Status:** Proposed
- **Project:** P-001 · Generic financial core in its own database schema
- **Area:** platform
- **Link:** none yet (work repository not created)
- **Updated:** 2026-12-22

## What
PostgreSQL 15+ schemas with the conventions of DB-01 and DB-02: stable bigint keys, numeric for money, same organisation on all links, one primary account, groups and their membership with unique active order (GRP-02 to GRP-05).

## Acceptance
A second active group for a unit and a member from another organisation are refused (AC-02); the migration runs on an empty database; integration tests run on a real PostgreSQL.

## Owner's word


## Blocked by


# Održavanje: what it is

**Održavanje** is a platform for the maintenance of residential buildings in Croatia. It is run by Buyerfy together
with Krunoslav Hrnjak. It gives the **co-owners** (suvlasnici) of a building one place for what concerns the building,
and an **AI chat** that answers them from the building's own documents.

It is written down from the owners' first brief of 19 November 2026 and is a **draft**: the owners correct it here,
and the goals that follow from it go into [`odrzavanje-goal.md`](odrzavanje-goal.md).

> The owner, 19 November 2026: *„suvlasnicima ćemo davati mogućnost da vide sve podatke o zgradi, sve podatke koje
> dolaze upravitelju zgrade, sve podatke koje dolaze predstavniku suvlasnika i vijećnicima"* and *„svaki AI chat
> [da] mogao posluživati WhatsApp grupe i komunicirati sa raznim pojedincima iz zgrade kroz WhatsApp, kroz e-mail,
> kroz Viber i kasnije kroz Voice AI sustav"*.

## Who takes part

| Role | Croatian | What they need |
|---|---|---|
| Co-owner | suvlasnik | the building's data; their own balance towards the building |
| Building manager | upravitelj zgrade | receives and sends the building's data; is the source of many documents |
| Co-owners' representative | predstavnik suvlasnika | follows the building's finances and works for all co-owners |
| Council member | vijećnik | the same view as the representative, for the body they sit in |
| The owners of this project | | the platform's operators |

*Who sees what is its own area (`access`) and is decided by the owners, not here.*

## The two halves

The platform is built as **two halves that are partly separate**. They are separate because the second one will carry
a simple accounting that a co-owner's representative can follow, and that each person can read for themselves.

### 1. Knowledge base and communication

- Every document about a building goes in: decisions, minutes, notices, contracts, plans, correspondence.
- The documents fill a **knowledge base** (the raw files and what is read from them).
- An **AI chat** answers from that knowledge base. It serves the building's **WhatsApp groups** and single people
  through **WhatsApp, e-mail, Viber** and, later, a **voice AI**.
- Everything that reaches the manager, the representative and the council members is visible to the co-owners as the
  owners decide.

### 2. Financial data and accounting

- Everything about the upkeep of a building, **from the offer to the work done**: offers, orders, the invoices with
  their **detailed line items** (not only the invoice total), and the payments.
- On top of it, a **simple accounting**: the representative follows the building's finances, and each person sees
  their own standing towards the building.

## What this repository does not hold

No building's documents, no names, OIB, phone numbers, e-mail addresses, bank accounts or balances. They live in the
platform, behind its roles (see the README, *No personal data here*).

## Work repositories

The code and the decisions live in these repositories. A task links to an issue or pull request in one of them.

| Repository | What it is | Stack |
|---|---|---|
| `buyerfy/odrzavanje-task-goal-project` | this repository: the map of goals, projects and tasks | markdown, Python check |
| *(to be created)* | the platform's backend | *(to be decided)* |
| *(to be created)* | the platform's screens | *(to be decided)* |

When a work repository is created, add it here, and to `WORK_REPOS` (see the README).

## Glossary

| Term | Meaning |
|---|---|
| Building (zgrada) | one residential building with its co-owners; the unit everything hangs on |
| Co-owner (suvlasnik) | a person who owns a part of a building |
| Knowledge base (baza znanja) | the building's documents and what is read from them, which the AI chat answers from |
| Line item (stavka) | one row of an invoice: what, how much, at what price |

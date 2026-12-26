# G-003 · Every person sees exactly what their role in the building allows, and it can be proven

- **Status:** Proposed
- **Owner:** the owners (Buyerfy and Krunoslav Hrnjak)
- **Deadline:** none
- **Updated:** 2026-12-26

## Outcome
The platform knows **who a person is** and **what role they hold in which building**, and shows them only what that role
allows: in the screens, in the AI chat on every channel, and in the financial record. The roles are the ones of the
brief: **co-owner** (suvlasnik), **building manager** (upravitelj zgrade), **co-owners' representative** (predstavnik
suvlasnika) and **council member** (vijećnik), plus the owners of the project as operators.

A person is one person across channels: the same co-owner on WhatsApp, Viber and e-mail gets the same answers. When a
person stops being a co-owner (a flat is sold) or a role ends, their access ends too.

The owner, 19 November 2026: *„suvlasnicima ćemo davati mogućnost da vide sve podatke o zgradi, sve podatke koje dolaze
upravitelju zgrade, sve podatke koje dolaze predstavniku suvlasnika i vijećnicima"*, and *„pojedine osobe da mogu
točno znati svoje stanje obzirom na zgradu"*.

## How it is measured
*A proposal for the owners to confirm or change; none of these is measured yet.*
- The share of data categories (documents, correspondence, offers, invoices, a person's standing) that have an explicit
  rule for who sees them, per role.
- The number of times a person was shown something their role does not allow, in a screen or in a chat answer, which
  must stay at zero.
- The share of people who were verified before they got access, per channel.
- The share of access grants and removals that are recorded (who, what, when, who decided).
- The time between a role ending and the access ending.

Read from the platform's reports, once they exist.

## Projects
- P-003 · Who sees whose debts, by role

## Notes
The `access` area of [`README.md`](../README.md#areas). Both other goals depend on this one: the AI chat
([`G-001`](G-001-building-knowledge-base-and-ai-chat.md)) and the financial record
([`G-002`](G-002-building-finances-and-simple-accounting.md)) must answer by the role, never around it.

**Not decided here, and the first questions for the owners:**
- What each role sees, row by row. The brief says co-owners may see what reaches the manager, the representative and the
  council members. Whether that includes everything, or excludes some documents (a dispute, a person's arrears), is a
  decision, and a legal one.
- How a person is identified on WhatsApp, Viber and e-mail (a phone number alone is weak), and who confirms that a
  person is a co-owner of a flat.
- What happens to a person's data and access when they sell the flat or the role ends.

Personal data is handled under the GDPR (`legal-gdpr` area). No person, role holder or building is named in this
repository.

**Debt visibility, 26 December 2026:** the owner decided that debts are visible to everyone in the building, which is also the current practice ([`P-003`](../projects/P-003-debt-visibility-by-role.md)). This widens specification v1.1 of 18 December, where only the representative and the manager saw all debts. Whether a lawyer agrees is [`T-013`](../tasks/T-013-legal-check-debt-visibility.md). The decision record will be linked here from `docs/decisions/` of the work repository.

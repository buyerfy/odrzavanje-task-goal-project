# G-001 · Every co-owner gets answers about their building from its own documents, through the chat they already use

- **Status:** Proposed
- **Owner:** the owners (Buyerfy and Krunoslav Hrnjak)
- **Deadline:** none
- **Updated:** 2026-12-26

## Outcome
Every document about a building goes into one **knowledge base**, and an **AI chat** answers co-owners from it. The chat
serves single people through **WhatsApp, e-mail and Viber**, and by **phone**
([`G-006`](G-006-voice-ai.md)). An answer comes only from that building's own documents, and a person gets only what their
role may see.

The chat is **context-aware about the whole building**: a co-owner can ask how much is in the reserve fund, or what was
spent last month, and the answer comes from the building's own records and under their role. It can also draw on **Croatian
law and court decisions**, named as the source.

The building has **its own phone number** with a WhatsApp and Viber account. Co-owners join by **scanning a QR code**.

On WhatsApp the agreed MVP is **1-on-1 hub-and-spoke**: each co-owner talks privately with the building's AI bot. Where a
building already has an open group, the bot may listen and forward only relevant notifications privately. Messages fall
into **three fixed layers** (mandatory notices, one-shot neighbour assistance, topics by interest or weekly digest), with
quiet hours, one-tap relevance feedback and priority for the representative. The full text is
[`P-005`](../projects/P-005-whatsapp-mvp-communication.md). Co-owners stay on WhatsApp; they install no application and
take on no task-management workflow.

*From the owners' notes of 21 November 2026, to be confirmed.* The WhatsApp MVP Communication Specification (Noise-Free
3-Layer Model) was agreed on 26 December 2026.

The owner, 19 November 2026: *„svaki AI chat [da] mogao posluživati WhatsApp grupe i komunicirati sa raznim
pojedincima iz zgrade kroz WhatsApp, kroz e-mail, kroz Viber i kasnije kroz Voice AI sustav na način da možemo
komunicirati svi suvlasnici sa rak fajlovima, to jest sa bazom znanja, a cijela ta baza znanja bi se punila od raznih
dokumenata."*

## How it is measured
*A proposal for the owners to confirm or change; none of these is measured yet.*
- The share of a building's documents that are in its knowledge base, read and searchable.
- The share of chat questions answered from a document, with the document named, against those answered "I don't know".
- The number of answers that showed a person something their role may not see, which must stay at zero.
- The channels live per building: WhatsApp 1-on-1, e-mail, Viber, phone.
- The share of a building's co-owners who joined by QR code, and how long a join takes.
- The share of answers that draw on a law or a court decision and name it, and the share of those a person has checked.
- The share of Layer 1 notices (emergencies, planned maintenance, official notices) that reached every co-owner, including overnight for emergencies.
- The share of Layer 2 neighbour-assistance reports that produced one alert and a private connection of the two people concerned, with no discussion thread for the rest of the building.
- The share of Layer 3 topics that stayed scoped to the relevant entrance, floor or interest, or went into the weekly digest.

Read from the platform's reports, once they exist.

## Projects
- P-005 · WhatsApp MVP communication, noise-free 3-layer model

## Notes
Half 1 of the platform: [`odrzavanje-description.md`](../odrzavanje-description.md), *Knowledge base and communication*.
Who sees what is the `access` area and is the owners' decision. The financial half (offers, works, invoices, the simple
accounting) is a separate goal and is not part of this one.

The WhatsApp communication model is [`P-005`](../projects/P-005-whatsapp-mvp-communication.md). Adoption without an
application is [`G-007`](G-007-co-owner-adoption.md).

**Not decided here, and the first questions for the owners:**
- **The building's own SIM and number:** whose number it is, who pays (about 3 EUR a month in the notes), and what happens
  to the number and the conversations if the platform or the building leaves ([`G-007`](G-007-co-owner-adoption.md)).
- **Law and court decisions as a source:** where they come from, how current they are, any licence on them, and how the
  chat says that it is not giving legal advice. A wrong answer about a person's rights is worse than none.
- **Questions about people** (who lives on which floor, how much a flat owes) are personal data. Which of them the chat
  may answer, to whom, is a decision for [`G-003`](G-003-access-and-roles.md) and
  [`G-004`](G-004-legal-framework-and-gdpr.md).
- **Layer 2 targeting:** whether a building may keep a licence plate or entrance against a co-owner so a lights-on or
  lost-keys alert can go to that person first, and on what basis ([`G-004`](G-004-legal-framework-and-gdpr.md), T-023).
- **Listening to an existing group:** whether the bot may read a building's open WhatsApp group in order to forward
  relevant notifications privately, and what members who do not agree are told
  ([`G-004`](G-004-legal-framework-and-gdpr.md)).

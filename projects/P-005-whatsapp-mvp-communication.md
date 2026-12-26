# P-005 · WhatsApp MVP communication, noise-free 3-layer model

- **Status:** Proposed
- **Goal:** G-001 · Every co-owner gets answers about their building from its own documents, through the chat they already use
- **Areas:** communication | access | legal-gdpr
- **Repositories:** (to be created)
- **Updated:** 2026-12-26

## Scope
Delivers the WhatsApp MVP communication model for a building: each co-owner talks **1-on-1** with the building's AI bot, messages are sorted into **three fixed layers**, and three safeguards keep the channel quiet. Co-owners stay on WhatsApp. They install no application and take on no task-management workflow.

Left out: the knowledge-base answers themselves (still G-001); voice ([`G-006`](../goals/G-006-voice-ai.md)); Viber and e-mail as the same 3-layer model (later, once WhatsApp works); a physical notice board ([`G-011`](../goals/G-011-notice-board.md)).

## Specification
**WhatsApp MVP Communication Specification (Noise-Free 3-Layer Model), agreed 26 December 2026.**

### 1. Core architecture — 1-on-1 hub-and-spoke

Each co-owner communicates **1-on-1** with the building's AI bot on WhatsApp. Where a building already has an open WhatsApp group, the bot may listen to that group and forward **only relevant notifications privately**.

A classic open group shows every reply to every member ("thanks", "👍", arguments), so people mute it. Hub-and-spoke removes that noise in the structure of the channel. Co-owners keep using WhatsApp.

### 2. Three fixed message layers

**Layer 1 — Mandatory for all (cannot be muted).** Emergencies (water leaks, elevator breakdown, power or heating outage), planned maintenance, and official notices from the building representative or the property manager. Delivered immediately, including overnight for emergencies.

**Layer 2 — Quick neighbor assistance (single alert, no reply chains).** Lost keys, car lights left on, blocked garage exit. A co-owner notifies the bot. The bot sends **one** clean notification: targeted first if a licence plate or entrance is on file, otherwise to the building. Whoever recognises it replies privately to the bot. The bot connects only those two people and may send one brief "Resolved" line. Nobody else sees a discussion thread.

**Layer 3 — Topics and discussions (by interest or digest).** Hallway cleanliness, noise, restaurant smoke, building proposals. Delivered only to co-owners for whom the topic is relevant (by entrance, floor, or expressed interest), or bundled into a single weekly digest.

### 3. Three MVP safeguards

**Quiet hours (22:00–07:00).** Overnight, only Layer 1 emergencies break through. Everything else waits until morning or goes into a digest.

**One-tap relevance feedback ("Useful" / "Less like this").** Placed below every non-emergency message, so each co-owner trains their own filter with no complex settings. Layer 1 stays protected by deterministic building rules.

**Building representative priority.** Messages from the building representative (or the property manager) take priority and are delivered immediately, so they are not buried under neighbour messages.

### 4. Practice scenarios

- A resident notices car lights left on (for example a white Golf in the garage) or finds lost keys at Entrance B, and messages the bot. At 21:30 an open group would fill with about 30 messages. The bot sends one brief alert (directly to the car owner if the plate is known, or to the building for lost keys), privately connects the finder and the owner when the owner responds, and closes it cleanly.
- A water leak or a planned maintenance notice always reaches everyone (Layer 1).
- Complaints about a neighbour's barking dog or hallway cleanliness stay scoped to the relevant entrance or floor, or go into a weekly digest (Layer 3).

## Decisions
- WhatsApp MVP Communication Specification (Noise-Free 3-Layer Model), agreed 26 December 2026. The decision record goes to `docs/decisions/` of the work repository once it exists, and is linked here.
- Open, and for the owners with a lawyer under [`G-004`](../goals/G-004-legal-framework-and-gdpr.md): keeping a licence plate or entrance against a co-owner so Layer 2 can target; connecting two co-owners after a private reply; listening to an existing group; overnight Layer 1 delivery.

## Tasks
- T-019 · Record the agreed WhatsApp MVP communication specification
- T-020 · 1-on-1 hub-and-spoke WhatsApp channel
- T-021 · Three fixed message layers
- T-022 · Quiet hours, relevance feedback and representative priority
- T-023 · Legal check of 1-on-1 routing, neighbour matching and overnight alerts

## Done when
A co-owner on WhatsApp talks 1-on-1 with the building bot; Layer 1 reaches every co-owner, including overnight for emergencies; a Layer 2 alert is one notification and a private connection of the two people concerned; Layer 3 stays scoped or goes into a weekly digest; quiet hours, one-tap feedback and representative priority work as specified; and a lawyer has answered T-023.

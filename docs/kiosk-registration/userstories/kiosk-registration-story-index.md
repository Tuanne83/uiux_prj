---
type: userstory-index
feature: kiosk-registration
status: draft
updated: 2026-11-14
links:
  - docs/kiosk-registration/srs/kiosk-registration-spec.md
  - docs/kiosk-registration/usecases/kiosk-registration-usecase-index.md
  - docs/kiosk-registration/kiosk-registration-urd-en.md
---

# Kiosk & Web Registration — User Stories

> Built from a draft SRS. Stories are split by **smallest end-to-end business outcome**, not by screen or by functional requirement. Acceptance criteria are not written yet.

## Patient — taking a number at the kiosk

| ID | User story | Covers FR | Use case | Priority |
|---|---|---|---|---|
| US-001 | **As a** walk-in patient, **I want** to take a queue number using whatever document I already have in hand, **because** I may not own a chip-based ID card or a smartphone. | 001–006 | uc-lay-so-tai-kiot | P0 |
| US-002 | **As a** patient with limited Vietnamese literacy, **I want** to point at where it hurts on a picture instead of reading department names, **because** I do not know what "Gastroenterology" means. | 013, 014 | uc-lay-so-tai-kiot | P0 |
| US-003 | **As a** patient entitled to priority, **I want** the machine to recognise my entitlement or let me declare it myself, **because** I should not have to go and ask someone for it. | 011, 012 | uc-lay-so-tai-kiot | P0 |
| US-008 | **As a** patient stuck in front of the screen, **I want** to press one button to call a nurse over, **because** I do not want to leave the queue or hold up the people behind me. | 015 | uc-lay-so-tai-kiot | P1 |

## Patient — entitlement and payment

| ID | User story | Covers FR | Use case | Priority |
|---|---|---|---|---|
| US-004 | **As a** patient whose insurance card is registered at a commune health station, **I want** to still be issued a number and told clearly what I am entitled to, **because** I should not be turned away or charged wrongly for attending "the wrong place". | 007–010 | uc-doi-chieu-phieu-chuyen | P0 |
| US-005 | **As a** patient who must pay the consultation fee up front, **I want** to pay at the machine or choose to pay cash at the desk, **because** the network is unreliable and I may not be able to use a phone. | 016–019 | uc-thanh-toan-phi-kham | P0 |

## Family member registering for others

| ID | User story | Covers FR | Use case | Priority |
|---|---|---|---|---|
| US-006 | **As a** family member bringing the whole household, **I want** to register several relatives in a single session, **because** queueing at the machine again for each person costs me a day's wages. | 022 | uc-dang-ky-ho-nhieu-nguoi | P1 |
| US-007 | **As a** patient attending a sensitive department, **I want** nobody in the lobby to be able to see which department I am attending, **because** people from my own village are standing right behind me. | 021, 035, 036 | several | P0 |

## Booking ahead on the web

| ID | User story | Covers FR | Use case | Priority |
|---|---|---|---|---|
| US-010 | **As a** family member planning the household's visit, **I want** to pick a date and time slot from home the night before, **because** it cuts what I have to do at the hospital down to a single action. | 025, 026 | uc-dat-lich-web | P0 |
| US-011 | **As a** family member registering for others, **I want** to keep my relatives' records saved in my account, **because** re-entering four people's details on every visit is wasted effort. | 023, 024 | uc-dat-lich-web | P0 |
| US-012 | **As a** family member who paid in advance, **I want** to cancel a booking and know when the refund will arrive, **because** our plans change with the weather and the state of the roads. | 027 | uc-dat-lich-web | P1 |
| US-013 | **As a** patient who booked ahead, **I want** a single scan to produce my ticket, **because** otherwise booking ahead was pointless. | 028 | uc-checkin-lich-hen | P0 |
| US-014 | **As a** patient arriving later than my appointment time, **I want** to still be seen the same day without paying twice, **because** riding 20 km by motorbike from a mountain commune is not always predictable. | 029 | uc-checkin-lich-hen | P1 |

## When the system cannot cope

| ID | User story | Covers FR | Use case | Priority |
|---|---|---|---|---|
| US-009 | **As a** patient using the machine when it fails, **I want** to still leave holding a ticket and know where to take it, **because** I should not go home empty-handed or be left thinking I broke the machine. | 030, 031 | uc-cap-so-ngoai-tuyen | P0 |

## Reception staff

| ID | User story | Covers FR | Use case | Priority |
|---|---|---|---|---|
| US-015 | **As a** reception staff member, **I want** to open the case the kiosk routed to me together with the data it already read, **because** I should not make the patient repeat everything while a queue waits in front of me. | 032, 033 | uc-xu-ly-ca-ngoai-le | P1 |
| US-016 | **As a** cashier at the desk, **I want** to take the cash and activate the exact ticket the kiosk already printed, **because** the patient should not re-enter anything and the time of payment must be recorded correctly. | 034, 018 | uc-xu-ly-ca-ngoai-le | P1 |
| US-017 | **As a** reception staff member, **I want** to put a patient back in the queue after they missed their call, **because** they should not have to start the whole process over again. | 036 | uc-xu-ly-ca-ngoai-le | P1 |
| US-018 | *(enabler)* **As a** reception staff member, **I want** each registration to create exactly one record in the hospital system, **because** duplicate records corrupt the insurance assessment data. | 038, 039 | several | P0 |

## Stories that need refinement before development

Six stories depend on open questions that are not yet settled. They are drafted but should not go into a sprint as they stand.

| ID | Blocked by | Open question |
|---|---|---|
| US-002 | OQ-3 | The visual symptom catalogue has not been reviewed and approved by the hospital's clinical board. Without it the symptom screen cannot be designed. |
| US-004 | OQ-9 | It is not confirmed whether Social Insurance provides an electronic referral lookup channel to receiving facilities. This decides whether branch C1 is feasible at all. |
| US-012 | OQ-11 | Who in the finance department approves refunds, and what the internal approval deadline is, is unknown. Without it no timeline can be promised to the user. |
| US-015 | OQ-1 | The detailed functions of the reception staff screen have not been settled. |
| US-017 | OQ-2 | The rule for re-queueing a patient who missed their call has not been settled — how many cases they are placed behind. |
| US-018 | OQ-7 | Which hospital management system is in use, and whether it already exposes an interface for kiosk registrations, is unconfirmed. |

Open questions are canonical in `srs/kiosk-registration-spec.md` Section 12.

## Tracking

| ID | Status | Jira | Updated |
|---|---|---|---|
| US-001 | draft | — | 2026-11-14 |
| US-002 | draft | — | 2026-11-14 |
| US-003 | draft | — | 2026-11-14 |
| US-004 | draft | — | 2026-11-14 |
| US-005 | draft | — | 2026-11-14 |
| US-006 | draft | — | 2026-11-14 |
| US-007 | draft | — | 2026-11-14 |
| US-008 | draft | — | 2026-11-14 |
| US-009 | draft | — | 2026-11-14 |
| US-010 | draft | — | 2026-11-14 |
| US-011 | draft | — | 2026-11-14 |
| US-012 | draft | — | 2026-11-14 |
| US-013 | draft | — | 2026-11-14 |
| US-014 | draft | — | 2026-11-14 |
| US-015 | draft | — | 2026-11-14 |
| US-016 | draft | — | 2026-11-14 |
| US-017 | draft | — | 2026-11-14 |
| US-018 | draft | — | 2026-11-14 |

**Status values:** `draft` · `in-review` · `revisions` · `approved` · `shipped` · `stale`.
**FR references** are abbreviated — the full form is `FR-kiosk-registration-001`.

## Upstream

- [[docs/kiosk-registration/srs/kiosk-registration-spec.md|SRS spec]] — functional requirements, business rules, error matrix
- [[docs/kiosk-registration/usecases/kiosk-registration-usecase-index.md|Use cases index]] — traceability matrix
- [[docs/kiosk-registration/kiosk-registration-urd-en.md|Usability Requirements Document]] — user groups and task scenarios

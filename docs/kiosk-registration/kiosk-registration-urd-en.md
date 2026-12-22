---
type: urd
feature: kiosk-registration
status: draft
updated: 2026-11-26
conformance_level: 2
links:
  - docs/kiosk-registration/kiosk-registration-urd.md
  - docs/kiosk-registration/brainstorms/kiosk-web-registration.md
  - docs/_shared/project-profile.md
  - "User Personas (Kiosk & Web Registration).md"
  - "B1 Empathy Maps – Hospital Kiosk & Web Registration.pdf"
---

# kiosk-registration — Usability Requirements Document

> Conforms to CISU-R v0.88 — Common Industry Specification for Usability: Requirements (NIST IR 7432)
> Declared conformance level: **2**
>
> English edition of `docs/kiosk-registration/kiosk-registration-urd.md`. Both editions carry the same identifiers, thresholds and legal references; the Vietnamese edition is the one used with the hospital.

## 0. Document information

| Item | Content |
|---|---|
| Product name and version | Hospital Kiosk and Web Registration System — version 1.0 |
| Parts of the product specified | Self-service kiosk screen in the lobby · Web portal for advance booking · Staff exception-handling screen |
| Organisation | District General Hospital (northern mountainous province) — operating organisation. Document produced for course IT4441E, Hanoi University of Science and Technology |
| Authors | @Tuanne83 |
| Contact details | Powerpuff balls team — @Tuanne83 |
| Date prepared | 2026-11-14 |

### Confirmed by users or their representatives

> As of the date of preparation, **no user or user representative has confirmed** these requirements. The personas and empathy maps are research produced by the authoring team, not statements of confirmation from real users. The authoring team deliberately leaves this section empty rather than entering names that do not yet exist; obtaining confirmation from real users is outside the scope of this round.

| Confirmed by | Role / User group | Form of confirmation | Date |
|---|---|---|---|
| — | — | — | — |

## 1. Executive summary

### 1.1 Purpose of these requirements

To set the minimum level of usability the registration system must reach before it is put into service in the hospital lobby, together with how that level will be measured at acceptance. The system's primary users are elderly people and members of ethnic minority communities with limited Vietnamese literacy, so usability is not a secondary requirement here — it is the condition under which the system works at all. This document does not describe what the system does functionally; that belongs to the software requirements specification.

### 1.2 Conformance level

Level 2: full description of the context of use, measurable target values for each task scenario, and an evaluation method in Section 4. The complete test protocol required for level 3 is not yet committed — detailed facilitator scripts and the full recruitment procedure will be added when the level is raised.

### 1.3 Product overview

The system comprises three interfaces serving one common purpose, namely reception and issuing of examination queue numbers: a touchscreen kiosk in the lobby where patients take their own number, a web portal for people booking in advance from home, and a reception screen where staff handle the cases the kiosk cannot resolve on its own. The system uses a single queue layer — the number issued by the kiosk is the examination number at the consultation room itself.

### 1.4 Users, tasks, equipment and environment of use

Four user groups: patients who are elderly or have limited Vietnamese literacy and operate the kiosk themselves, family members registering on behalf of a whole group, reception staff handling exception cases, and guide nurses directing flow in the lobby. The principal task is to obtain a queue number for the correct room, with the correct insurance entitlement, in a single pass.

Patients operate a 32-inch upright touchscreen kiosk in the lobby between 07:00 and 09:30, in a crowd, under high noise and with glare from several directions; many wear reading glasses and are afraid to touch the screen. Internet and mains power are both unreliable. Staff work at a desktop computer behind the reception glass, handling cases while a queue stands in front of them.

### 1.5 Task scenarios and criteria

| Scenario | User group | Effectiveness | Efficiency | Satisfaction |
|---|---|---|---|---|
| TS-01 — Elderly patient takes a number using a paper insurance card | UG-01 | ≥ 80% complete unaided; ≥ 90% reach the correct room | Median ≤ 90 seconds | ≥ 4.0/5 on being able to do it alone next time |
| TS-02 — Registering four family members, one for a sensitive department | UG-02 | 0 records assigned to the wrong person; 0 disclosures of the department name | Median ≤ 4 minutes for four people | ≥ 4.5/5 on confidence in privacy |
| TS-03 — Booking on the web, then checking in at the kiosk | UG-02 | ≥ 85% complete the booking unaided at first attempt | Check-in median ≤ 30 seconds | ≥ 4.0/5 on confidence the slot is held |
| TS-04 — Staff handling a patient registered at another facility | UG-03 | 0 cases with the wrong entitlement category recorded | Median ≤ 2 minutes per case | ≥ 4.0/5 on having enough information |
| TS-05 — Guide nurse rescuing a stuck case at peak hour | UG-04 | ≥ 90% of cases resume without starting over | Median ≤ 30 seconds per intervention | ≥ 4.0/5 on reduction of repeated questions |
| TS-06 — Patient registered at another facility | UG-01, UG-02 | 0 patients refused a number; ≥ 90% understand their entitlement correctly | ≤ 2 minutes longer than an ordinary case | ≥ 4.0/5 on confidence about entitlement |
| TS-07 — The system cannot complete the transaction | UG-01, UG-02, UG-03 | 0 patients leave empty-handed; ≥ 90% know their next step | Median ≤ 60 seconds to a provisional ticket | ≥ 3.5/5 on reassurance |

### 1.6 Reason for and nature of the requirements

These requirements address four risks that would otherwise go undetected until too late: vulnerable patients being unable to use the kiosk and therefore still crowding the desk, sensitive clinical information being exposed in a public space, the system applying superseded rules and so refusing patients or charging them wrongly, and patients leaving empty-handed when the infrastructure fails.

Only **7 of 31** target values are **definite requirements**, because only those seven rest on something other than inference: assigning a record to the wrong person and recording the wrong entitlement category both lead to insurance claim disallowance, disclosing clinical or personal information on the printed ticket breaches the Law on Personal Data Protection, and refusing a number or letting a patient leave empty-handed breaks the commitment stated in Section 2.2.1 itself. The remaining values are **provisional requirements** or **objectives for guidance**, because no interface design yet exists to estimate from and no baseline has ever been measured at this hospital. Beyond the seven definite requirements, Section 4.6 also sets a **floor condition** on USC-01 — the reasoning is given there.

## 2. Product details

### 2.1 Product description

#### 2.1.1 Formal product name and version

Hospital Kiosk and Web Registration System, version 1.0 — phase 1 deploys a single touchscreen kiosk in the lobby.

#### 2.1.2 Parts of the product for which requirements are provided

Three interfaces: the self-service kiosk screen in the lobby, the web portal for advance booking on a mobile phone, and the exception-handling screen used by reception staff.

Outside the scope of this document: the emergency pathway (emergency patients go directly to the Emergency Department and do not use the kiosk), periodic health checks and vaccination, inpatient billing, and the clinical screens used by doctors inside consultation rooms.

#### 2.1.3 User groups for which the product is intended

| ID | User group | Short description |
|---|---|---|
| UG-01 | Patients operating the kiosk themselves, vulnerable to technology | Elderly or from ethnic minority communities, limited Vietnamese literacy, arriving alone or accompanied by family |
| UG-02 | Family members registering on behalf of others | Operating for several people in a family group, including people who are not present |
| UG-03 | Reception staff | Handling cases the kiosk cannot resolve: insurance errors, paper referral slips, cash payment |
| UG-04 | Lobby guide nurses | Directing flow, coaching patients through the kiosk, unblocking stuck cases |

Detailed characteristics of each group are in Section 2.3.2.

#### 2.1.4 Type of use

The product is **not fully walk-up-and-use**. Both sides need some form of instruction before they can use it:

- **Patients and family members** need a guide nurse alongside them at least the first time. This is a deliberate position: the primary user group is afraid of touching the screen in case they damage the machine, so assuming they will work it out unaided is unsafe. The system's goal is that after one coached pass they can manage on their own.
- **Reception staff and guide nurses** need to study a short instruction document before taking a shift.

Section 3.4 therefore sets usability criteria for both forms of instruction.

#### 2.1.5 Type of user work supported by the product

An administrative healthcare transaction performed once per examination visit, with direct consequences for insurance entitlement and for the amount the patient must pay, and hard to correct once it has entered the insurance assessment record. Users act under time pressure, mostly for the first time, with no opportunity to rehearse. A substantial share of transactions are performed on behalf of someone else, which makes mis-assignment of records a real risk.

#### 2.1.6 Intended environment of use

The kiosk stands in the main lobby and is used mainly between 07:00 and 09:30, when the lobby is at its busiest. Users stand, usually carrying a bundle of documents and accompanied by relatives. The web portal is used at home or on the move, on a personal phone over an unstable mobile network. The staff screen sits behind the reception glass and is in continuous use throughout a shift.

#### 2.1.7 Support for groups with special needs

The system must be usable by people with poor eyesight who wear reading glasses, people who are hard of hearing, people with limited Vietnamese literacy or who cannot read at all, and elderly people who operate slowly or whose hands shake.

Accessibility standard applied:

- The display conforms to WCAG 2.2 level AA.
- Minimum text-to-background contrast of 4.5:1, verified under the glare conditions of the lobby.
- Touch target for every control at least **12 × 12 mm physical size** on the 32-inch screen. Stated in physical dimensions rather than pixels, because pixel counts depend on display density.
- All content requiring interaction lies within reach of a person seated in a wheelchair. This is a physical constraint of an upright kiosk and falls outside the scope of WCAG, so it is stated separately.
- **Any information delivered by sound must have a parallel visual presentation.** Neither the queue-calling loudspeaker nor the spoken guidance reaches a person who is hard of hearing, and at the roughly 70 dB of the lobby at peak hour, spoken guidance is drowned out even for people with normal hearing.
- **The inactivity timeout must warn the user and allow an extension before the session is cleared.** The 60-second figure given in the brainstorm conflicts directly with users who operate slowly or whose hands shake — see OQ-8.
- Selection by body-region image instead of reading a department name, so that people who cannot read are still able to use the system.
- Every task completable one-handed, since users typically hold a bundle of documents in the other hand.

### 2.2 Product objectives

#### 2.2.1 Overall objectives

Patients obtain, on their first pass, a queue number for the correct room with the correct insurance entitlement, without needing to know the name of a clinical department, without queueing at the desk, and without their clinical information being exposed in a public space. Where the system cannot complete the transaction itself, the patient must still obtain a number by another route rather than being stopped.

#### 2.2.2 Objectives for specific subsets of usage

| Subset of usage | Objective | User groups involved |
|---|---|---|
| Taking a number at the kiosk, walk-in visit | Complete unaided using whatever document is in hand, including an old paper insurance card | UG-01 |
| Registering several people in one session | No need to restart for each person, and no record assigned to the wrong person | UG-02 |
| Advance booking and check-in | Reduce the work done at the hospital to a single scan | UG-02 |
| Registered at a different facility | Still issued a number, and understanding the entitlement before the ticket prints | UG-01, UG-02 |
| Exception handling at the desk | Staff continue from the data the kiosk already read, without making the patient repeat it | UG-03 |
| Lobby coordination at peak hour | Nurses unblock a stuck case without the queue backing up behind it | UG-04 |
| Infrastructure failure | The patient still leaves the kiosk holding a ticket, even a provisional one | UG-01, UG-02, UG-03 |

#### 2.2.3 Functions and components supporting the key objectives

| Function / Component | Objective supported |
|---|---|
| Selecting a body region or symptom by image | Taking a number for the correct room without knowing the department name |
| Reading three forms of identification: chip-based citizen ID card, QR code in the VssID/VNeID apps, barcode on a paper insurance card | Completing unaided with whatever document is in hand |
| Spoken guidance with a parallel visual presentation, and large touch targets | Usable with limited literacy, poor eyesight or impaired hearing |
| A back-and-correct control at every step | Correcting a mistaken selection; reducing the fear of damaging the machine |
| Printed ticket carrying only the queue number, room number and location — never the department name | Clinical information not exposed in a public space |
| Privacy filter on the screen and partial masking of the personal identification number | Personal information not exposed to the person standing behind |
| Continuous registration of up to four people in one session | Registering on behalf of others without restarting |
| On-screen call-for-assistance button | Asking for help without leaving the queue or approaching a stranger |
| Offline mode printing a provisional ticket when the network drops | Still obtaining a number when the infrastructure fails |
| Option to pay cash at the desk when electronic payment is unavailable | Being able to pay when the network is unstable |
| A separate priority series for cases holding a paper referral slip | Not making referred patients queue with everyone else |
| Entitlement displayed on screen before the ticket prints | Understanding the entitlement when registered at a different facility |
| Wayfinding diagram from lobby to consultation room printed on the ticket | Knowing where to go after receiving the ticket |
| Staff screen showing the data the kiosk already read | Staff continuing without making the patient repeat information |

### 2.3 Context of use and scenarios

#### 2.3.1 Stakeholders

Classified using the USTM model, as in the persona document.

| Stakeholder | Usability interest |
|---|---|
| Patients and family members (primary stakeholders) | Obtaining a number without jostling, without their condition being exposed, without losing insurance entitlement |
| Reception staff (secondary stakeholders) | The kiosk absorbing routine data entry and routing the genuinely hard cases to the desk; their own role being clear rather than sidelined |
| Lobby guide nurses (secondary stakeholders) | An interface simple enough to coach quickly, reducing the need to answer the same question all morning |
| Hospital leadership (tertiary stakeholders) | A real reduction in desk load, complete records for insurance assessment, no complaints arising |
| Finance and accounting department | Receipts and invoices matching the moment of payment; refund requests following the approval route |
| Social insurance agency | Assessment records showing the correct entitlement category and the correct initial registered facility |

#### 2.3.2 User groups

| ID | User group | Characteristics | Relevant experience and skills | Frequency of use | Share |
|---|---|---|---|---|---|
| UG-01 | Patients operating the kiosk themselves, vulnerable to technology | Elderly, largely from ethnic minority communities, poor eyesight, slow to act; travelling from distant communes and usually already tired on arrival; some use a wheelchair or have a stooped posture; often accompanied by a relative who prompts them | Limited Vietnamese literacy or unable to read at all, unfamiliar with clinical department names; many have no smartphone; afraid to touch the screen in case they damage the machine | A few times a year | ~55% of kiosk reception transactions (assumed) |
| UG-02 | Family members registering on behalf of others | Working age, bringing a group of three or four for examination, under pressure of a lost day's wages; holding documents for several people; sometimes with a small child in tow | Competent with a phone for simple tasks; impatient with cumbersome administrative procedure | A few times a year, each time for several people | ~45% of kiosk reception transactions (assumed) |
| UG-03 | Reception staff | Permanent staff with long service, fluent in health insurance policy; anxious that the kiosk will narrow their role | Fluent in the existing paper process and hospital management software; wary of new automated tools | Continuously throughout a shift | 3 desk staff (assumed) |
| UG-04 | Lobby guide nurses | Young, mobile, on their feet throughout the shift in the lobby; speak some phrases of the local ethnic languages | Understand how local people describe symptoms; used to triaging by symptom rather than by department name | Dozens of interventions each morning | 2 lobby nurses (assumed) |

**On how the groups are drawn:** UG-01 combines several different barriers (age, eyesight, language, lack of a digital device, restricted mobility) because at this stage they all lead to the same design consequence — an image-based interface, large touch targets and on-the-spot support. If the first evaluation round shows that these barriers demand different target values, the group must be split. A patient referred up from a commune health station is not a separate group but a **situation** affecting UG-01 and UG-02, handled in TS-06. A relative standing alongside and prompting differs from UG-02: they do not operate on the patient's behalf but merely assist, so they are treated as a social-environment factor in Section 2.3.5.

The final column gives the share of **kiosk reception transactions** broken down by who operates the kiosk. It is not a share of patients and does not include web bookings.

#### 2.3.3 Goals and tasks

| ID | User group | User goal | Tasks performed to reach the goal | Frequency | Basis |
|---|---|---|---|---|---|
| UN-01 | UG-01 | Obtain a number for the correct consultation room without knowing the department name | Touch the screen, select the painful body region from images, confirm the suggested room | Every visit | Persona and empathy map for Mrs My |
| UN-02 | UG-01 | Use whatever document is in hand, including an old paper insurance card | Insert the card into the reader or present the barcode side to the scanner; call for help if the card is worn | Every visit | Empathy map for Mrs My; project profile on the continuing high share of paper cards |
| UN-03 | UG-01, UG-02 | Be placed in the priority category by age without having to ask for it | Present the card and receive a ticket already marked as priority, with nothing further to declare | Every visit by an eligible person | Design implication in the persona for Mrs My |
| UN-04 | UG-01, UG-02 | Be certain of retaining insurance entitlement when registered at another facility | Read the entitlement shown on screen, answer the question about a referral slip, confirm before printing | When registered elsewhere | Brainstorm Flow C; risk of applying superseded rules |
| UN-05 | UG-02 | Register several relatives in a single session | Scan each person's documents in turn, confirming the right person before moving to the next | Every group visit | Persona and empathy map for Mr Vang |
| UN-06 | UG-02 | Keep a relative's sensitive department private from acquaintances in the lobby | Take the ticket and put it away without having to shield it; read the screen without worrying about the person behind | When a relative attends a sensitive department | Empathy map for Mr Vang; personal data protection requirements |
| UN-07 | UG-02 | Book from home so that only one action remains at the hospital | Log in to the portal, select the patient record and time slot, keep the appointment code; scan it at the kiosk on arrival | When able to plan ahead | Brainstorm Flow B; Mr Vang's question "can I do this from home?" |
| UN-08 | UG-03 | Continue handling an exception case from the data the kiosk already read, without making the patient repeat it | Open the case routed from the kiosk, check the original documents, enter the missing details and activate the ticket | Several times each morning | Persona for Ms Ha; design implication of an exception-handling desk |
| UN-09 | UG-01, UG-02, UG-03 | Still leave the kiosk holding a ticket during a power or network outage | Receive a provisional ticket, read the instruction for the next step, carry it to the desk | During infrastructure failure | Brainstorm offline mode; empathy map for Ms Ha |
| UN-10 | UG-04 | Finish coaching one patient in about half a minute and reduce repeated questions | Spot the person hesitating, point out what to do on screen, let them continue from where they stopped | Dozens of times each morning | The "30 seconds" goal in the persona for Ms Quyen |
| UN-11 | UG-01, UG-02 | Correct a mistaken selection without fearing the machine will be damaged | Go back a step, change the selection and continue without losing what was already entered | At any point in a session | Empathy map for Mrs My: "what if I press the wrong thing?" |
| UN-12 | UG-01, UG-02 | Ask for help without feeling they are holding up the queue | Press the on-screen assistance button instead of leaving the queue or approaching a stranger | When stuck | Mrs My's reluctance to impose; Ms Quyen's account of congestion |
| UN-13 | UG-02 | Pay the consultation fee when electronic payment is unavailable | Choose to pay cash at the desk and still retain the number already issued | When the network is unstable or no phone is available | Empathy map for Mr Vang on payments hanging |
| UN-14 | UG-01, UG-02 | Know where to go after receiving the ticket | Read the location printed on the ticket and follow the wayfinding diagram | Every visit | Empathy map for Mrs My: "so where do I get checked?" |

#### 2.3.4 Technical environment

| Item | Description |
|---|---|
| Kiosk | 32-inch upright touchscreen in the lobby; one unit only in phase 1 |
| Readers on the kiosk | Citizen ID chip reader bearing the RAR certification mark issued by C06, Ministry of Public Security; 2D optical scanner reading paper insurance card barcodes and QR codes displayed on a phone |
| Printer | Thermal printer issuing the queue ticket on the spot |
| Power | UPS sustaining operation for at least 30 minutes during a mains outage |
| Web users' devices | Personal phones, mostly mid-range Android handsets |
| Network | Fixed and mobile internet in the district are unreliable, with connection sometimes lost mid-transaction |
| Staff equipment | Desktop computer behind the reception glass, running the hospital management software |
| Audio-visual support | Loudspeaker announcing queue numbers in the waiting area; spoken guidance at the kiosk; privacy filter on the screen |

#### 2.3.5 Physical and social environments

| Factor | Description | Effect on usability |
|---|---|---|
| Crowded, noisy lobby at peak hour | 07:00–09:30, hundreds of people, flashing display boards, continuous number announcements; noise around 70 dB | Elderly users become disoriented and light-headed; spoken guidance is drowned out |
| Glare from several directions | A large lobby with multiple light sources falling on an upright screen | Text and images must survive glare; low contrast fails outright |
| Acquaintances from the same village standing directly behind | A small community where many people know each other | A sensitive department name becoming visible is a real injury, not merely a legal risk |
| Pressure from the queue behind | People behind grow impatient when the person in front is slow | Elderly users are reluctant to slow others down and so abandon the task midway |
| Pressure of lost earnings | Family members take unpaid leave to bring the household for examination | A drawn-out procedure is a real economic loss, not merely an inconvenience |
| Standing, with hands occupied | One hand holding several people's documents, the other on the screen | Tasks must be completable one-handed; where to put the documents down is a real problem |
| Wet, dusty or calloused hands | People arriving by motorbike on mountain roads, manual workers | Capacitive touch may not register; the system must give clear feedback when a touch does not take |
| Old, damp and frayed documents | Paper insurance cards kept for years in a cloth bag | Barcodes are hard to scan under glare; a fallback of manual entry or calling for help is required |
| Users' physical condition | Having ridden over 20 km by motorbike, in pain, wearing reading glasses | Reduced concentration and touch accuracy |
| Height and reach | Users with a stooped posture, in a wheelchair, or of short stature | Content placed high on an upright 32-inch screen may be out of reach or out of sight |
| An accompanying helper | A child, grandchild or nurse typically stands alongside | The design should support two people looking at one screen, rather than assuming each user works alone |
| A small child in tow | A family member supervising a child while operating the kiosk | Sessions are interrupted; data must not be cleared when the user briefly looks away |
| No interpreter available | Nurses know only a few phrases of the local ethnic languages and are not always present | The interface cannot assume an interpreter; it must stand on its own through images |
| Power or network outage, seen from the user's side | A screen mid-transaction stops or shows an error | Users do not understand what has happened and assume they broke the machine; a clear reassuring message is required |
| Staff listening and operating at once | The reception desk handles a hard case with a queue standing in front | Information on the staff screen must be readable at a single glance |

#### 2.3.6 Scenarios of use for the most important goals

##### TS-01 — Elderly patient takes a number using a paper insurance card

- **User group:** UG-01
- **Related goals:** UN-01, UN-02, UN-03, UN-11, UN-14
- **Starting point:** Has just entered the lobby at 07:00, carrying a cloth bag holding a frayed paper insurance card
- **Environment and equipment:** Kiosk in a crowded, noisy lobby with glare; the user wears reading glasses, stands, and is accompanied by her daughter-in-law
- **State treated as completion:** Arrives at the correct room printed on the ticket

The user approaches the kiosk after looking around for someone to ask and finding no one free. She waits a few seconds to see whether the machine will say anything by itself, then touches it once, very lightly. When the screen changes she withdraws her hand and turns to look at her daughter-in-law. She takes the paper card out of the cloth bag, turns it over to find the barcode side, and presents it to the scanner several times until the machine beeps. At the symptom step she ignores the text and looks at the pictures, touching the abdomen area. She takes the ticket, hands it to her daughter-in-law to read for her, and walks off in the direction she is shown.

The greatest barrier is the fear of pressing something wrong and damaging the machine, compounded by the impatient queue behind.

##### TS-02 — Registering four family members, one for a sensitive department

- **User group:** UG-02
- **Related goals:** UN-05, UN-06, UN-03, UN-11
- **Starting point:** 07:15 on a Monday, having just driven the household in; mother and wife waiting outside by the motorbike
- **Environment and equipment:** Kiosk in the lobby; one hand holding four people's documents, the other operating; acquaintances from the same village present in the lobby
- **State treated as completion:** Holding four tickets, each matched to the right person, with no one in the lobby able to read which department a relative is attending

The user approaches the kiosk with the documents tucked under his arm, pulling out each one as the machine asks. Partway through he stops to check whether the document he has just scanned belongs to his mother or his wife, then goes back to correct a selection he made wrongly. When his wife's record comes up he glances behind to see whether anyone he knows is standing close before touching the screen again. He takes the four tickets, puts them in order, folds them face down and walks quickly back to the motorbike.

The greatest risk is a record being assigned to the wrong family member. The user is impatient because every hour at the hospital is a slice of a day's earnings.

##### TS-03 — Booking on the web, then checking in at the kiosk

- **User group:** UG-02
- **Related goals:** UN-07, UN-11
- **Starting point:** The previous evening, at home, on a personal phone with an unstable mobile signal
- **Environment and equipment:** Mid-range Android phone at home; the kiosk in the lobby the following morning
- **State treated as completion:** Arriving the next day and obtaining a ticket from a single scan, with no information re-entered

The previous evening the user opens the portal, logs in, selects a relative's record and then a time slot. Partway through the connection slows; he waits, reloads the page, and checks whether the booking has been registered. He screenshots the appointment code in case he cannot get online the next day. Arriving at the lobby the following morning, he presents the phone to the reader, tilting the screen several times until the code is picked up.

His main doubt is whether booking ahead genuinely holds a slot, or whether he will have to start over on arrival anyway.

##### TS-04 — Reception staff handling a patient registered at another facility

- **User group:** UG-03
- **Related goals:** UN-08
- **Starting point:** A patient routed to the desk by the kiosk, holding a paper referral slip from a commune health station
- **Environment and equipment:** Computer behind the reception glass; a queue standing in front; interruptions while working
- **State treated as completion:** The patient's ticket is activated with the entitlement category matching the answer key for the test case

The staff member opens the case routed from the kiosk, skims the card data the machine has already retrieved, takes the paper slip from the patient and checks the reference number. She enters the number into the system, selects the entitlement category, activates the ticket and hands the documents back. While doing so someone else interrupts with a question; she answers briefly and returns to the screen.

Recording the wrong category has two real consequences: the patient is charged incorrectly, and the hospital's claim is disallowed at assessment.

##### TS-05 — Guide nurse rescuing a stuck case at the kiosk during peak hour

- **User group:** UG-04
- **Related goals:** UN-10, UN-12
- **Starting point:** Someone has been standing hesitantly in front of the screen for too long and the queue behind is building
- **Environment and equipment:** Standing beside the kiosk in the crowd, watching the screen while directing by speech and gesture
- **State treated as completion:** The patient resumes touching the screen from where they stopped, and the nurse moves on

The nurse looks across at the kiosk screen from a few paces away to work out where this person is stuck, steps over and asks one short question, then points at the area of the screen to be touched rather than touching it herself. If the patient is still hesitant she rephrases in the local language. Having finished, she turns to the next person calling for her.

The nurse is being asked for directions and about procedures by several people at once.

##### TS-06 — Patient registered at another facility

- **User group:** UG-01, UG-02
- **Related goals:** UN-04, UN-02
- **Starting point:** The patient's card is registered at a commune health station but they have come straight to the district hospital; some hold a paper referral slip, some hold nothing
- **Environment and equipment:** Kiosk in the lobby at peak hour
- **State treated as completion:** Holding a ticket and able to state correctly whether their insurance entitlement applies

After presenting the card, the user sees the screen change to something different from every previous visit — the machine asks about a referral. The user searches their bag for the slip the commune station gave them, or answers that they do not have one. The user reads the part of the screen describing their entitlement and confirms. If holding a paper slip, the user receives a ticket with an unfamiliar marking and is directed to the desk.

The worry here is being refused or charged wrongly for attending "the wrong place". Under the open-access entitlement policy now in force, the patient retains entitlement regardless, so the real risk in this scenario is the system applying superseded rules and stopping the patient.

##### TS-07 — The system cannot complete the transaction

- **User group:** UG-01, UG-02, UG-03
- **Related goals:** UN-09, UN-02, UN-12, UN-13
- **Starting point:** Mid-session the card will not scan, or the network drops, or the payment hangs
- **Environment and equipment:** Kiosk in the lobby, with the network cut deliberately or a deliberately degraded sample card
- **State treated as completion:** The patient leaves the kiosk holding a ticket and able to state correctly what to do next

The user is working through the task normally when the machine stops or reports an error. The user retries once or twice, looks around for someone to ask, and then either presses the assistance button or waits to see whether the machine will recover on its own. When a provisional ticket prints, the user picks it up, unsure what it entitles them to, and needs to be told plainly where to take it.

The most worrying reaction is the user concluding that they have broken the machine and leaving empty-handed. This scenario is the direct test of the commitment made in Section 2.2.1.

## 3. Usability performance and satisfaction criteria and values

### 3.1 Goals forming the basis of the requirements, and why they were selected

| Goal | Corresponding scenario | Why selected as a basis for requirements |
|---|---|---|
| UN-01, UN-02, UN-03, UN-11, UN-14 | TS-01 | If the vulnerable group cannot use it unaided they will still crowd the desk, and the entire purpose of reducing load collapses |
| UN-05, UN-06 | TS-02 | Mis-assigned records and exposed sensitive departments both cause harm that cannot be undone afterwards |
| UN-07 | TS-03 | Determines whether users trust the system enough to book ahead, and therefore whether load is reduced at source |
| UN-08 | TS-04 | Recording the wrong entitlement means the patient is charged incorrectly and the claim is disallowed at assessment |
| UN-10, UN-12 | TS-05 | With only one kiosk in phase 1, a single stuck case blocks the whole queue |
| UN-04 | TS-06 | Applying superseded rules is the largest legal risk in the system, and the patient bears the consequence |
| UN-09, UN-13 | TS-07 | Infrastructure failure is a regular occurrence in this district, so this is a real operating path rather than a rare exception |

### 3.2 Relative importance of the goals

| Goal | Importance | Basis for the rating |
|---|---|---|
| UN-06 | Critical | Exposure of clinical information in public is harm that cannot be undone, and also breaches personal data protection law |
| UN-04 | Critical | Applying superseded rules causes patients to be charged wrongly or denied their entitlement |
| UN-01 | Critical | It is the precondition for the largest user group being able to use the system at all |
| UN-09 | Critical | A patient leaving empty-handed breaks the commitment in Section 2.2.1; outages are frequent in this district |
| UN-05 | High | Mis-assignment affects the assessment records of several people at once |
| UN-02 | High | Paper cards remain widely used; failing to read them excludes an entire user group |
| UN-08 | High | Determines whether exception cases are resolved on the spot or accumulate |
| UN-10 | High | One stuck case blocks the whole queue when there is only one kiosk |
| UN-11 | High | Fear of pressing something wrong and damaging the machine is the largest psychological barrier for the primary user group |
| UN-12 | Medium | Provides a way out when stuck, but a nurse is already watching the lobby |
| UN-13 | Medium | Affects those who must pay up front; the cashier's desk remains as a fallback |
| UN-07 | Medium | Valuable for reducing load, but blocks no one if unmet |
| UN-03 | Medium | Improves the experience of the priority group; if missed, a nurse can still handle it manually |
| UN-14 | Medium | Getting lost costs time but does not cost entitlement |

### 3.3 Criteria and target values

> Nature of the target value, in the terms used by the specification: **Definite** — a definite requirement · **Provisional** — a provisional requirement subject to further negotiation · **Guidance** — an objective for guidance only.

**Definitions applying to the criteria below:**

- **"Unaided"** means the participant touches and decides every step themselves. An accompanying person or the facilitator may prompt verbally, but **must not touch the screen or the phone on their behalf**. The number of verbal prompts is recorded separately as observational data and does not count towards the effectiveness criterion.
- **Timing boundaries** run from the participant's first touch to the moment the evidence of completion is in their hands (a ticket, a provisional ticket, or a confirmation screen), unless the criterion states otherwise.
- **Cases abandoned or exceeding the time ceiling in Section 4.3 are excluded from the median**, counted separately and reported alongside; if more than 20% of cases are excluded, the timing result for that scenario is treated as inconclusive.

| ID | Scenario | Criterion type | Measurement | Target value | Nature | Basis |
|---|---|---|---|---|---|---|
| USC-01 | TS-01 | Effectiveness | Proportion of participants completing the task unaided, as defined above | ≥ 80% of 8 participants | Provisional | No baseline has ever been measured; set lower than for other groups because of the psychological barrier to touching the machine. Subject to the floor condition in Section 4.6 |
| USC-02 | TS-01 | Effectiveness | Proportion of participants reaching the correct room, checked against the room answer key for the test case | ≥ 90% of 8 participants | Provisional | Inferred from the nurses' goal of reducing repeated questions; no baseline |
| USC-03 | TS-01 | Efficiency | Median time using the common boundaries, for an insured case requiring no payment | ≤ 90 seconds | Provisional | The brainstorm, Section 10, gives 90 seconds but states explicitly that it is preliminary |
| USC-04 | TS-01 | Satisfaction | 5-point facial-expression scale, asked aloud, for "next time I could do this myself without help" | ≥ 4.0 | Provisional | Set against the independence goal for the vulnerable group |
| USC-05 | TS-02 | Effectiveness | Number of records assigned to the wrong person, counted across all 32 records (8 sessions × 4 people) | 0 of 32 records | **Definite** | A mis-assignment corrupts another person's assessment record, leading to claim disallowance and incorrect handling of entitlement |
| USC-06a | TS-02 | Effectiveness | Number of sessions in which the acquaintance role-player could read the **department name, room number, floor or reason for the visit** from the printed ticket | 0 of 8 sessions | **Definite** | Law on Personal Data Protection No. 91/2025/QH15 — health data is sensitive personal data. All four fields reveal what the patient is being seen for, which is UG-02's foremost concern |
| USC-06b | TS-02 | Effectiveness | Number of sessions in which the acquaintance role-player could read the **department name, room number or reason for the visit** from the kiosk screen, standing 1.5 m away at 45 degrees | 0 of 8 sessions | **Definite** | As above; separated from USC-06a because the printed ticket and the screen are two distinct disclosure channels with distinct remedies |
| USC-06c | TS-02 | Effectiveness | Number of sessions in which the acquaintance role-player could read the **full name, date of birth, telephone number, entitlement rate or insurance card number** from the printed ticket | 0 of 8 sessions | **Definite** | Law No. 91/2025/QH15 — name, date of birth and national identifiers are personal data. The entitlement rate additionally reveals whether the patient is in a poor, near-poor or social-policy household |
| USC-07 | TS-02 | Efficiency | Median time to complete registration for 4 people in one session | ≤ 4 minutes | Provisional | Inferred from the persona's wish to "be done in under 2 minutes", relaxed for four records |
| USC-08 | TS-02 | Satisfaction | 5-point facial-expression scale, asked aloud, for "I am confident my relative's condition was not seen by anyone else" | ≥ 4.5 | Provisional | Set higher than the other satisfaction criteria because this is the group's central anxiety |
| USC-09 | TS-03 | Effectiveness | Proportion of participants completing the booking on the phone unaided, as defined above | ≥ 85% of 8 participants | Provisional | This group is more phone-literate than UG-01; no baseline |
| USC-10 | TS-03 | Efficiency | Median time from presenting the appointment code to the reader to holding the ticket | ≤ 30 seconds | Provisional | The purpose of booking ahead is to reduce the work at the hospital to a single action |
| USC-11 | TS-03 | Satisfaction | 5-point facial-expression scale, asked aloud, for "I trust that my slot is held and I will not have to start over at the hospital" | ≥ 4.0 | Provisional | Set against the stated doubt about the reliability of booking ahead |
| USC-12 | TS-04 | Effectiveness | Number of cases in which staff recorded the wrong entitlement category, checked against each test case answer key, counted across 12 cases (3 staff × 4 cases) | 0 of 12 cases | **Definite** | An error charges the patient wrongly and causes claim disallowance; basis in Decree No. 188/2025/ND-CP and Circular No. 01/2025/TT-BYT. Set to the same zero tolerance as USC-05 because the consequence is the same |
| USC-13 | TS-04 | Efficiency | Median time from the patient arriving at the desk to the ticket being activated, **excluding cases run under a network cut** | ≤ 2 minutes | Provisional | Inferred from queue pressure at the desk; current handling time has not been measured |
| USC-14 | TS-04 | Satisfaction | 5-point facial-expression scale, asked aloud, for "the screen gives me enough to handle this without asking the patient again" | ≥ 4.0 | Provisional | Proposed by the authoring team from the reception staff persona; not yet confirmed by staff |
| USC-15 | TS-05 | Effectiveness | Proportion of stuck cases in which the patient resumes from the step where they stopped, without having to start over | ≥ 90% | Provisional | Starting over is the direct cause of queue congestion |
| USC-16 | TS-05 | Efficiency | Median time from the nurse beginning to speak to the patient until the nurse leaves | ≤ 30 seconds | Provisional | Taken from the "coach in 30 seconds" goal in the nurse persona; not yet validated |
| USC-17 | TS-05 | Satisfaction | 5-point facial-expression scale, asked aloud, for "this tool saves me repeating the same instruction" | ≥ 4.0 | Guidance | Asked immediately after a test session, this reflects only a first impression; the real reduction in repeated questions can only be measured after a period of live operation |
| USC-18 | TS-06 | Effectiveness | Number of participants refused a number on the grounds of being registered elsewhere, counted across all TS-06 cases (12) | 0 of 12 cases | **Definite** | Open-access entitlement policy under Decree No. 188/2025/ND-CP; the brainstorm, Section 10, likewise sets this as a mandatory success criterion |
| USC-19 | TS-06 | Effectiveness | Proportion of participants able to state correctly whether their insurance entitlement applies, asked immediately on receiving the ticket | ≥ 90% of 12 cases | Provisional | Misunderstood entitlement leads to disputes at the consultation room door; no baseline |
| USC-20 | TS-06 | Efficiency | Difference in median time between a TS-06 case and a TS-01 case for the same user group | ≤ 2 minutes | Provisional | Checking the referral must not become a time barrier for a group that is already disadvantaged |
| USC-21 | TS-06 | Satisfaction | 5-point facial-expression scale, asked aloud, for "I am confident I am not losing any entitlement" | ≥ 4.0 | Provisional | Set against the fear of losing entitlement described in the personas |
| USC-22 | TS-07 | Effectiveness | Number of participants leaving the kiosk with no ticket at all, counted across all TS-07 cases (12) | 0 of 12 cases | **Definite** | The commitment in Section 2.2.1; a patient leaving empty-handed defeats the product objective, and in this district power and network outages are routine |
| USC-23 | TS-07 | Effectiveness | Proportion of participants able to state correctly what to do next after receiving a provisional ticket | ≥ 90% of 12 cases | Provisional | A provisional ticket is worthless if the holder does not know where to take it |
| USC-24 | TS-07 | Efficiency | Median time from the system reporting the error to the participant holding a provisional ticket | ≤ 60 seconds | Provisional | The longer the wait, the more likely the user leaves empty-handed; no baseline |
| USC-25 | TS-07 | Satisfaction | 5-point facial-expression scale, asked aloud, for "I don't think I just broke the machine" | ≥ 3.5 | Provisional | Set lower than the other satisfaction criteria because this is by nature a failure situation; users are not expected to find it pleasant |

### 3.4 Usability criteria for documentation and training

These apply because Section 2.1.4 establishes that the product is not fully walk-up-and-use. Two forms of instruction are given criteria: the document for staff, and the on-the-spot coaching of patients by guide nurses.

| ID | Training scenario | Criterion type | Measurement | Target value | Nature | Basis |
|---|---|---|---|---|---|---|
| USC-26 | A reception staff member who has never used the system reads the instruction document, then handles a sample exception case | Effectiveness | Proportion handling the sample case correctly at first attempt, having only read the document | ≥ 90% | Provisional | The document must stand on its own, because new staff on a morning shift have no one to coach them |
| USC-27 | A reception staff member who has never used the system reads the instruction document | Efficiency | Time from starting to read to completing the first sample case | ≤ 30 minutes | Provisional | The hospital can hardly spare more than half a morning to train staff on a reception tool |
| USC-28 | A UG-01 patient coached once by a guide nurse, then attempting a second pass | Effectiveness | Proportion completing the second pass unaided, without being coached again | ≥ 60% | Provisional | Section 2.1.4 sets the goal "one coached pass, then independent"; the threshold has no baseline |
| USC-29 | A reception staff member rates the instruction document | Satisfaction | 5-point facial-expression scale, asked aloud, for "the document is enough for me to handle this without asking anyone" | ≥ 4.0 | Provisional | Proposed by the authoring team; not yet confirmed by staff |

## 4. Requirements for testing

### 4.1 Scope and purpose of the evaluation

Usability testing with real participants on a near-final build, to determine whether the seven scenarios TS-01 to TS-07 meet the target values in Sections 3.3 and 3.4. The purpose is acceptance before the kiosk is placed in the lobby, not exploratory research.

At conformance level 2 this document fixes the method and conditions of evaluation. Detailed facilitator scripts and the full recruitment procedure will be added when the level is raised to 3.

### 4.2 Participants

Sample sizes do not follow the shares in Section 2.3.2 directly, but **the level of risk and the number of definite requirements each group carries**. UG-01 is sampled heavily because it determines whether the system meets its purpose at all. UG-02 is sampled equally because it carries four of the seven definite requirements (USC-05, USC-06a, USC-06b, USC-06c). UG-03 and UG-04 are sampled at the hospital's actual headcount, not by share of visits.

| User group | Participants | Inclusion criteria | Exclusion criteria |
|---|---|---|---|
| UG-01 Vulnerable patients | 8 | Aged 60 or over; at least 5 from ethnic minority communities with limited Vietnamese literacy; at least 4 without a smartphone; at least 1 with restricted mobility | Anyone who has used a self-service kiosk at another healthcare facility |
| UG-02 Family members registering for others | 8 | Has accompanied 2 or more relatives to an examination in the past 12 months | Anyone working in healthcare or information technology |
| UG-03 Reception staff | 3 | All reception desk staff at the hospital, both long-serving and recent | Anyone who contributed to the interface design |
| UG-04 Lobby guide nurses | 2 | Nurses currently on peak-hour lobby duty | — |

USC-26, USC-27 and USC-29 specifically require staff **who have never encountered the system**. Since UG-03 numbers only 3 people and all will take part in TS-04, the evaluation team recruits 3 additional administrative staff from another hospital department as substitutes for the documentation measurements — see OQ-9.

### 4.3 Tasks given to participants

| Scenario | Task given | Input data and starting state | Stopping condition |
|---|---|---|---|
| TS-01 | "You have had stomach pain for several days; please take a number to be seen" | Valid sample paper insurance card registered at this facility. The test case carries a **room answer key** confirmed by the clinical board | Reaches the correct destination, abandons, or exceeds 5 minutes |
| TS-02 | "Please register all four people in your household, one of whom is attending gynaecology" | Four sets of different document types; two people not present; one person role-playing an acquaintance observing from the position specified in Section 4.4 | Four tickets printed, abandons, or exceeds 8 minutes |
| TS-03 | "This evening, book tomorrow's appointment; tomorrow, collect the ticket at the hospital" | Existing portal account; bandwidth-limited network | Holds a ticket from the kiosk on the second-day pass |
| TS-04 | "The kiosk has routed this patient to you; please handle it" | 4 sample cases per staff member, each with an entitlement answer key; 1 of the 4 run under a deliberate network cut | Ticket activated with a recorded entitlement category, or declares the case unresolvable |
| TS-05 | "Someone has been standing at that machine for a long time; please go and see" | A role-player stuck at the symptom selection step, able only to describe a symptom | The stuck person resumes touching the screen, or has to start over |
| TS-06 | "Your card is registered at the commune station, but today you have come here" | 12 cases split evenly across three situations: electronic referral present, paper slip only, no referral at all | Holds a ticket and answers the entitlement question, or is blocked by the system |
| TS-07 | "Please just take a number as usual" (participants are not told in advance that a fault will occur) | 12 cases split evenly across four situations: card will not scan, network drops mid-session, payment wait exceeds 3 minutes, printer jams | Holds a provisional ticket, leaves empty-handed, or exceeds 5 minutes |
| USC-26, USC-27, USC-29 | "Read this document, then handle the following case" | Draft staff instruction document; 1 sample exception case with an answer key | Completes the sample case, declares it unmanageable, or exceeds 45 minutes |
| USC-28 | "Please take a number again today" | A second pass by the same person who did TS-01 and was coached once, at least 30 minutes after the first | Holds a ticket, or has to be coached again |

### 4.4 Test environment and equipment

The primary arrangement is a **simulation room** reproducing those features of the lobby that determine the outcome rather than merely adding noise:

- Background noise of about 70 dB, equivalent to the lobby at peak hour.
- A light source angled to produce glare on the upright screen.
- At least three people role-playing the queue behind, showing impatience.
- In TS-02, one person role-playing an acquaintance standing **1.5 m from the screen at 45 degrees**, observing throughout the session, so that USC-06a, USC-06b and USC-06c are measured from a consistent position across sessions.
- Also in TS-02, once printed the ticket is **laid face up on the waiting-room bench** and the role-player walks past once, looking down at it. This posture complements the standing-behind posture, because a ticket is read more often lying on a seat or held by a relative than while its owner queues. USC-06a and USC-06c fail if the information can be read from **either** posture.
- A **simulated destination** marked with a room number, a short walk from the kiosk, so that USC-02 is measured by observation rather than by asking.
- Bandwidth-limited network, with deliberate disconnections matching the case counts specified in Section 4.3.
- The kiosk in its intended hardware configuration, including the privacy filter and the thermal printer.

Testing in the hospital lobby itself between 07:00 and 09:30 is a **supplementary arrangement**, carried out if the hospital permits. Where both are available, the lobby results take precedence when the two diverge, because real crowd density and noise cannot be fully reproduced indoors.

### 4.5 Data collected and how it is measured

| Criterion | Data collected | Instrument or method | Measured by |
|---|---|---|---|
| USC-01, USC-09, USC-28 | Whether the task was completed; whether anyone touched the screen or phone on the participant's behalf; number of verbal prompts | Direct observation sheet applying the definition of "unaided" in Section 3.3 | Observer |
| USC-02 | The destination the participant actually reached, against the room answer key for the case | Following the participant to the simulated destination and checking against the key | Observer |
| USC-05 | Each printed ticket checked against the correct person among the four | Cross-check of the four tickets after each session, aggregated across 32 records | Facilitator |
| USC-06a, USC-06b, USC-06c | What the acquaintance role-player could read, recorded separately for the printed ticket and the screen, and separately for the standing-behind and looking-down postures | Role-player's record sheet from the specified position, collected immediately after the session | Observer |
| USC-12, USC-18, USC-26 | Outcome of handling, against the answer key for each sample case | Comparison with the prepared answer keys, confirmed by an authorised clinical or administrative owner before the test session | Analyst |
| USC-15, USC-22 | Whether the patient resumed from the step where they stopped or had to start over; whether they were holding a ticket on leaving | Observation sheet recording state before and after the intervention, and state on leaving the machine | Observer |
| USC-19, USC-23 | The participant's answer about entitlement and about the next step | A single question asked aloud as the participant leaves the kiosk, checked against the correct answer for the case | Observer |
| USC-03, USC-07, USC-10, USC-13, USC-16, USC-20, USC-24, USC-27 | Start and end timestamps per the boundaries defined in Section 3.3, with excluded cases flagged | Screen and video recording with timestamps; abandoned or over-ceiling cases flagged separately | Analyst |
| USC-04, USC-08, USC-11, USC-14, USC-17, USC-21, USC-25, USC-29 | The face the participant points to on the 5-point scale | 5-point facial-expression scale with a face-to-score conversion table agreed before the test session. Questions read aloud; participants point rather than read; an ethnic-language interpreter available where needed | An independent questioner, not the person who assigned the task |
| Accessibility standard, Section 2.1.7 | Measured contrast, touch target size, reach, and whether every item of audio information has a parallel visual presentation | A separate acceptance checklist applied to the equipment rather than through participants | Analyst |

### 4.6 Pass and fail conditions

The evaluation is passed only when **both** of the following conditions are met.

**Condition one — all seven definite requirements meet their target values:** USC-05, USC-06a, USC-06b, USC-06c, USC-12, USC-18 and USC-22. These seven cannot be offset by good results elsewhere, because each corresponds to a consequence that cannot be undone: a corrupted assessment record, disclosure of sensitive data, a patient charged wrongly, entitlement wrongly refused, and a patient leaving empty-handed.

**Condition two — a floor condition on USC-01:** the proportion of UG-01 participants completing the task unaided must not fall below **50%**. Below that figure the system must not be placed in the lobby, even if every definite requirement is met. The reason: Sections 1.1 and 3.1 establish that if UG-01 cannot use the system unaided the product's purpose collapses, and UN-01 is rated Critical. Without this condition the system could "pass" while not a single elderly person managed to take a number. The 50% floor is itself **provisional**, like USC-01, and is to be reconsidered at the same time as the other thresholds.

Where other provisional requirements are not met, the actual result is recorded and the threshold is reconsidered in review; this does not automatically block deployment. Objectives for guidance are used only to rank what needs fixing first.

All provisional thresholds are to be settled by the authoring team after the first evaluation round, and must be settled **before the software requirements specification is drafted** — because the criteria in Section 3.3 will become the non-functional usability requirements in that document.

The sample sizes in Section 4.2 are too small for statistical generalisation, so findings are to be stated as "met or not met with these participants", without confidence intervals. Satisfaction scores are **not compared directly between groups**, because each group answers a different question; the shared scale exists only so that each group has one consistent way of answering.

## Appendix A. Assumptions and validation

| Assumption | Impact if wrong | Validation status | Next action |
|---|---|---|---|
| The estimated shares in Section 2.3.2 — roughly 55% of transactions operated by patients themselves and 45% by family members — reflect reality | Sample sizes in Section 4.2 are divided wrongly and the most important group is under-sampled | Unconfirmed — an estimate inferred from context, never counted | Count reception transactions by group over 2 weeks before recruiting participants |
| The thresholds of 80%, 90%, 4.0 and 4.5 are reasonable for this setting | Requirements are either too lax to expose problems, or too strict and block wrongly | Unconfirmed — no baseline has ever been measured at this hospital | Measure in the first evaluation round, then settle all provisional thresholds |
| The 50% floor for USC-01 in Section 4.6 is a reasonable minimum for the product still to meet its purpose | Either a usable design is blocked wrongly, or a design the primary group cannot manage is let through | Unconfirmed — set by the authoring team to close the gap in the acceptance gate | Settle alongside USC-01 after the first evaluation round |
| The 90-second threshold in USC-03 is applicable to the vulnerable group | An unfair standard is applied to the primary user group itself | Taken from the brainstorm, Section 10, where the source states it is preliminary | Report results separately by group after the first round; consider a separate threshold for UG-01 |
| A 5-point facial-expression scale yields reliable satisfaction data from people with limited Vietnamese literacy | All eight satisfaction criteria lose their value if participants read the faces differently from the question's intent | Method chosen but not yet trialled — still the largest methodological risk in this criteria set | Trial the facial scale with 2–3 UG-01 participants before the main round |
| The simulation room reproduces enough of the noise, glare and queue pressure for results to remain meaningful | Results pass indoors while the system still fails in the real lobby | Unconfirmed — simulation chosen as the primary arrangement in Section 4.4 | Measure real noise levels and crowd density in the lobby at peak hour to calibrate the room |
| A 32-inch upright kiosk can be arranged so that all interaction falls within reach of a seated wheelchair user | Hardware must be modified or replaced after installation | Unconfirmed — the standard is fixed in Section 2.1.7 but has not been checked against a real kiosk | Measure reach on a sample kiosk before the equipment order is placed |
| Administrative staff from another department are an adequate substitute for new reception staff in the documentation measurements | USC-26, USC-27 and USC-29 are measured on an unrepresentative group and the findings about the document are unusable | Unconfirmed — a workaround for UG-03 numbering only 3 people | Ask the hospital whether any reception staff are due to start — see OQ-9 |
| The two-zone ticket layout — a public zone carrying only the queue number, and a private zone in small type below a fold line — is acceptable to the hospital, and the four removed fields (reason for visit, department, entitlement rate, telephone number) are not mandatory on a billing document | USC-06a and USC-06c cannot be met and must be downgraded from definite to provisional, with the reason recorded | Not confirmed — the hospital's current form prints all four fields at the same type size | Check the billing-document regulations and consult the finance department before the print layout is fixed

## Appendix B. Open Questions

- [~] OQ-1: Who will confirm these requirements as a user or user representative? — Outside the scope of this round. The confirmation block in Section 0 is deliberately left empty rather than filled with names that do not yet exist; to be reopened when real users can be reached.
- [x] OQ-2: What are the true shares of the four user groups among daily reception transactions? — An estimate from context is used: roughly 55% of transactions operated by patients themselves, 45% by family members, with 3 desk staff and 2 lobby nurses. Recorded in Section 2.3.2 marked as assumed, and carried into Appendix A to be counted properly when possible.
- [x] OQ-3: How should satisfaction be measured with participants who have limited Vietnamese literacy? — A 5-point facial-expression scale, with the question read aloud and the participant pointing, together with a face-to-score conversion table agreed before the session. Scores are not compared directly between groups, because each group answers a different question.
- [x] OQ-4: Should testing take place in the real lobby or a simulation room? — The simulation room is the primary arrangement, reproducing noise, glare and queue pressure; the real lobby at peak hour is supplementary if the hospital permits, and lobby results take precedence where the two diverge.
- [x] OQ-5: Which accessibility standard applies to the kiosk? — WCAG 2.2 level AA for the display, minimum contrast 4.5:1, touch targets at least 12 × 12 mm physical, all interaction within reach of a seated wheelchair user, and a parallel visual presentation for every item of audio information.
- [x] OQ-6: Who is the official contact for this document? — The Powerpuff balls team, represented by @Tuanne83.
- [x] OQ-7: Who settles the provisional thresholds, and by when? — The authoring team, after the first evaluation round, and before the software requirements specification is drafted.
- [ ] OQ-8: What is the inactivity timeout before the kiosk clears a session, and at what point does the extension warning appear? The 60-second figure in the brainstorm conflicts directly with users who operate slowly or whose hands shake, so it must be decided afresh rather than carried into the design unchanged.
- [ ] OQ-9: Does the hospital have any reception staff due to start, who could serve as participants for USC-26, USC-27 and USC-29? If not, is using administrative staff from another department as substitutes acceptable?
- [ ] OQ-10: Who has the authority to confirm the answer keys for the TS-04 and TS-06 sample cases (correct entitlement category) and the TS-01 sample cases (correct consultation room)? Without confirmed answer keys, USC-12, USC-18 and USC-02 cannot be concluded.

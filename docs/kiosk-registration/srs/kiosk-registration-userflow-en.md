---
type: srs-userflow
feature: kiosk-registration
updated: 2026-11-26
primary_device: desktop
stage: flow-approved
flow_approved_at: 2026-11-26
flow_hash: 8f02998a
---

# kiosk-registration — User Flow

> Primary device: **desktop 1024** (32-inch upright touch kiosk and reception staff workstation). Only the `web-booking` flow runs on **mobile 375** — family members booking ahead from home on their phones.
>
> Three properties below carry business meaning rather than drawing choices: **T9 returning to the exact interrupted step is the main path** (approximately 90% of stuck cases), while routing to the reception desk is the minority branch. **T10 feeds back into T8** — once a ticket is activated, the patient re-enters the normal queue flow; the desk is a detour rather than a dead end. **"Seen in the consultation room" lies outside the system boundary**, not a screen.

## 1. User Flow (Overall)

### Overview — Three Converging Routes

```mermaid
flowchart TD
    s0(["At home, before the visit day"]) --> f6["Flow: web-booking"]
    f6 --> s1(["Patient arrives at the hospital"])
    s1 --> d0{"Booked an appointment<br/>in advance?"}
    d0 -->|"booked ahead"| f7["Flow: appointment-checkin"]
    d0 -->|"walk-in, single patient"| f1["Flow: walk-in-registration"]
    d0 -->|"walk-in, family group"| f5["Flow: family-registration"]
    f1 --> f10["Flow: wayfinding-and-call"]
    f5 --> f10
    f7 --> f10
    f10 --> e1(["Seen in consultation room — outside system boundary"])
    f1 -.->|"patient stuck or kiosk error"| f8["Flow: help-and-resume"]
    f5 -.->|"patient stuck or kiosk error"| f8
    f7 -.->|"patient stuck or kiosk error"| f8
    f8 -->|"approx. 90 percent"| r1["Resume at the exact interrupted step<br/>of whichever flow was selected"]
    f8 -->|"approx. 10 percent"| f11["Flow: desk-exceptions"]
    r1 -.-> f1
    r1 -.-> f5
    r1 -.-> f7
    f1 -.->|"network or power outage"| f9["Flow: offline-fallback"]
    f5 -.->|"network or power outage"| f9
    f7 -.->|"network or power outage"| f9
    f9 --> f11
    f11 --> f10

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class f1,f5,f6,f7,f10,r1 happy
    class f9 error
    class f8,f11 edge
```

> The three sub-flows **symptom-routing**, **hi-entitlement**, and **payment** do not appear in the overview chart because they are not separate journeys — they open in place and return to the calling step, and are shared across four parent flows (`walk-in-registration`, `family-registration`, `web-booking`, `appointment-checkin`).

### Flow: walk-in-registration

> **Business purpose:** Issue a walk-in queue number for a single patient with no advance booking (T1).

```mermaid
flowchart TD
    n1["[1] kiosk-welcome<br/>Touch to start, choose language, enable voice, consent to data processing"] --> n2["[2] kiosk-identify<br/>Present document to reader"]
    n1 -.->|"declines personal data processing consent"| nc1["System cannot proceed without consent<br/>invite registration directly at reception desk"]
    n2 --> d1{"Document read<br/>successfully?"}
    d1 -->|"read OK"| n4["[4] kiosk-confirm-identity<br/>Confirm patient identity"]
    d1 -->|"read failed, first attempt"| n2
    d1 -->|"read failed, second attempt"| n3["[3] kiosk-identify-manual<br/>Manual ID entry via large keypad"]
    n3 --> d1a{"Valid format<br/>10, 12, or 15 characters?"}
    d1a -->|"invalid format - E-003"| n3
    d1a -->|"valid format"| d2{"Record<br/>found?"}
    d2 -->|"found"| n4
    d2 -->|"not found"| x1["Flow: help-and-resume"]
    n4 -->|"yes, this is me"| n5["[5] kiosk-priority<br/>Priority category, auto-detected or self-declared"]
    n4 -.->|"not me"| n2
    n5 -.->|"go back"| n4
    n5 --> s6["Sub-flow: symptom-routing"]
    s6 --> s5["Sub-flow: hi-entitlement"]
    s5 --> d3{"Upfront fee<br/>required?"}
    d3 -->|"covered by valid HI"| d3p{"Printer working<br/>normally?"}
    d3 -->|"on-demand service, no HI, or card not yet valid"| s7["Sub-flow: payment"]
    s7 --> n6["[6] ticket-printed<br/>Two-zone ticket printed with on-screen wayfinding map"]
    d3p -->|"printed OK"| n6
    d3p -->|"printer failure"| x4["Flow: offline-fallback"]
    n6 -->|"more relatives to register, under 4 people"| x2["Flow: family-registration"]
    n6 -->|"finished"| x3["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class n1,n2,n4,n5,n6 happy
    class x4 error
    class n3,x1,x2,nc1 edge
```

### Flow: symptom-routing

> **Business purpose:** Route to a consultation room based on symptoms, without requiring the patient to know clinical department names (T6). Sub-flow, shared by 4 parent flows.

```mermaid
flowchart TD
    m1["[7] symptom-who<br/>Who is the visit for: adult, child, pregnant woman"] --> m2["[8] symptom-body<br/>Touch the painful body area"]
    m2 -.->|"go back"| m1
    m2 --> m3["[9] symptom-pick<br/>Select main symptom, illustrated and read aloud"]
    m3 -.->|"go back"| m2
    m3 --> d4{"Is symptom<br/>clear enough?"}
    d4 -->|"clear"| d5{"Any danger<br/>signs present?"}
    d4 -->|"still ambiguous"| m4["[10] symptom-followup<br/>Yes or No follow-up question"]
    m4 -.->|"go back"| m3
    m4 --> d5
    d5 -->|"danger signs detected"| m5["[11] symptom-emergency<br/>Halt registration, direct to Emergency Dept, alert guide nurse"]
    d5 -->|"none"| m6["[12] room-suggested<br/>Suggested consultation room, room number and floor"]
    m3 -.->|"no matching symptom, default to General Internal Medicine"| m6
    m6 -->|"confirm room"| b1["Return to the active step of the calling flow"]
    m6 -.->|"choose again"| m2
    m5 -.->|"tapped by mistake, not an emergency"| m3
    m5 --> e2(["Guide nurse escorts to Emergency Dept — outside system boundary"])

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class m1,m2,m3,m6,b1 happy
    class m5 error
    class m4 edge
```

### Flow: hi-entitlement

> **Business purpose:** Check HI entitlement and referral status to determine whether an upfront consultation fee is due (T5). Sub-flow, shared by 4 parent flows.

```mermaid
flowchart TD
    h1["[13] hi-checking<br/>Querying HI gateway, progress visual and spoken please-wait prompt"] --> d6{"Gateway responds<br/>within 10 seconds?"}
    d6 -->|"no response after 10s - E-009"| h4["[16] hi-gateway-timeout<br/>Explain clearly, still issue number, verify HI at desk"]
    d6 -->|"responded"| d6a{"Card validity<br/>status?"}
    d6a -->|"card not yet effective - E-005"| h6["[44] hi-card-not-yet-valid<br/>Show effective start date, choose service visit or consult desk"]
    d6a -->|"card expired or suspended - E-006"| h7["[45] hi-card-expired<br/>Report expired status, switch to fee-paying or consult desk"]
    d6a -->|"personal details mismatch - E-007"| h8["[46] hi-identity-mismatch<br/>Report identity discrepancy, route to reception desk"]
    d6a -->|"card currently valid"| d7{"Registered at this<br/>hospital initially?"}
    d7 -->|"same facility"| h3["[15] hi-entitlement<br/>Plain-language entitlement result with icon and text label"]
    d7 -->|"different facility"| d7a{"Auto-query electronic referral<br/>on Social Insurance channel?"}
    d7a -->|"C1: valid e-referral within 10 working days"| h3
    d7a -->|"not found or expired - E-008"| h2["[14] hi-referral-ask<br/>Report e-referral not found, ask if holding paper referral slip"]
    h2 -->|"C3: no paper slip - open-access basic-level entitlement"| h3
    h2 -->|"C2: holding paper slip"| hd1["[53] kiosk-handoff-to-desk<br/>Explain reason, print desk-routing slip with barcode, show wayfinding"]
    h6 -->|"choose on-demand service visit"| b2["Return to the active step of the calling flow"]
    h6 -->|"go to desk for advice"| hd1
    h7 -->|"choose service visit with verification flag"| b2
    h7 -->|"go to reception desk"| hd1
    h8 --> hd1
    hd1 -->|"issue CT-xxx priority series or standard queue"| h5["Flow: desk-exceptions"]
    h3 --> b2
    h4 --> b2

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class h1,h3,b2 happy
    class h4,h7,h8 error
    class h2,h6,hd1,h5 edge
```

### Flow: payment

> **Business purpose:** Collect the upfront consultation fee for patients not covered by HI or visiting on an on-demand service basis (T7). Sub-flow, shared by 2 parent flows.

```mermaid
flowchart TD
    p1["[17] pay-method<br/>Total fee, HI share, patient share, choose payment method"] -->|"scan bank QR code"| p2["[18] pay-qr<br/>Scan dynamic QR, wait up to 3 minutes for confirmation"]
    p1 -->|"pay cash at reception desk"| p4["Print ticket awaiting cashier activation<br/>Flow: desk-exceptions"]
    p2 -.->|"network loss, QR code not showing"| p6["Flow: offline-fallback"]
    p2 --> d8{"Confirmed within<br/>3 minutes?"}
    d8 -->|"payment received"| d8p{"Ticket printer<br/>working properly?"}
    d8p -->|"printed OK"| b3["Return to the active step of the calling flow"]
    d8p -->|"paper jam after payment - E-010"| p5["[47] print-error-paid<br/>Assure payment is safe, display transaction code for desk reprint"]
    p5 --> p4
    d8 -->|"3-minute timeout - E-001"| p3["[19] pay-timeout<br/>QR code expired after 3 minutes, registration data preserved"]
    p3 -->|"request new QR code"| p2
    p3 -->|"switch to cash at reception desk"| p4
    p4 --> b3

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class p1,p2,b3 happy
    class p3,p5 error
    class p4,p6 edge
```

### Flow: family-registration

> **Business purpose:** Register an entire family group (2-4 people) in one session, combining payment and ticket printing (T2).

```mermaid
flowchart TD
    g0["[2] kiosk-identify<br/>Scan or enter document for each relative"] --> g1["[20] family-person-confirm<br/>Who this is: large name and birth year, mark if relative is absent"]
    g1 --> d9{"Correct person<br/>to register?"}
    d9 -->|"wrong card scanned, rescan"| g0
    d9 -->|"correct person, present"| sub1["Sub-flows: symptom-routing then hi-entitlement"]
    d9 -->|"correct person, marked absent - BR-017"| g1b["Reserve slot, skip symptom/HI check for absent relative"]
    sub1 --> g2["[21] family-add-or-finish<br/>Add another relative or finish"]
    g1b --> g2
    g2 -->|"add relative, under 4 people"| g0
    g2 -->|"4 people reached, block 5th person - E-012"| g3["[22] family-summary<br/>One line per person, name and room number, editable before printing"]
    g2 -->|"finish adding"| g3
    g3 -.->|"edit a line"| g1
    g3 -->|"confirm family list"| d9p{"Any member owes<br/>an upfront fee?"}
    d9p -->|"at least one member owes fee"| subp["Sub-flow: payment"]
    d9p -->|"all covered by HI upfront"| g4["[23] family-tickets-printed<br/>Two-zone tickets printed, ordered by call sequence"]
    subp --> g4
    g4 --> x4["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class g0,g1,g2,g3,g4 happy
    class sub1,subp,g1b edge
```

### Flow: web-booking

> **Business purpose:** Let a family member book an appointment remotely from home ahead of the visit day, choosing symptom/room, date/time, and visit type (T3).

```mermaid
flowchart TD
    w1["[24] web-login<br/>Log in with personal ID number, lock 15 min after 5 failed attempts"] -->|"no account yet"| w0["[48] web-register<br/>Register with personal ID number, consent to personal data processing"]
    w1 -->|"5th consecutive wrong password"| w12["[54] web-login-locked<br/>Login locked for 15 minutes, countdown shown"]
    w12 -->|"15 minutes elapsed"| w1
    w0 -->|"registration successful"| w2["[25] web-patient-pick<br/>Select patient profile"]
    w1 -->|"login successful"| w2
    w2 -->|"saved relative"| sub2["Sub-flows: symptom-routing then hi-entitlement"]
    w2 -->|"add new relative"| w3["[26] web-relative-add<br/>Add relative profile, guardian consent required if under 16"]
    w3 -.->|"go back"| w2
    w3 --> sub2
    sub2 --> w4["[27] web-slot-pick<br/>Choose date, open time slot for the suggested room, and HI or on-demand service visit type"]
    w4 -->|"no open time slot left on chosen date"| w4
    w4 -.->|"go back"| w2
    w4 --> d10{"Existing booking same day<br/>or quota exceeded - E-004?"}
    d10 -->|"duplicate or exceeds 1 HI or 2 service bookings - E-004"| w6["[29] web-booking-conflict<br/>Report quota or duplicate conflict, invite changing time slot"]
    d10 -->|"valid within quota"| d11{"Visit booking<br/>type?"}
    d11 -->|"HI visit: reserve slot, verify card at hospital"| w5["[28] web-booking-confirm<br/>Appointment code and QR code"]
    d11 -->|"service visit: upfront reservation payment required"| w9["[50] web-pay-qr<br/>Scan QR to pay consultation fee on web, 10-minute hold"]
    w9 --> d11p{"Paid within<br/>10 minutes?"}
    d11p -->|"paid within 10 minutes"| w5
    d11p -->|"10-minute timeout exceeded"| w10["[51] web-pay-timeout<br/>10-minute hold expired, temp booking cancelled and slot released"]
    w10 -->|"pick another time slot"| w4
    w6 -->|"pick another time slot"| w4
    w6 -->|"view existing bookings"| w7["[30] web-booking-list<br/>My appointments"]
    w5 --> w7
    w7 -->|"cancel booking"| w8["[31] web-cancel-refund<br/>Confirm cancellation: refund if 12h+ ahead, no refund if under 12h"]
    w8 --> w7
    w7 -->|"withdraw personal data consent"| w11["[49] web-privacy-withdraw<br/>Confirm withdrawal of personal data processing consent"]
    w11 --> w1
    w7 -->|"on visit day"| x5["Flow: appointment-checkin"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class w0,w1,w2,w4,w5,w7,w9 happy
    class w6,w10,w12 error
    class w3,w8,w11 edge
```

### Flow: appointment-checkin

> **Business purpose:** Check in at the kiosk for a patient with a pre-booked appointment, re-verify HI at the time of the visit, and print the queue number (T4).

```mermaid
flowchart TD
    c1["[32] checkin-scan<br/>Scan appointment QR code or type code manually"] --> d12{"Booking<br/>found?"}
    d12 -->|"not found or cancelled"| c4["[35] checkin-notfound<br/>Offer walk-in registration or call staff for help"]
    d12 -->|"found"| c2["[33] checkin-confirm<br/>Confirm patient name and appointment time"]
    c2 --> sub3["Sub-flow: hi-entitlement<br/>re-verify HI card validity at time of visit"]
    sub3 --> d13{"On time or late<br/>by at most 20 minutes?"}
    d13 -->|"on time or up to 20 minutes late"| c5["[6] ticket-printed<br/>Immediately print pre-assigned priority queue ticket"]
    d13 -->|"more than 20 minutes late - E-002"| c3["[34] checkin-late<br/>Cancel time priority, preserve prepaid fee, issue new walk-in number"]
    c3 --> c5
    c4 -->|"walk-in registration"| x6["Flow: walk-in-registration"]
    c4 -->|"call for help"| x7["Flow: help-and-resume"]
    c5 --> x8["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class c1,c2,c5 happy
    class c4 error
    class c3,sub3 edge
```

### Flow: help-and-resume

> **Business purpose:** Call a guide nurse when the patient is stuck or the kiosk fails, preserve the session, and resume at the exact interrupted step (T9).

```mermaid
flowchart TD
    k0["[52] kiosk-idle-warning<br/>Prompt: Do you need more time?"] -->|"touch Need more time"| b4["Resume at the exact interrupted step of the calling flow — approx. 90 percent of cases"]
    k0 -->|"no response after warning"| x0["Clear session data, return to kiosk-welcome"]
    k0 -->|"touch Call guide nurse"| k1["[36] help-requested<br/>Nurse is coming, please stay here, entered data preserved"]
    kAny(["Touch Call guide nurse — persistent button on every kiosk screen"]) --> k1
    k1 --> d14{"What is the<br/>cause?"}
    d14 -->|"patient unsure how to proceed"| k3["Guide nurse assists on the spot"]
    d14 -->|"kiosk or document error"| k2["[37] help-staff-mode<br/>Staff quick mode unlocked via PIN"]
    d14 -->|"no document or no record found"| hd2["[53] kiosk-handoff-to-desk<br/>Explain reason, print desk-routing slip with barcode, show wayfinding"]
    k3 --> b4
    k2 -->|"resolved at the kiosk"| b4
    k2 -->|"cannot resolve at kiosk"| hd2
    hd2 --> x9["Flow: desk-exceptions — approx. 10 percent of cases"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class b4,k3 happy
    class x0 error
    class k0,k1,k2,hd2,x9 edge
```

### Flow: offline-fallback

> **Business purpose:** Issue a provisional ticket or lookup code when network, power, or the printer fails mid-session (TS-07).

```mermaid
flowchart TD
    o0(["Outage occurs mid-session - E-009 or E-011"]) --> d15{"What failed?"}
    d15 -->|"network down or power outage on UPS with working printer - E-011"| o1["[38] ticket-provisional<br/>Print provisional ticket or show large lookup code, reassure user"]
    d15 -->|"printer jammed or out of paper"| o1
    o1 --> x10["Bring provisional ticket or lookup code to desk<br/>Flow: desk-exceptions"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class o1 error
    class x10 edge
```

### Flow: wayfinding-and-call

> **Business purpose:** Display the queue number and wayfinding in the waiting area, call up to twice over the loudspeaker before marking "Missed turn" (T8).

```mermaid
flowchart TD
    y1["[39] lobby-display<br/>Queue number and room shown in text alongside up to 2 audio calls 60s apart"] --> d16{"Present within<br/>2 calls?"}
    d16 -->|"present"| e3(["Enter consultation room — outside system boundary"])
    d16 -->|"absent after 2 calls: Missed turn"| y3["Go to reception desk to re-queue<br/>Flow: desk-exceptions"]
    y3 --> y1

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class y1,e3 happy
    class y3 edge
```

### Flow: desk-exceptions

> **Business purpose:** Resolve exception cases routed from the kiosk to reception (card errors, paper referrals, cash payment, provisional tickets, missed turns), run duplicate checks, and activate the ticket (T10).

```mermaid
flowchart TD
    z1["[40] desk-case-queue<br/>Queue of cases routed from the kiosk"] --> z2["[41] desk-case-detail<br/>Data already captured by kiosk and routing reason, unified resolution area for all 6 case types"]
    z2 -->|"verify paper referral, collect cash, verify card, sync provisional ticket, or re-queue missed call"| z3["[42] desk-duplicate-check<br/>Mandatory 1:1 duplicate record check across all channels"]
    z3 -->|"duplicate detected: merge or pick correct record"| z4["[43] desk-activated<br/>Ticket activated, inform patient of next step"]
    z3 -->|"no duplicate"| z4
    z4 --> x11["Flow: wayfinding-and-call"]

    classDef happy fill:#d4edda,stroke:#28a745
    classDef error fill:#f8d7da,stroke:#dc3545
    classDef edge fill:#fff3cd,stroke:#ffc107

    class z1,z2,z3,z4 happy
    class x11 edge
```

## 2. Screen Inventory (54 Screens)

> The `Slug` column is the unique machine-readable identifier for each screen. The `Belongs to flow` column indicates the owning flow and any flows sharing the screen.

| [#] | Slug | Screen Title | Purpose | Belongs to flow |
|---|---|---|---|---|
| 1 | `kiosk-welcome` | Kiosk Welcome Screen | Invite touch to start, choose language, enable voice guidance, collect personal data processing consent, show static emergency directions, and offer three entry paths: walk-in, booked appointment, family registration | `walk-in-registration` |
| 2 | `kiosk-identify` | Document Identification | Identify the patient via four channels: chip-based citizen ID card (CCCD), QR code on VssID/VNeID app, paper HI card barcode, or switch to manual entry | `walk-in-registration`, `family-registration` |
| 3 | `kiosk-identify-manual` | Manual ID Keypad Entry | Manually type personal ID number (12 digits) or HI card code (10 digits or 15 alphanumeric characters) on a large keypad; display `E-003` if format is invalid | `walk-in-registration` |
| 4 | `kiosk-confirm-identity` | Identity Confirmation | Display full name, birth year, and partially masked ID number (`0123****8901`) for the patient to confirm their identity | `walk-in-registration` |
| 5 | `kiosk-priority` | Priority Category | Show priority status auto-detected by age (< 6 years old, ≥ 75 years old), or allow self-declaration (pregnancy, severe disability, revolutionary contributor) | `walk-in-registration` |
| 6 | `ticket-printed` | Ticket Printed & Wayfinding | Confirm that the two-zone ticket has printed (large queue number in top public zone, room and floor in bottom private zone, department name hidden) alongside an on-screen wayfinding map | `walk-in-registration`, `appointment-checkin` |
| 7 | `symptom-who` | Select Patient Group | Ask who the consultation is for — adult, child, or pregnant woman — to load the appropriate symptom set | `symptom-routing` |
| 8 | `symptom-body` | Touch Painful Body Area | Let the user touch the painful body area on an illustration instead of reading clinical department names | `symptom-routing` |
| 9 | `symptom-pick` | Select Main Symptom | Pick the primary symptom from illustrated cards with short labels, each read aloud when touched | `symptom-routing` |
| 10 | `symptom-followup` | Symptom Clarifying Question | Ask a simple Yes/No follow-up question when the chosen symptom is still ambiguous | `symptom-routing` |
| 11 | `symptom-emergency` | Emergency Danger-Sign Alert | Halt registration when a danger sign is selected, show direct wayfinding to the Emergency Department, and alert the lobby guide nurse | `symptom-routing` |
| 12 | `room-suggested` | Suggested Consultation Room | Display the suggested room number and floor (never showing sensitive department names), allowing confirmation or re-selection | `symptom-routing` |
| 13 | `hi-checking` | Querying Health Insurance | Show a progress visual and spoken "please wait" prompt while querying the HI Assessment Gateway (up to 10 seconds) | `hi-entitlement` |
| 14 | `hi-referral-ask` | Paper Referral Slip Prompt | Inform that no electronic referral slip was found (`E-008`) and ask whether the patient holds a paper referral slip | `hi-entitlement` |
| 15 | `hi-entitlement` | HI Entitlement Result | State clearly in plain words what the patient is entitled to (same initial facility, valid electronic referral C1, or open-access basic level C3), using both icon and text label | `hi-entitlement` |
| 16 | `hi-gateway-timeout` | HI Gateway Timeout | Explain that the HI Assessment Gateway did not respond within 10 seconds (`E-009`), reassure that a number is still issued, and schedule verification at the desk | `hi-entitlement` |
| 17 | `pay-method` | Select Payment Method | Show total consultation fee, HI share, and patient share, and let the patient choose between scanning a bank QR code at the kiosk or paying cash at the reception desk | `payment` |
| 18 | `pay-qr` | Scan Bank QR at Kiosk | Display the dynamic bank QR code with a 3-minute reconciliation countdown | `payment` |
| 19 | `pay-timeout` | QR Payment Timeout | Report that the QR code expired after 3 minutes (`E-001`), reassure that registration data is intact, and offer generating a new QR code or switching to cash at the desk | `payment` |
| 20 | `family-person-confirm` | Confirm Family Member | Display the large name and birth year of the relative just scanned to prevent record mix-ups, with an option to mark if the relative is waiting outside/absent (`BR-017`) | `family-registration` |
| 21 | `family-add-or-finish` | Add Another Relative or Finish | Ask whether to add another relative (up to 4 people per session; show `E-012` if attempting a 5th person) or finish adding | `family-registration` |
| 22 | `family-summary` | Family Registration Summary | List all registered family members, one line per person with room number and floor, allowing line-by-line edits before payment and printing | `family-registration` |
| 23 | `family-tickets-printed` | All Family Tickets Printed | Confirm that all separate two-zone tickets for the family group have printed (labelled with initials) and are ordered by call sequence | `family-registration` |
| 24 | `web-login` | Web Portal Login | Log into the booking portal using the 12-digit personal ID number and password; temporarily lock for 15 minutes after 5 consecutive failed attempts | `web-booking` |
| 25 | `web-patient-pick` | Select Patient Profile | Pick the patient from saved family profiles in the account, or tap to add a new relative profile | `web-booking` |
| 26 | `web-relative-add` | Add Relative Profile | Enter details for a new relative; require explicit parent or legal guardian consent checkbox if the patient is under 16 years old (`BR-014`) | `web-booking` |
| 27 | `web-slot-pick` | Choose Date, Time Slot and Visit Type | Shown after the symptom/room has already been selected; choose an available date and time slot for that exact room, and choose HI (reserve, verify at hospital) or on-demand service (upfront payment required) | `web-booking` |
| 28 | `web-booking-confirm` | Booking Confirmed | Display the appointment code, reserved queue number, room number, and QR code to screenshot and bring to the kiosk | `web-booking` |
| 29 | `web-booking-conflict` | Booking Conflict or Quota Exceeded | Report an existing booking on the same day or exceeded daily booking limit (`E-004`: max 1 HI specialty/day, max 2 service bookings across specialties/day), inviting a time change | `web-booking` |
| 30 | `web-booking-list` | My Appointments List | View all bookings under the account with live statuses (Confirmed, Awaiting Refund Approval, Refund Processing, Refunded, Refund Rejected) | `web-booking` |
| 31 | `web-cancel-refund` | Confirm Booking Cancellation | Confirm cancellation; state clearly that cancelling ≥ 12 hours before the appointment enters "Awaiting Refund Approval" (refunded in 5–7 working days), while < 12 hours yields no refund (`BR-013`) | `web-booking` |
| 32 | `checkin-scan` | Scan Appointment QR at Kiosk | Scan the appointment QR code from a phone or printout, or type the appointment code manually if the phone screen cannot be scanned | `appointment-checkin` |
| 33 | `checkin-confirm` | Confirm Appointment Details | Show patient name and booked time window for confirmation before re-verifying HI card validity and printing the ticket | `appointment-checkin` |
| 34 | `checkin-late` | Late Arrival Over 20 Minutes | Inform that the appointment is more than 20 minutes past due (`E-002`), cancel time-slot priority, preserve the prepaid consultation fee, and issue a new walk-in queue number | `appointment-checkin` |
| 35 | `checkin-notfound` | Appointment Code Not Found | Report that the appointment code was not found or was cancelled; offer switching to walk-in registration or calling a guide nurse | `appointment-checkin` |
| 36 | `help-requested` | Guide Nurse Help Requested | Announce that a guide nurse is on the way, ask the patient to stay in place, and reassure that all entered data is preserved | `help-and-resume` |
| 37 | `help-staff-mode` | Kiosk Staff Quick Mode | PIN-unlocked staff overlay enabling the guide nurse to clear a technical error on the spot or route the case to the reception desk | `help-and-resume` |
| 38 | `ticket-provisional` | Offline Provisional Ticket | Print a provisional ticket marked "Payment and verification at reception desk" (or display a large on-screen lookup code if the printer fails) during network/power outages (`E-009`, `E-011`) | `offline-fallback` |
| 39 | `lobby-display` | Waiting Area Queue Display | Display queue numbers and room numbers in large text synchronized with spoken loudspeaker announcements (never showing full names per `FR-036`) | `wayfinding-and-call` |
| 40 | `desk-case-queue` | Reception Exception Case Queue | List all exception cases routed from the kiosk to reception staff, showing status and routing reason | `desk-exceptions` |
| 41 | `desk-case-detail` | Exception Case Resolution | Show card data already captured by the kiosk and provide a single unified resolution workspace for all 6 exception types (paper referral verification, cash collection, card error verification, provisional ticket sync, missed-call re-queueing, manual identity verification/new record creation when no document or no record is found) | `desk-exceptions` |
| 42 | `desk-duplicate-check` | Mandatory Duplicate Record Check | Enforce the 1:1 relationship between patient and registration record across all three channels (kiosk, web, desk); allow merging or selecting the right record if a duplicate is detected | `desk-exceptions` |
| 43 | `desk-activated` | Ticket Activated at Desk | Confirm that the examination ticket is now active (or reprinted) and instruct the patient on their next step | `desk-exceptions` |
| 44 | `hi-card-not-yet-valid` | HI Card Not Yet Effective | Report that the HI card has not reached its effective start date (`E-005`), display the start date, and let the patient choose a fee-paying service visit or desk consultation | `hi-entitlement` |
| 45 | `hi-card-expired` | HI Card Expired or Suspended | Report that the HI card is no longer valid (`E-006`), offering to proceed as a fee-paying visit with a verification flag or go to the reception desk | `hi-entitlement` |
| 46 | `hi-identity-mismatch` | HI Identity Details Mismatch | Report that card details do not match identification documents (`E-007`), directing the patient straight to the reception desk for staff verification | `hi-entitlement` |
| 47 | `print-error-paid` | Printer Jam After Payment | Report a printer error while reassuring the patient that their confirmed payment is safe (`E-010`), displaying the transaction code so reception staff can reprint the ticket | `payment` |
| 48 | `web-register` | Web Portal Account Registration | Create a new web account using the 12-digit personal ID number, phone number, and password, with an explicit personal data processing consent checkbox (`FR-023`, `FR-037`) | `web-booking` |
| 49 | `web-privacy-withdraw` | Withdraw Data Processing Consent | Allow the user to review their data consent and withdraw personal data processing consent on the web portal (`FR-023`, `FR-037`) | `web-booking` |
| 50 | `web-pay-qr` | Web Booking 10-Minute QR Payment | Display the dynamic bank QR code to pay the consultation fee for an on-demand service booking on the web, holding the slot for 10 minutes (`FR-026`, `BR-011`) | `web-booking` |
| 51 | `web-pay-timeout` | Web 10-Minute Hold Expired | Report that 10 minutes passed without payment so the temporary booking was automatically cancelled and the slot released (`BR-011`), inviting the user to pick a slot again | `web-booking` |
| 52 | `kiosk-idle-warning` | Idle Session Extension Prompt | Ask "Do you need more time?" before clearing an inactive kiosk session (`BR-021`, `URD 2.1.7`), offering a one-touch extension or calling a guide nurse. Does NOT apply to screens that are themselves waiting on the system (`pay-qr` counting down 3 minutes, `hi-checking` counting down 10 seconds) — those screens have their own wait countdown and are not counted as "inactive" | `help-and-resume` |
| 53 | `kiosk-handoff-to-desk` | Routed to Reception Desk | Briefly explain the reason in plain business language (NO technical error codes), print a desk-routing slip with a lookup barcode, and show wayfinding to the reception desk; used for card not yet valid, card expired, identity mismatch, paper referral, and unresolved kiosk errors | `hi-entitlement`, `help-and-resume` |
| 54 | `web-login-locked` | Login Temporarily Locked | Report that login has been locked for 15 minutes after 5 consecutive wrong-password attempts, show remaining time, and block further input until the lock expires; neutral wording that does not confirm whether the ID number exists (anti-enumeration) | `web-booking` |

## 3. Flow Breakdown (11 Flows)

| Flow-slug | Flow Name | Screens Included | Cases Covered | Device |
|---|---|---|---|---|
| `walk-in-registration` | Walk-in Queue Registration (T1) | `kiosk-welcome` → `kiosk-identify` → `kiosk-identify-manual` → `kiosk-confirm-identity` → `kiosk-priority` → `ticket-printed` | happy (scan document and get ticket), error (`E-003` invalid manual format, record not found), edge (2 failed scans switch to manual keypad, self-declared priority) | desktop 1024 |
| `symptom-routing` | Symptom-Based Room Routing (T6) | `symptom-who` → `symptom-body` → `symptom-pick` → `symptom-followup` → `symptom-emergency` → `room-suggested` | happy (touch body area → suggest room), error (`symptom-emergency` blocks danger signs), edge (ambiguous symptom follow-up, no match defaults to General Internal Medicine) | desktop 1024 |
| `hi-entitlement` | HI Entitlement & Referral Check (T5) | `hi-checking` → `hi-referral-ask` → `hi-entitlement` → `hi-gateway-timeout` → `hi-card-not-yet-valid` → `hi-card-expired` → `hi-identity-mismatch` → `kiosk-handoff-to-desk` | happy (same facility, C1 e-referral ≤ 10 working days, or C3 open-access basic level), error (`E-005` not yet valid, `E-006` expired, `E-007` identity mismatch, `E-008` e-referral not found, `E-009` 10s gateway timeout still issues a number with a verification flag), edge (C2 paper referral issues `CT-xxx` priority series; every desk-routed case passes through the `kiosk-handoff-to-desk` explanation screen first) | desktop 1024 |
| `payment` | Upfront Consultation Fee Payment (T7) | `pay-method` → `pay-qr` → `pay-timeout` → `print-error-paid` | happy (QR payment reconciled within 3 min), error (`E-001` 3-min QR timeout, `E-010` paper jam after payment), edge (choose cash at desk to print ticket awaiting cashier activation) | desktop 1024 |
| `family-registration` | Multi-Person Family Registration (T2) | `kiosk-identify` [shared] → `family-person-confirm` → `family-add-or-finish` → `family-summary` → `family-tickets-printed` | happy (register 2–4 relatives in one session, combined payment and batch printing), error (`E-012` block 5th person in session), edge (rescan wrong card, edit a line in summary, absent relative `BR-017` skips symptom/HI check and is reserved in an undetermined state) | desktop 1024 |
| `web-booking` | Remote Web Appointment Booking (T3) | `web-login` → `web-login-locked` → `web-register` → `web-patient-pick` → `web-relative-add` → (select symptom/room first) → `web-slot-pick` → `web-pay-qr` → `web-pay-timeout` → `web-booking-confirm` → `web-booking-conflict` → `web-booking-list` → `web-cancel-refund` → `web-privacy-withdraw` | happy (select symptom/room → HI check → choose date/time and visit type → HI slot reservation or service visit 10-min QR payment), error (`E-004` duplicate/quota conflict, 10-min payment expiry cancels temp booking, 5 wrong passwords lock 15 min with dedicated `web-login-locked` screen), edge (add child < 16 with guardian consent, cancel ≥ 12h refund vs < 12h, withdraw data consent) | mobile 375 |
| `appointment-checkin` | Booked Appointment Kiosk Check-in (T4) | `checkin-scan` → `checkin-confirm` → `checkin-late` → `checkin-notfound` → `ticket-printed` [shared] | happy (scan QR on time or ≤ 20 min late → print pre-assigned number), error (`checkin-notfound` code missing or cancelled), edge (`E-002` > 20 min late cancels time priority, preserves prepaid fee, issues new walk-in number; HI card expired on visit day) | desktop 1024 |
| `help-and-resume` | Nurse Assistance & Session Resume (T9) | `kiosk-idle-warning` → `help-requested` → `help-staff-mode` → `kiosk-handoff-to-desk` | happy (guide nurse assists on the spot → 90% resume at the exact interrupted step of whichever flow is running, never forced to one fixed screen), error (no response after idle warning clears session to welcome screen), edge (Call guide nurse button is persistent on every kiosk screen; staff PIN mode clears error or routes 10% hard cases to desk via the `kiosk-handoff-to-desk` explanation screen) | desktop 1024 |
| `offline-fallback` | Outage Provisional Ticket Fallback (TS-07) | `ticket-provisional` | error (`E-009` network loss, `E-011` power outage on UPS prints provisional ticket), edge (printer failure displays large on-screen lookup code) | desktop 1024 |
| `wayfinding-and-call` | Wayfinding & Waiting Area Call (T8) | `lobby-display` | happy (visual text display synchronized with loudspeaker call → enter room), edge (absent after 2 calls 60s apart → Missed turn → re-queue at reception desk) | lobby display (desktop 1024) |
| `desk-exceptions` | Reception Desk Exception Handling (T10) | `desk-case-queue` → `desk-case-detail` → `desk-duplicate-check` → `desk-activated` | happy (resolve 6 routed case types from pre-captured kiosk data → duplicate check → activate ticket), error (duplicate record detected requiring merge), edge (paper referral expired > 10 working days converted to open-access entitlement without refusal; no document/no record found requires manual staff verification) | staff workstation (desktop 1024) |

**Why the three sub-flows are separated:** `symptom-routing`, `hi-entitlement`, and `payment` are invoked across four parent flows (`walk-in-registration`, `family-registration`, `web-booking`, `appointment-checkin`). Embedding them inside each parent flow would duplicate the diagrams four times and risk divergence.

## 3.5. Screen Transitions

> Every arrow in Section 1 corresponds to a row below. This table is the SINGLE SOURCE OF TRUTH for `/wireframe-html` navigation wiring — do not re-derive transitions from prose or diagrams.

### walk-in-registration

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `kiosk-welcome` [1] | `kiosk-identify` [2] | Touch "Take a queue number (Walk-in)" | Personal data processing consent confirmed |
| `kiosk-welcome` [1] | `checkin-scan` [32] | Touch "I have a booked appointment" | — |
| `kiosk-welcome` [1] | `kiosk-identify` [2] | Touch "Register for family members" | Starts `family-registration` session |
| `kiosk-identify` [2] | `kiosk-confirm-identity` [4] | Reader captures document | Identity data extracted from chip/QR/barcode |
| `kiosk-identify` [2] | `kiosk-identify` [2] | Document read fails | First failed attempt — prompt to try again |
| `kiosk-identify` [2] | `kiosk-identify-manual` [3] | Document read fails or touch "Type manually" | Second failed attempt |
| `kiosk-identify` [2] | `kiosk-welcome` [1] | Touch "Back" | — |
| `kiosk-identify-manual` [3] | `kiosk-identify-manual` [3] | Touch "Continue" | Invalid length (not 10, 12, or 15 chars) → display error `E-003` |
| `kiosk-identify-manual` [3] | `kiosk-confirm-identity` [4] | Touch "Continue" | Valid format and record found |
| `kiosk-identify-manual` [3] | `help-requested` [36] | Touch "Continue" or "Call staff help" | Record not found |
| `kiosk-identify-manual` [3] | `kiosk-identify` [2] | Touch "Back" | — |
| `kiosk-confirm-identity` [4] | `kiosk-priority` [5] | Touch "Yes, this is me" | — |
| `kiosk-confirm-identity` [4] | `kiosk-identify` [2] | Touch "Not me (Scan again)" | — |
| `kiosk-priority` [5] | `symptom-who` [7] | Touch "Continue" | Priority category confirmed (auto-detected or self-declared) |
| `kiosk-priority` [5] | `kiosk-confirm-identity` [4] | Touch "Back" | — |
| `room-suggested` [12] | `hi-checking` [13] | Touch "Confirm this room" | Return from `symptom-routing`, proceed to `hi-entitlement` |
| `hi-entitlement` [15] | `ticket-printed` [6] | Touch "I understand (Print ticket)" | Valid HI visit (no upfront fee due) and printer working |
| `hi-entitlement` [15] | `ticket-provisional` [38] | Automatic on print failure | Printer fails on a zero-upfront-fee visit |
| `hi-entitlement` [15] | `pay-method` [17] | Automatic after touching "Continue" | Upfront fee required (on-demand service / no HI) |
| `pay-qr` [18] | `ticket-printed` [6] | Bank confirms payment reconciliation | Within 3 minutes and printer working |
| `ticket-printed` [6] | `kiosk-identify` [2] | Touch "Register another family member" | Under 4 people in current session → enter `family-registration` |
| `ticket-printed` [6] | `lobby-display` [39] | Touch "Done" or display timeout | Patient takes printed ticket and follows wayfinding map to room |

### symptom-routing

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `symptom-who` [7] | `symptom-body` [8] | Select patient category | Adult / Child / Pregnant woman |
| `symptom-who` [7] | `kiosk-priority` [5] | Touch "Back" | When called from `walk-in-registration` |
| `symptom-body` [8] | `symptom-pick` [9] | Touch painful body region | — |
| `symptom-body` [8] | `symptom-who` [7] | Touch "Back" | — |
| `symptom-pick` [9] | `room-suggested` [12] | Select main symptom | Symptom is unambiguous and not a danger sign |
| `symptom-pick` [9] | `symptom-followup` [10] | Select main symptom | Symptom is ambiguous, requires Yes/No follow-up |
| `symptom-pick` [9] | `room-suggested` [12] | Touch "None of these match" | Default suggestion to General Internal Medicine |
| `symptom-pick` [9] | `symptom-emergency` [11] | Select symptom in danger-sign catalogue | Halt queueing, alert nurse to escort to Emergency Dept |
| `symptom-pick` [9] | `symptom-body` [8] | Touch "Back" | — |
| `symptom-followup` [10] | `room-suggested` [12] | Answer Yes/No question | No danger signs present |
| `symptom-followup` [10] | `symptom-emergency` [11] | Answer Yes/No question | Emergency danger sign confirmed |
| `symptom-followup` [10] | `symptom-pick` [9] | Touch "Back" | — |
| `room-suggested` [12] | `symptom-body` [8] | Touch "Choose symptom again" | — |
| `room-suggested` [12] | `hi-checking` [13] | Touch "Confirm this room" | Return to calling flow to start HI entitlement check |

### hi-entitlement

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `hi-checking` [13] | `hi-gateway-timeout` [16] | 10-second timeout exceeded | HI Assessment Gateway does not respond or network drops (`E-009`) |
| `hi-checking` [13] | `hi-card-not-yet-valid` [44] | Gateway returns card data | Card effective start date is in the future (`E-005`) |
| `hi-checking` [13] | `hi-card-expired` [45] | Gateway returns card data | Card is expired or suspended (`E-006`) |
| `hi-checking` [13] | `hi-identity-mismatch` [46] | Gateway returns card data | Personal details on card do not match ID document (`E-007`) |
| `hi-checking` [13] | `hi-entitlement` [15] | Gateway returns card data | Card is valid and registered initially at this hospital |
| `hi-checking` [13] | `hi-entitlement` [15] | Social Insurance channel returns e-referral code | Registered elsewhere, valid e-referral within 10 working days (Branch C1) |
| `hi-checking` [13] | `hi-referral-ask` [14] | Social Insurance channel returns no valid e-referral | Registered elsewhere and e-referral lookup failed or expired (`E-008`) |
| `hi-referral-ask` [14] | `hi-entitlement` [15] | Touch "No paper referral slip" | Open-access basic-level entitlement applied (Branch C3) |
| `hi-referral-ask` [14] | `kiosk-handoff-to-desk` [53] | Touch "Yes, holding paper referral slip" | Print ticket in `CT-xxx` priority series, explain reason and route to desk for original slip check (Branch C2) |
| `kiosk-handoff-to-desk` [53] | `desk-case-queue` [40] | Automatic after the explanation screen is shown | Applies to every case routed from `hi-entitlement` |
| `hi-card-not-yet-valid` [44] | `pay-method` [17] | Touch "Proceed as service visit" | Switch to upfront fee-paying category |
| `hi-card-not-yet-valid` [44] | `kiosk-handoff-to-desk` [53] | Touch "Consult reception desk" | Explain the card-not-yet-valid reason, then route case to reception desk |
| `hi-card-expired` [45] | `pay-method` [17] | Touch "Proceed as service visit (Verify card later)" | Switch to upfront fee-paying category with desk verification flag |
| `hi-card-expired` [45] | `kiosk-handoff-to-desk` [53] | Touch "Go to reception desk" | Explain the card-expired reason, then route case to reception desk for guidance |
| `hi-identity-mismatch` [46] | `kiosk-handoff-to-desk` [53] | Touch "Understood, go to reception desk" | Explain the identity-mismatch reason; mandatory staff verification of original documents (`BR-007`) |
| `hi-entitlement` [15] | `ticket-printed` [6] | Touch "I understand" | When called from `walk-in-registration` (valid HI visit, no upfront fee) |
| `hi-entitlement` [15] | `family-add-or-finish` [21] | Touch "I understand" | When called from `family-registration` |
| `hi-entitlement` [15] | `web-slot-pick` [27] | Touch "Continue" | When called from `web-booking`; proceeds to choosing date/time for the room just determined |
| `hi-gateway-timeout` [16] | `(ticket-printing screen of the calling flow)` | Touch "I understand" | A normal queue number is still issued, carrying a "re-verify HI entitlement at desk" flag — NOT the provisional ticket `ticket-provisional` |

### payment

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `pay-method` [17] | `pay-qr` [18] | Touch "Scan bank QR code" | Generate dynamic bank QR code from hospital tariff |
| `pay-method` [17] | `desk-case-queue` [40] | Touch "Pay cash at reception desk" | Print ticket holding queue number in "Awaiting cashier activation" state (`FR-018`) |
| `pay-method` [17] | `hi-entitlement` [15] | Touch "Back" | — |
| `pay-qr` [18] | `ticket-printed` [6] | Bank confirms payment received | Within 3 minutes and printer working (single patient flow) |
| `pay-qr` [18] | `family-tickets-printed` [23] | Bank confirms payment received | Within 3 minutes and printer working (family group flow) |
| `pay-qr` [18] | `print-error-paid` [47] | Printer jams or fails after payment confirmation | Payment succeeded but ticket could not be printed (`E-010`) |
| `pay-qr` [18] | `pay-timeout` [19] | 3-minute countdown expires | No reconciliation signal from bank within 3 minutes (`E-001`) |
| `pay-qr` [18] | `pay-method` [17] | Touch "Change payment method" | — |
| `pay-qr` [18] | `ticket-provisional` [38] | QR code fails to display due to network loss | Switch to offline-fallback, print provisional ticket or display lookup code |
| `pay-timeout` [19] | `pay-qr` [18] | Touch "Generate new QR code" | Preserve registration data and retry QR payment |
| `pay-timeout` [19] | `desk-case-queue` [40] | Touch "Switch to cash at reception desk" | Print ticket holding queue number awaiting cashier activation |
| `print-error-paid` [47] | `desk-case-queue` [40] | Touch "Go to desk for ticket reprint" | Push transaction code to reception desk for staff reprint (`E-010`) |

### family-registration

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `kiosk-identify` [2] | `family-person-confirm` [20] | Scan or enter relative's document | Identity data captured for relative N |
| `family-person-confirm` [20] | `symptom-who` [7] | Touch "Yes, this is the person" | Optional toggle: "Patient is waiting outside / absent" (`BR-017`) |
| `family-person-confirm` [20] | `kiosk-identify` [2] | Touch "Wrong document, scan again" | Previously added family members are preserved |
| `family-person-confirm` [20] | `family-add-or-finish` [21] | Touch "Yes, this is the person" with "Absent" toggle checked | Skip symptom/HI check for the absent relative (`BR-017`); reserve slot in an undetermined state |
| `hi-entitlement` [15] | `family-add-or-finish` [21] | Finish entitlement check for current relative | Return from sub-flow `hi-entitlement` (applies to present relatives only) |
| `family-add-or-finish` [21] | `kiosk-identify` [2] | Touch "Add another family member" | Current group size < 4 people |
| `family-add-or-finish` [21] | `family-summary` [22] | Touch "Add another family member" when already at 4 | Show notice `E-012` (maximum 4 people per session) and proceed to summary |
| `family-add-or-finish` [21] | `family-summary` [22] | Touch "Finish adding people" | — |
| `family-summary` [22] | `family-person-confirm` [20] | Touch "Edit" on a member row | Re-select symptom/room for that specific family member |
| `family-summary` [22] | `pay-method` [17] | Touch "Confirm and Print All" | At least 1 family member owes an upfront consultation fee |
| `family-summary` [22] | `family-tickets-printed` [23] | Touch "Confirm and Print All" | All family members are covered by HI upfront |
| `family-tickets-printed` [23] | `lobby-display` [39] | Touch "Done" or display timeout | Collect separate tickets for each registered family member |

### web-booking

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `web-login` [24] | `web-patient-pick` [25] | Tap "Log in" | Valid 12-digit personal ID number and password |
| `web-login` [24] | `web-login` [24] | Tap "Log in" | Wrong password, under 5 consecutive attempts |
| `web-login` [24] | `web-login-locked` [54] | Tap "Log in" | 5th consecutive wrong password |
| `web-login-locked` [54] | `web-login` [24] | 15 minutes elapsed | Lock automatically lifts, input allowed again |
| `web-login` [24] | `web-register` [48] | Tap "Create new account" | First-time web portal user |
| `web-register` [48] | `web-patient-pick` [25] | Tap "Complete registration" | Valid 12-digit ID and personal data processing consent checked (`FR-023`) |
| `web-register` [48] | `web-login` [24] | Tap "Already have an account? Log in" | — |
| `web-patient-pick` [25] | `symptom-who` [7] | Select a saved patient profile | Proceed to symptom/specialty selection and HI check BEFORE choosing date/time |
| `web-patient-pick` [25] | `web-relative-add` [26] | Tap "Add new relative profile" | — |
| `web-patient-pick` [25] | `web-booking-list` [30] | Tap "My appointments" | — |
| `web-relative-add` [26] | `symptom-who` [7] | Tap "Save profile" | Valid input; guardian consent checkbox required if patient is under 16 (`BR-014`) |
| `web-relative-add` [26] | `web-patient-pick` [25] | Tap "Back" | — |
| `hi-entitlement` [15] | `web-slot-pick` [27] | Complete entitlement check | Proceeds to choosing date, time slot for the room just determined, and visit type |
| `web-slot-pick` [27] | `web-patient-pick` [25] | Tap "Back" | — |
| `web-slot-pick` [27] | `web-booking-conflict` [29] | Select date, time slot and visit type | Same-day duplicate booking or daily quota exceeded (`E-004`: >1 HI booking or >2 service bookings) |
| `web-slot-pick` [27] | `web-booking-confirm` [28] | Select date, time slot and visit type | Within quota and chosen as HI visit (slot reserved, card verified at hospital) |
| `web-slot-pick` [27] | `web-pay-qr` [50] | Select date, time slot and visit type | Within quota and chosen as on-demand service visit (requires 10-minute upfront QR payment) |
| `web-pay-qr` [50] | `web-booking-confirm` [28] | Bank confirms payment received | Within 10-minute reservation hold (`FR-026`) |
| `web-pay-qr` [50] | `web-pay-timeout` [51] | 10-minute countdown expires | Unpaid after 10 minutes → temporary booking cancelled and time slot released (`BR-011`) |
| `web-pay-timeout` [51] | `web-slot-pick` [27] | Tap "Choose time slot again" | — |
| `web-booking-conflict` [29] | `web-slot-pick` [27] | Tap "Change to another time slot" | Prevents creating duplicate booking records |
| `web-booking-conflict` [29] | `web-booking-list` [30] | Tap "View existing appointments" | — |
| `web-booking-confirm` [28] | `web-booking-list` [30] | Tap "View my appointments" | — |
| `web-booking-list` [30] | `web-cancel-refund` [31] | Tap "Cancel appointment" | On an appointment currently in "Confirmed" status |
| `web-booking-list` [30] | `web-privacy-withdraw` [49] | Tap "Privacy & Withdraw Data Consent" | Per `FR-023` and `FR-037` |
| `web-cancel-refund` [31] | `web-booking-list` [30] | Tap "Confirm cancellation" | If ≥ 12h before appointment → status becomes "Awaiting Refund Approval"; if < 12h → cancelled without refund |
| `web-cancel-refund` [31] | `web-booking-list` [30] | Tap "Back (Keep appointment)" | — |
| `web-privacy-withdraw` [49] | `web-login` [24] | Tap "Confirm consent withdrawal" | Revoke data processing consent and log out |
| `web-privacy-withdraw` [49] | `web-booking-list` [30] | Tap "Back" | — |
| `web-booking-list` [30] | `checkin-scan` [32] | Arrive at hospital on visit day with QR code | Cross-channel handoff from mobile phone to lobby kiosk |

### appointment-checkin

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `checkin-scan` [32] | `checkin-confirm` [33] | Scan appointment QR code or enter code manually | Active "Confirmed" booking found |
| `checkin-scan` [32] | `checkin-notfound` [35] | Scan appointment QR code or enter code manually | Code not found or booking was already cancelled |
| `checkin-scan` [32] | `kiosk-welcome` [1] | Touch "Back" | — |
| `checkin-confirm` [33] | `hi-checking` [13] | Touch "Confirm and Check in" | Re-verify HI card validity at time of visit (`FR-028`) |
| `checkin-confirm` [33] | `checkin-scan` [32] | Touch "Back" | — |
| `hi-entitlement` [15] | `ticket-printed` [6] | HI card check completed | Arrived early, on time, or ≤ 20 minutes late |
| `hi-entitlement` [15] | `checkin-late` [34] | HI card check completed | Arrived > 20 minutes after booked time (`E-002`, `BR-012`) |
| `checkin-late` [34] | `ticket-printed` [6] | Touch "I understand, Print new queue number" | Cancel time-slot priority, preserve prepaid fee, print new walk-in queue ticket |
| `checkin-notfound` [35] | `kiosk-identify` [2] | Touch "Switch to walk-in registration" | — |
| `checkin-notfound` [35] | `help-requested` [36] | Touch "Call guide nurse for help" | — |
| `ticket-printed` [6] | `lobby-display` [39] | Touch "Done" | — |

### help-and-resume

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `(any kiosk screen)` | `kiosk-idle-warning` [52] | Prolonged inactivity at any kiosk screen | Pre-clear warning prompt (`BR-021`, `URD 2.1.7`) |
| `kiosk-idle-warning` [52] | `(the active screen)` | Touch "Need more time" | Extend session and return to the EXACT active screen of whichever flow is running — NOT forced to `kiosk-identify` |
| `kiosk-idle-warning` [52] | `kiosk-welcome` [1] | No response after extension warning | Wipe temporary session data and reset to welcome screen |
| `kiosk-idle-warning` [52] | `help-requested` [36] | Touch "Call guide nurse" | — |
| `(any kiosk screen)` | `help-requested` [36] | Touch "Request staff help" (persistent button on all kiosk screens) | Preserve all entered session data |
| `help-requested` [36] | `(the active screen)` | Guide nurse finishes coaching, touch "Continue" | Resume at the exact interrupted step of whichever flow is running (~90% of cases per `USC-15`) — NOT forced to `kiosk-identify` |
| `help-requested` [36] | `help-staff-mode` [37] | Guide nurse enters staff PIN | Technical kiosk error or unreadable document |
| `help-requested` [36] | `kiosk-handoff-to-desk` [53] | Guide nurse determines no document or no record found | Different in nature from a technical kiosk error — requires manual staff verification or new record creation at the desk |
| `help-staff-mode` [37] | `(the active screen)` | Guide nurse resolves issue at kiosk | Return to interrupted step for patient to continue |
| `help-staff-mode` [37] | `kiosk-handoff-to-desk` [53] | Guide nurse taps "Route case to reception desk" | Cannot resolve at kiosk (~10% of cases); explain reason and print barcode routing slip before entering `desk-case-queue` |
| `kiosk-handoff-to-desk` [53] | `desk-case-queue` [40] | Automatic after the explanation screen is shown | Forwards pre-captured kiosk data |

### offline-fallback

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `hi-checking` [13] | `ticket-provisional` [38] | Network outage or mains power loss (running on UPS) | Kiosk caches encrypted record locally and prints provisional ticket (or displays lookup code if printer fails) (`E-009`, `E-011`) |
| `ticket-provisional` [38] | `desk-case-queue` [40] | Patient brings provisional ticket / lookup code to reception desk | Automatically synchronizes cached record to server once network returns (`FR-030`, `FR-031`) |

### wayfinding-and-call

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `lobby-display` [39] | `desk-case-queue` [40] | Loudspeaker and display call twice (60s apart) while patient is absent | Ticket transitions to "Missed turn" (`BR-018`); patient visits desk to request re-queueing |

### desk-exceptions

| From Screen [#] | To Screen [#] | Triggered By | Condition |
|---|---|---|---|
| `desk-case-queue` [40] | `desk-case-detail` [41] | Reception staff opens a routed case or scans ticket barcode | Displays card data already captured by the kiosk (`FR-032`) |
| `desk-case-detail` [41] | `desk-duplicate-check` [42] | Staff completes case action and clicks "Check Duplicates & Activate" | Applies across all 6 case types: (1) record valid paper referral or convert expired >10-day slip to open-access entitlement, (2) collect cash payment, (3) verify card errors `E-005..007`, (4) match offline provisional ticket, (5) re-queue missed call, (6) manually verify identity or create a new record when no document or no record is found |
| `desk-case-detail` [41] | `desk-case-queue` [40] | Staff clicks "Back to queue" | — |
| `desk-duplicate-check` [42] | `desk-activated` [43] | Click "Confirm Ticket Activation" | No duplicate record exists, or duplicate records have been merged/resolved (`FR-038`, `US-018`) |
| `desk-duplicate-check` [42] | `desk-case-detail` [41] | Click "Back" | — |
| `desk-activated` [43] | `lobby-display` [39] | Hand activated ticket back to patient | Patient returns to consultation room waiting area (`T10` converges back into `T8`) |
| `desk-activated` [43] | `desk-case-queue` [40] | Staff clicks "Next case" | — |

## 4. Open Questions

- [ ] OQ-1 (ref `spec#OQ-13`): What is the exact inactivity threshold in seconds before the kiosk displays `kiosk-idle-warning [52]` ("Do you need more time?") and suggests `help-requested [36]` after the first usability evaluation round? Both the Task Analysis and URD Section 2.1.7 reject a fixed 60-second silent reset because `UG-01` users operate slowly.
- [ ] OQ-2: The requirement identifiers **N-01 to N-14** referenced in `B1_Task_Analysis_v1.1 (1).md` do not have a standalone definition table in `docs/` — confirm the 1:1 mapping between `N-01..N-14` and `UN-01..UN-14` in `kiosk-registration-urd-en.md`.
- [ ] OQ-3: `B1_Task_Analysis_v1.1 (1).md` cross-references "Section 7.1" and "Section 7.2", whereas its Table of Contents only numbers up to Section 6.
- [ ] OQ-4 (ref `spec#OQ-1` to `spec#OQ-12`): The two-zone printed ticket layout (`FR-kiosk-registration-021`, `BR-019` — omitting reason for visit, assigned department name, benefit rate, and phone number from paper) requires final confirmation from the hospital Finance & Accounting department regarding internal fee-voucher regulations.
- [ ] OQ-5: A "Forgot password" flow at `web-login [24]` is not described anywhere in the source documents (brainstorm/URD/SRS) — confirm whether a password-reset channel (SMS OTP or email) should be added, or whether the hotline/reception desk remains the only recovery path.
- [ ] OQ-6: When the UPS is fully depleted (kiosk powers off), the patient has no remaining way to obtain a provisional ticket or lookup code from the kiosk — this falls outside the system boundary (requires a manual paper fallback process handled by staff at the desk). Confirm whether this manual contingency procedure already exists outside the system.
- [ ] OQ-7: When the bank confirms payment **after** the QR code has already expired (`pay-timeout [19]` or `web-pay-timeout [51]`) or the session has already been cleared — the patient has been charged but the registration/booking is already treated as cancelled. Confirm the reconciliation and refund process for this case (who detects it, refund turnaround time) — not yet described in the brainstorm/SRS.

## Sources

- [[docs/kiosk-registration/srs/kiosk-registration-spec.md|SRS spec]] — 39 FRs, 14 NFRs, 22 BRs, 12 Error Matrix codes
- [[docs/kiosk-registration/srs/kiosk-registration-states.md|SRS states]] — state diagrams for Appointment, Examination Ticket, and Payment Transaction
- [[docs/kiosk-registration/srs/kiosk-registration-flows.md|SRS flows]] — 3 sequence diagrams for Flows A, B, and C
- [[docs/kiosk-registration/kiosk-registration-urd-en.md|URD (English)]] — user groups, task scenarios, usability criteria
- [[docs/kiosk-registration/usecases/kiosk-registration-usecase-index.md|Use case index]] — 8 use cases and traceability matrix
- `B1_Task_Analysis_v1.1 (1).md` — task analysis for T1 through T10
- `B1_User_scenarios.md` — 7 user scenarios

# Requirements: Lumen Physio front-desk assistant (v0.3)

> Fictional scenario with a simulated client. Status: updated after discovery rounds 1 and 2, the price negotiation and the summary review. OPEN = needs the client's answer or data. ASSUMPTION = mine, to be confirmed. DECIDED = agreed with the client.

## Changelog

- **v0.1:** first draft from discovery round 1.
- **v0.2:** round 2 added; phase 1 scope defined; reception approval rules; reminder channel flagged.
- **v0.3:** SMS reminders decided. Exercise advice excluded (CR-002). Monthly cost fixed at 200 EUR all-in with overage rules (decision record 004). WhatsApp moved to a separate extension, application started in week 1 (CR-001). Five physiotherapists with individual rules: per-physiotherapist profiles added. Setup price agreed in principle at 3,600 EUR, pending management approval. Manager is the contact for privacy paperwork.

## 1. Phase 1 scope statement

A simple pilot on a web chat opened from a link (no app to install). The assistant answers common practical questions, books and cancels standard sessions on its own, passes reschedules and anything unusual to reception, and sends SMS reminders 24 hours before appointments. It offers only slots that each physiotherapist has made available, following that physiotherapist's own rules. It does not give medical or exercise advice, does not answer insurance coverage questions, and does not include the WhatsApp channel. Improvements come in later phases.

## 2. Commercial status

| Item | Status |
|---|---|
| Setup fee | 3,600 EUR plus VAT, agreed in principle with the client; management approval pending |
| Payment | 40% at start, 30% when the pilot begins, 30% at handover |
| Condition | Permission to use anonymised results as a case study; clinic not named unless agreed |
| Monthly | 200 EUR all-in: hosting, AI usage, SMS up to about 600 a month, up to 2 hours of support |
| Overage | Alert at 80% of any allowance; hard cap on AI usage with a safe fallback; nothing above 200 EUR without prior written approval |

## 3. Goals and success measures

| ID | Goal | Target | Status |
|---|---|---|---|
| G1 | Fewer phone calls | OPEN | No baseline yet |
| G2 | Fewer missed appointments | OPEN | About 120 appointments a week; no-show figure unknown |
| G3 | Happier patients | Simple satisfaction signal at the end of a chat | ASSUMPTION |
| G4 | Pilot running about 4 weeks after the clinic provides the inputs | About 4 weeks | DECIDED |

**Baseline:** two-week tally by reception of calls, messages and missed appointments. Reception may not record everything accurately; fallback is a simple daily count, or taking missed appointments from the calendar. OPEN.

## 4. Users and channels

- Patients: mostly Spanish-speaking, some English-speaking, many not comfortable with technology.
- Reception: handles unusual cases, approvals and insurance questions.
- Five physiotherapists, each with their own calendar and working style.
- Phase 1 channel: web chat from a link. Phone stays available for patients who prefer it.
- Reminders: SMS.
- WhatsApp: separate extension (CR-001). Bridge: an automatic greeting in the WhatsApp Business app that sends patients to the chat link.

## 5. Functional requirements

| ID | Requirement | Priority | Status |
|---|---|---|---|
| FR1 | Answer questions on prices, opening hours, location and parking | Must | Exact answers OPEN (reception will send) |
| FR2 | On insurance questions, say reception will confirm and offer a handoff; never state coverage | Must | DECIDED |
| FR3 | Offer only slots inside blocks each physiotherapist has marked for the assistant, respecting that physiotherapist's rules profile | Must | Mechanism proposed (decision record 002); profiles OPEN |
| FR4 | Book straightforward standard sessions autonomously | Must | DECIDED |
| FR5 | Cancel straightforward appointments autonomously, confirm to the patient, notify reception | Must | DECIDED |
| FR6 | Accept late cancellations (under 24 hours) without arguing; flag them to reception | Must | DECIDED |
| FR7 | Reschedule requests go to reception for approval in phase 1 | Must | DECIDED |
| FR8 | Hand over unusual cases to reception with a short summary | Must | DECIDED |
| FR9 | Send an SMS reminder 24 hours before the appointment | Must | DECIDED; provider and text OPEN (decision record 003) |
| FR10 | Decline medical and exercise questions and redirect; if a patient mentions pain, answer kindly and offer an assessment or reception | Must | DECIDED (CR-002) |
| FR11 | Tell the patient at the start not to share medical information | Must | ASSUMPTION |
| FR12 | Collect only name, phone number and appointment details | Must | DECIDED |
| FR13 | Reception can pause the assistant at any time | Must | ASSUMPTION |
| FR14 | Route patients with special arrangements to reception, using a few neutral questions (first visit or follow-up, preferred physiotherapist, standard or double session) | Must | ASSUMPTION; list from the scheduling session |
| FR15 | Reception can see every booking made by the assistant and correct it during the pilot | Must | ASSUMPTION |
| FR16 | Spanish | Must | DECIDED |
| FR17 | English | Should | Client: nice to have |
| FR18 | WhatsApp Business app greeting that sends patients to the chat link | Should | Proposed in CR-001 |
| FR19 | Weekly summary for reception: contacts handled, handoffs, late cancellations | Could | ASSUMPTION |
| FR20 | Email channel | Could | Mentioned as occasional |

## 6. Non-functional requirements

| ID | Requirement | Status |
|---|---|---|
| NFR1 | Privacy: no clinical details requested or stored; if a patient types them anyway, they are not kept in logs | Design OPEN |
| NFR2 | GDPR: agreement between the clinic (controller) and me (operator), terms with each provider, data location, retention, privacy notice | OPEN; manager is the clinic contact; check with a data protection professional |
| NFR3 | Reliability: never create or change an appointment that was not verified; always confirm back to the patient | DECIDED |
| NFR4 | Running cost within 200 EUR per month, all-in, with the overage rules in section 2 | DECIDED in principle (decision record 004) |
| NFR5 | Pilot ready about 4 weeks after the clinic provides the inputs | DECIDED |
| NFR6 | Reception can operate the system day to day: pause switch, summary, short runbook | ASSUMPTION |

## 7. Constraints and assumptions

- C1: Google Calendar, one per physiotherapist; five physiotherapists work differently.
- C2: Scheduling preferences are not written down and must be documented before booking is automated.
- C3: SMS reminders need patient phone numbers and a valid basis for contact.
- C4: The clinic manager handles administrative matters, including privacy paperwork.
- A1: Volume is about 120 appointments a week; calls and messages unknown.
- A2: Reception is the single point of contact during the pilot.

## 8. Out of scope for phase 1

- WhatsApp channel (separate extension).
- Insurer bookings and insurance coverage answers.
- Medical or exercise advice.
- Autonomous rescheduling.

## 9. Open questions

1. Rules profile for each of the five physiotherapists (scheduling session).
2. Exact answers to the common questions.
3. Baseline tally of calls, messages and missed appointments.
4. SMS provider, message text, and consent wording.
5. Who at the clinic signs the data processing agreement and writes the privacy notice (manager).
6. Which insurers are accepted, for the reception handoff message.
7. Contact person in reception during the pilot.
8. Management approval of the proposal.
9. Pilot success threshold.

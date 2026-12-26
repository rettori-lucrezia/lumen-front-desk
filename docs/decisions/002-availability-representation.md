# Decision record 002: how availability is represented

- **Status:** Proposed. Validate at the scheduling session and with a prototype on a test calendar.
- **Date:** 26th December 2026

## Context

Five physiotherapists, each with their own Google Calendar and their own preferences about patients and appointments. The rules are not written down; reception "usually knows what to do". The client's main fear is reception having to correct bookings all day because the assistant offers appointments that a physiotherapist would not accept.

## Options

| Option | Description | Assessment |
|---|---|---|
| A | The assistant reads free time in all calendars and offers any free slot | Rejected: ignores unwritten rules and will offer unacceptable slots |
| B | Each physiotherapist marks the slots the assistant may offer with calendar events named "Reserva online", and a rules profile per physiotherapist is kept in configuration | Proposed |
| C | A separate booking tool that holds all availability and rules | Possible later; too heavy for a pilot |
| D | Capture every rule in a full rules engine | Rejected: too complex, and rules are not yet known |

## Decision

Option B. The assistant offers only slots inside "Reserva online" events, and checks the physiotherapist's rules profile (session types and lengths, patients accepted, breaks). Patients with special arrangements, and anything the profile does not cover, go to reception.

## Why

The physiotherapists stay in control through the calendar they already use. The rules that matter are written down once, in a profile, instead of being guessed. It is simple enough for a 4-week pilot.

## Trade-offs accepted

- Physiotherapists must keep the "Reserva online" events up to date.
- Less availability is offered at first than reception could handle manually.
- Profiles need review as people change how they work.

## Revisit when

- Maintaining the events becomes a burden.
- Many bookings still need correction after the first pilot weeks.
- A fifth or sixth physiotherapist or a second site is added.

## Evidence to collect

- Rules matrix from the scheduling session.
- Prototype: read only the "Reserva online" events from a test calendar.
- Correction rate by reception during the pilot.

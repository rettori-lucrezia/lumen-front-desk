# Decision record 003: reminders by SMS

- **Status:** Accepted for the channel; provider and wording to be decided.
- **Date:** 26th December 2026

## Context

No-shows are a real problem and the clinic has no reminder system. Many patients are not comfortable with technology and some do not check email regularly. The chat is opened from a link, so it cannot message patients by itself. WhatsApp is a later extension (CR-001).

## Options

| Option | Assessment |
|---|---|
| Email | Free, but not reliable for this patient group |
| SMS | Reaches everyone with a phone; per-message cost |
| WhatsApp message | Preferred by patients, but needs approval and templates; later |
| Reminder phone call | Reception time; defeats the goal |

## Decision

SMS, 24 hours before the appointment. The client chose it as the most straightforward option.

## Design notes

- Minimal text, no medical details. Example (Spanish): "Lumen Physio: le recordamos su cita mañana a las 10:00. Para cambiarla o cancelarla, llame al [teléfono] o use [enlace]."
- Cancellation stays possible by phone, because not every patient will use a link.
- A cancellation received through the assistant is confirmed to the patient and notified to reception.
- Need the patient's phone number and a valid basis for contacting them; wording to be agreed with the clinic's data protection contact.

## Trade-offs

- Per-message cost: about 520 reminders a month at the provider's price per message. To verify; it affects the 200 EUR limit (decision record 004).
- One-way reminders do not allow reply-to-cancel in phase 1.

## Revisit when

- WhatsApp is connected: move reminders there if patients prefer it and costs are lower.
- The cost per SMS makes the monthly limit unrealistic.

# Proposal v1 and the client's reaction

> Fictional scenario. Dr. Elena Ruiz is a simulated client: an AI model plays her, using the hidden brief. This is a portfolio exercise.

**Date:** 26th December 2026

## My proposal v1

Hi Elena,

Thank you for the detailed answers, they were very helpful.
And yes, I agree: let's start simple and improve later.

Here is what I propose.

PHASE 1: A PILOT
A chat assistant that patients open from a link (so there is no app to install).
It will:
- answer questions about prices, opening hours, location and parking
- book and cancel standard sessions on its own, confirm to the patient and notify reception
- pass rescheduling requests and anything unusual to reception, with a short summary
- send a reminder 24 hours before each appointment
- work in Spanish, and in English if time allows
- stay strictly on appointments: no medical questions, no insurance coverage answers (reception confirms those)
- collect only name, phone number and appointment details

Reception will be able to pause the assistant at any time.

NOT IN PHASE 1
WhatsApp, insurer bookings and automatic rescheduling. These depend on outside approvals or need to earn your trust first, so we can add them once the pilot works.

TIMELINE (about 4 weeks)
- Week 1: scheduling session with reception and the physiotherapists, requirements confirmed
- Week 2: core build: questions, availability, booking, handoff
- Week 3: testing with realistic conversations, reminders, data protection checks
- Week 4: pilot with your reception team, fixes, short training and handover

The month starts once I have the items below, which are needed to understand the basic requirements.

WHAT I NEED FROM YOU
1. A 30-45 minute session with reception and each physiotherapist, to write down availability and preferences.
2. The exact answers to the common questions (prices, hours, location, parking, how insurance is handled).
3. A simple two-week tally by reception of calls, messages and no-shows, so we can show the improvement afterwards.
4. One person in reception as my contact during the pilot.
5. A decision on how reminders should reach patients (email, SMS or WhatsApp later) and who at the clinic looks after data protection paperwork, such as the privacy notice.

COSTS
Setup (one-off): 4,000€ plus VAT, a fixed price for the scope described above. It covers discovery, build, testing, the pilot and handover. Payment: 50% at the start and 50% at the end of the pilot. Anything outside this scope (for example WhatsApp or automatic rescheduling) would be quoted separately before any work begins.

Monthly running costs: hosting and AI usage. I expect them to fit within your budget, and I will confirm with real figures in week 1. I recommend opening these accounts in the clinic's name, so the system always stays yours.

Ongoing support (optional): 100€ a month plus VAT, covering monitoring and small fixes (around 2 hours a month).

One question: does your budget of around 200€ a month cover only running costs, or also ongoing support?

NEXT STEP
Could we schedule the session with reception this week or next? Tell me which days suit you.

Best regards,
Lucrezia

## Client reply (verbatim)

Hi Lucrezia,
Thank you. This looks quite well thought out, and I like the idea of starting with a simple pilot rather than trying to automate everything immediately.
A few things, though.
The €4,000 setup fee is a little higher than I expected. I understand there's quite a bit of work involved, but I'll need to discuss that with our manager before committing. Could you explain whether there's any flexibility on the price?
Regarding the monthly budget, the €200 I mentioned was really what I had in mind for everything recurring, including support if possible. I don't want unexpected costs appearing later.
For reminders, SMS would probably be the most straightforward. Many of our patients aren't particularly comfortable with technology, and some don't regularly check email.
As for the privacy notice, our manager normally handles administrative matters. I'll ask her to speak with you.
I can arrange a meeting with reception next week. Tuesday or Wednesday morning would probably work, but I'll need to confirm with everyone.
One more thought: I'd really like WhatsApp included if possible. A lot of our patients already use it to contact us, and I think asking them to switch to a separate chat link might not be ideal.
Could we perhaps include WhatsApp from the beginning without increasing the cost too much?
And please bear in mind that I still want this operational within a month. We really need some relief at reception.
Best,
Elena

## Takeaways

- Price: not a refusal; she needs something to take to her manager.
- Monthly: 200 EUR is the limit for everything recurring, including support.
- Reminders: SMS (decided by the client).
- WhatsApp: a scope-change request (see `docs/change-requests/CR-001-whatsapp.md`).
- Action: reply with a flexible-terms offer; keep the date by moving WhatsApp to a later phase.

# Cost — MailDesk

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹34,000
- Total in paise for payment APIs: 3400000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,800 | 680000 |
| Implement the approved pilot workflow | ₹18,700 | 1870000 |
| Acceptance tests and defect corrections | ₹5,100 | 510000 |
| Deployment instructions and handover | ₹3,400 | 340000 |
| **Total** | **₹34,000** | **3400000** |

## Payment schedule
- Advance, on accepted quote: ₹17,000 (1700000 paise)
- Final, on the agreed review gate: ₹17,000 (1700000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Full mailbox migration, autonomous sending, multiple inboxes. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| MD-01 rule order/conflict/case/no-match behavior | Client owner | Open — blocker | M1; blocks rules |
| MD-02 approved label set and initial literal rules | Client owner | Open — blocker | M1; blocks rules |
| MD-03 saved-reply variables/body limits/handled-locally semantics | Client owner | Open — blocker | M1; blocks replies |
| MD-04 owner roles/assignment/reassignment/task states | Client owner | Open — blocker | M1; blocks tasks/queue |
| MD-05 reminder timing/channel/time zone/due rules | Client owner | Open — blocker | M1; blocks reminders |
| MD-06 export columns/audit fields/retention | Client owner | Open — blocker | M2; blocks export |
| MD-08 acceptance signatory and seeded inbox/owner fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| MD-07 owner work queue and export/audit included at ₹34,000 | Studio lead + Client owner | Resolved for this pilot | Added to PRD/SCOPE; Gmail/send/multiple inboxes remain excluded |
| MD-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |

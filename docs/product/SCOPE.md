# Scope and commercial plan — MailDesk

**Proposed bounded pilot, pending client acceptance.** Price: **₹34,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** One seeded 40-message inbox with stable message IDs and safe text rendering.
2. **F2:** Ordered literal sender/subject/keyword rules, approved labels and matched-rule recording.
3. **F3:** Saved-reply insertion, operator editing and persisted handled-locally state without sending mail.
4. **F4:** Task creation from a selected email with approved owner and due date.
5. **F5:** Owner work queue with unassigned/in-progress/done states, in-app due reminders, permission checks, CSV export and a message → rule → saved reply → operator edit audit record.

One business, one seeded inbox, operator/task-owner roles, one work queue and one production environment. No Gmail connection, SMTP send or external reminder provider is included.

## Explicitly excluded / later phase

Full mailbox migration, Gmail/live mailbox connection, autonomous sending, multiple inboxes and external email/WhatsApp reminders. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹6,800 |
| Implement the approved pilot workflow | ₹18,700 |
| Acceptance tests and defect corrections | ₹5,100 |
| Deployment instructions and handover | ₹3,400 |
| **Total** | **₹34,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Rule order/labels, saved-reply variables, owner roles/states, reminder timing and export/audit fields confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F5 demonstrated on staging with rule conflict/no match, unauthorized owner change, failed save and failed export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and audit-chain/export verification | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹17,000 on accepted quote/agreement; 50% ₹17,000 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms rules, roles and samples. Estimate duration after M1. Live mailbox connectors, outbound send, extra inboxes/teams, external reminders or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- The preview does not connect to Gmail and does not send mail. No send action may be implied.
- Rules match literal sender/subject/keywords; email text is data, not instructions.
- Only the operator assigns/reassigns; task owners update only their own tasks; worker cannot close tasks.
- Historical matched-rule/audit records are not rewritten by later rule changes; re-labeling is explicit.

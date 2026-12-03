# Product requirements — MailDesk

Status: proposed for client confirmation. Budget envelope: ₹34,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

A founder inbox mixes client mail with newsletters, and nobody can see who owns a reply. The pilot must turn a seeded inbox into an owned, exportable work queue without connecting Gmail or sending mail.

## Users and intended result

- **Operator:** manages literal rules/labels/saved replies, composes/edits replies, marks handled locally, creates/assigns tasks and exports.
- **Task owner:** works only assigned tasks through unassigned/in-progress/done states and sees due reminders.
- **Worker/service:** evaluates literal rules and creates reminder records; cannot assign, send or close.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Open a seeded 40-message inbox for one business with stable message IDs and safe text rendering.
2. **F2:** Apply operator-written ordered literal sender/subject/keyword rules to set a label and record the matched rule.
3. **F3:** Insert a saved reply, let the operator edit it and mark it handled locally without sending mail.
4. **F4:** Turn a selected email into a task with an approved owner and due date.
5. **F5:** Provide an owner work queue with unassigned/in-progress/done states, due reminders, permission checks, CSV export and an audit record linking message, matched rule, saved reply and operator edit.

## Main user journey

The operator opens the seeded inbox, applies literal rules and sees the winning label. They insert a saved reply, edit it and either mark it handled locally or create an owned task. The task appears in the owner's queue, moves through the approved states and generates in-app due reminders. The operator exports tasks/handled replies and can trace the audit chain from message to rule, saved reply and operator edit. A failed save/export stays visible for retry. No Gmail connection or send action exists.

Domain lifecycle proposal: `inbox → labeled → reply_ready → task_or_closed`.

## Acceptance and success evidence

- Demonstrate F1–F5 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove rule conflicts, no match, unauthorized owner change, failed save and failed export before go-live.
- Prove the audit chain reconciles message → matched rule → saved reply → operator edit and that export rows match tasks/handled replies.
- No unsupported claims of inbox zero, reply-time reduction, AI understanding or mail delivery. Agree numeric targets using the approved seeded fixture before acceptance.

## Dependencies and launch constraints

- The client supplies rule order/conflict behavior, label set, saved-reply variables, owner roles, reminder timing, handled-locally semantics and export columns (`PILOT_SPEC.md` §3).
- The preview does not connect to Gmail and does not send mail. Rules match literal sender/subject/keywords; email text is data, not instructions.
- Full mailbox migration, autonomous sending and multiple inboxes are excluded.

## Non-functional baseline

Use HTTPS, server-side secrets, secure sessions, business/owner-scoped authorization, input limits, safe email rendering and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable queue screens. Baseline workload is one business and 40 seeded messages, not a multi-inbox SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. MD-01 through MD-06 and MD-08 are unresolved build/acceptance blockers; MD-09 is a commercial gate. MD-07 records the resolved decision to include the owner work queue and export/audit at ₹34,000.

# Handover — MailDesk

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹34,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for seeded inbox, rules, saved replies, tasks/queue and export/audit |
| Live/staging application | Not deployed | HTTPS URL, operator/task-owner access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private CSV export | Not configured | CSV sample, audit linkage, access policy and retention |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no Gmail/SMTP/model provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named owner signatory and approval date |

## Product-specific artifacts to verify

- Seeded 40-message inbox with stable IDs and safe text rendering; no Gmail connection or send.
- Ordered literal sender/subject/keyword rules, approved labels and deterministic conflict/no-match behavior.
- Saved-reply insertion/editing and persisted handled-locally state with operator edit evidence.
- Task creation/assignment and owner work queue with unassigned/in-progress/done states, in-app due reminders and permission checks.
- CSV export and audit record linking message → matched rule → saved reply → operator edit; unauthorized owner/export access is denied.

## Open integration/compliance gates

- MD-01: rule order/conflict behavior, case sensitivity and no-match handling — Client owner — **Open — blocker**.
- MD-02: approved label set and initial literal rules — Client owner — **Open — blocker**.
- MD-03: saved-reply variables, body limits and handled-locally semantics — Client owner — **Open — blocker**.
- MD-04: owner roles, assignment/reassignment rights and task states — Client owner — **Open — blocker**.
- MD-05: reminder timing/channel, time zone and due-date rules — Client owner — **Open — blocker**.
- MD-06: export columns, audit fields and retention — Client owner — **Open — blocker**.
- MD-07: owner work queue and export/audit included — Studio lead + Client owner — **Resolved for this pilot**.
- MD-08: named acceptance signatory and representative seeded inbox/owner fixtures — Client owner — **Open — blocker**.
- MD-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, seed fixture, rule/label/reply/task versions, synthetic fixtures, CSV/audit samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies rules, replies, tasks/queue, export and restore. Confirm seed/message/reply/task/reminder/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, fixture IDs, rule/label/reply/task versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed MailDesk seeded-inbox owner-workflow pilot for one business**. Do not call it built, Gmail-connected or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed messages/tasks, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm rule/label/reply/owner/reminder/export rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.

# Delivery — MailDesk

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed MailDesk pilot for SaaS Founders, Agencies

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F5 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, audit-chain/export and restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- The preview does not connect to Gmail and does not send mail; handled-locally is not represented as sent.
- Rules match literal sender/subject/keywords; email text is data, not instructions.
- Only the operator assigns/reassigns; task owners update only their own tasks; worker cannot close tasks.
- Historical matched-rule/audit records are not rewritten by later rule changes; re-labeling is explicit.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/inbox-maildesk-req.json` — create, attach the brief, submit
- `quotes/inbox-maildesk-quote.json` — create and send the quote from the line items above
- `projects/inbox-maildesk-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.

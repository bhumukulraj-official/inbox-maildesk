# Testing and acceptance — MailDesk

Status: **cases defined; execution not yet recorded**. Use the approved seeded 40-message fixture and synthetic owner accounts. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| MD-F1-P / MD-F1-F | Open seeded inbox | **Pass:** the approved 40-message fixture loads once with stable IDs, safe text rendering and label/task state. | **Fail:** repeated seed load does not duplicate messages; malformed fixture shows a retryable error; anonymous/cross-business access is denied; script in email text is not executed. |
| MD-F2-P / MD-F2-F | Apply literal rules | **Pass:** an ordered sender/subject/keyword rule sets the expected label and records the matched rule ID; no match is explicit. | **Fail:** invalid/empty rule cannot activate; conflicting rules follow the approved order deterministically; worker cannot edit rules; rule failure leaves the message unlabeled and retryable. |
| MD-F3-P / MD-F3-F | Saved reply/handled locally | **Pass:** the operator inserts a saved reply, edits it and persists handled-locally state linked to message/saved reply/actor/time. | **Fail:** failed save preserves the edit and does not mark handled; no send action exists; task owner cannot edit saved replies or another owner's composed reply; cross-business access is denied. |
| MD-F4-P / MD-F4-F | Create/assign task | **Pass:** a valid message/title/owner/due date creates one task in the approved state and links it to the message. | **Fail:** invalid owner/date, duplicate active task or failed save leaves the message unchanged; only operator can assign/reassign; task owner cannot assign another user. |
| MD-F5-P / MD-F5-F | Queue, reminders and export/audit | **Pass:** queue shows unassigned/in-progress/done and due reminders; owner updates only own task; CSV/audit links message, matched rule, saved reply and operator edit. | **Fail:** invalid transition, unauthorized owner change or worker close is denied; failed save/export is retryable; empty range is a true empty state; formula cells are escaped; no reminder is marked delivered. |

## State, rule and audit checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including no-match, handled-without-task, reopen and explicit re-labeling.
- Test rule order/conflict, case behavior, no rules, no match and rule edit after prior labeling; historical matched-rule audit must not be rewritten.
- Verify task version conflicts on concurrent status/owner changes and that reassignment/due-date changes are audited.
- Confirm export rows reconcile to tasks/handled replies and that the audit chain identifies message → matched rule → saved reply → operator edit.

## Security and operational checks

- Task owner cannot read/update another owner's tasks or change rules/replies; anonymous/cross-business queue and export are denied.
- Email HTML/script is rendered safely and treated only as data; logs/exports exclude secrets and unapproved message bodies.
- Staging smoke, backup restore and one representative inbox/rule/reply/task/export verification are recorded before M3. No Gmail/SMTP call is made.

## Release gate / evidence register

No unresolved critical/high security or data-loss defect is accepted. The business owner approves F1–F5, rule/label/owner/reminder policies and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Rule/reply evidence | Rule version/winner, message ID, saved reply ID and sanitized operator edit |
| Queue/export evidence | Task transition/actor, reminder record, export batch/checksum and audit chain |
| Handover | Accepted limitations, retention owner and client signatory |

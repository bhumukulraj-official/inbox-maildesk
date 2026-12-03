# Architecture — MailDesk

Status: proposed minimal design for the ₹34,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a seeded 40-message inbox.** Modules: identity/business configuration → seeded inbox → ordered literal rules/labels → saved replies/composer/handled-locally → task assignment → owner work queue/in-app reminders → CSV export/audit → error handling. Every mutation passes server-side validation and business/owner authorization. No Gmail, SMTP or model adapter exists.

Data flow: seeded message → literal rule evaluation → label/matched rule → saved reply/operator edit → handled locally or task → owner queue/reminder → export/audit. Rule evaluation and export are synchronous at the approved 40-message volume. Failed save/export leaves visible retryable state; no mail is sent.

## Conceptual data model and access

- `EmailMessage(id,businessId,seedKey,sender,subject,body,labelId,matchedRuleId,handledLocallyAt,handledBy)` — Operator read/write; Task owner read permitted fields; Worker read/evaluate.
- `LabelRule(id,businessId,field,matchText,labelId,priority,enabled)` — Operator read/write; Worker read. Unique approved priority per business.
- `SavedReply(id,businessId,name,body,variables,version)` — Operator read/write; Task owner read if permitted; Worker read.
- `ComposedReply(id,messageId,savedReplyId,savedReplyVersion,body,handledLocally,editedBy,editedAt)` — Operator read/write; Task owner read own if permitted; Worker read.
- `Task(id,businessId,messageId,title,ownerId,dueAt,status,version,notes,createdBy,createdAt)` — Operator read/write/assign; Task owner read/update own status/notes; Worker read/create reminders only.
- `Reminder(id,taskId,dueAt,status,createdBy,createdAt)` — Operator/Task owner read; Worker create. In-app only; no delivered claim.
- `ExportBatch(id,businessId,rangeStart,rangeEnd,status,rowCount,checksum,createdBy)` — Operator read/create; Worker render/update.
- `AuditEntry(actor,action,resource,messageId,matchedRuleId,savedReplyId,composedReplyId,taskId,timestamp,outcome)` — Operator read; service append.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys preserve the message → rule → saved reply → composed reply → task chain. Seeded message keys are unique to prevent duplicate loads. Exact indexes/retention are implemented after MD-01 to MD-06 close.

## State flow and invariants

`inbox → labeled → reply_ready → task_or_closed`

- Rule match: `inbox → labeled`; no match remains `inbox` with an explicit no-match state.
- Saved reply inserted/edited: `labeled|inbox → reply_ready`; persisted handled-locally may close without a task.
- Task created: `reply_ready|labeled|inbox → task_or_closed` with task state `unassigned` or `in_progress`; task completion closes the work item.
- Reopening a handled/closed item requires an operator reason and preserves prior audit/export evidence.
- Rule changes do not rewrite historical matched-rule audit records; re-labeling is an explicit operator action.

Reject invalid task transitions, stale-version owner changes and actions that do not apply to the current state. Worker cannot assign or close. Failed save/export preserves retryable state and visible evidence.

## Security and privacy model

- Single-business scope. Every message, rule, reply, task, reminder and export query checks business and owner scope; no public routes.
- Use one maintained auth mechanism with secure sessions. Operators manage configuration/assignment/export; task owners update only own tasks; worker evaluates rules/creates reminders only.
- Render email bodies as safe text/sanitized content. Validate rule fields/match text, saved-reply variables, owner IDs, due dates and export ranges; parameterize database access.
- Record audit entries for rule changes, handled-locally, assignment, status, reminder and export actions; redact sensitive bodies/tokens from logs.
- Use the approved seed only. No Gmail/SMTP credentials, mailbox sync or external reminder provider is required. Agree retention/backup before any real data is introduced.

## Product-specific safety / design decisions

- No Gmail connection and no send action; handled-locally is not represented as sent.
- Rules are literal and ordered; email text is data, not instructions.
- Only operator assigns/reassigns; worker cannot close tasks; historical audit is not rewritten.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.

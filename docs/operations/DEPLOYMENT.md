# Deployment, integrations and operations — MailDesk

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, export storage or production URL exists yet. Runtime: one Next.js full-stack application with a seeded 40-message inbox, server-side rules/task/export modules and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private CSV-export storage.
- Client owner supplies rule order/conflict/case/no-match behavior (MD-01), approved label set/initial literal rules (MD-02), saved-reply variables/body limits/handled-locally semantics (MD-03), owner roles/assignment/task states (MD-04), reminder timing/channel/time zone/due rules (MD-05), export columns/audit fields/retention (MD-06), representative seeded inbox/owner fixtures and acceptance signatory.
- No Gmail, SMTP, model or external notification account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify the seeded 40-message fixture, deterministic literal rule order/conflicts, saved-reply editing/handled-locally state, owner queue/in-app reminders and CSV/audit export with synthetic users. Confirm no email is sent and no Gmail account is connected. Any future Gmail/send/multiple-inbox integration needs a new ADR, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production businesses, databases and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator/task-owner sessions.
- `SEED_INBOX_PATH`, `SEED_MESSAGE_COUNT=40`, `SEED_MESSAGE_MAX_CHARS` — approved seeded inbox.
- `RULE_ORDER_MODE`, `RULE_CASE_SENSITIVITY`, `NO_MATCH_LABEL`, `LABEL_SET_VERSION` — deterministic literal rules.
- `SAVED_REPLY_VARIABLES`, `SAVED_REPLY_MAX_CHARS`, `HANDLED_LOCALLY_SEMANTICS` — reply/handled behavior.
- `TASK_STATES`, `TASK_ASSIGNMENT_RULE`, `REMINDER_TIME_ZONE`, `REMINDER_LEAD_TIMES`, `REMINDER_CHANNEL=in_app` — owner queue and reminders.
- `EXPORT_COLUMNS`, `AUDIT_FIELDS`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit real email content, saved replies, task/owner data, credentials or session secrets. Use synthetic messages until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F5 smoke and failure cases: rule conflict/no match, invalid saved reply, unauthorized owner change, invalid task transition and failed export.
4. Verify hand-checked literal labels/rule order, saved-reply insertion/edit/handled state, task assignment/queue/reminder and CSV/audit linkage from message → rule → saved reply → operator edit. Confirm no send/Gmail call and task-owner permissions hold.
5. Deploy production only after client approval. Record version, migration, rule/label/reply/task versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/technical contact owns database/export backups and message/task/audit retention. Proposed baseline until MD-06/MD-08 close: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Seed/message/reply/task/reminder/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe rule/label errors, task transition/assignment failures, reminder projection errors, export failures, database health and backup age. Alert through one client-approved channel without message/reply/task payloads or secrets. No external per-message provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect rule/label/task state:** pause affected mutations/export, preserve rule/task versions and audit, obtain owner correction and identify affected messages/tasks; never claim an email was sent.
- **Message/task exposure:** revoke affected sessions/exports, stop public sharing, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Database/storage outage:** keep messages unlabelled/tasks unexported, preserve retryable state and reconcile export IDs after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.

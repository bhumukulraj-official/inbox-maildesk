# 20 — Feature F1: Open Seeded Inbox (Golden Example) · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** yes
**Run after:** `16-cross-cutting-foundations.md` (and `14`, `15` must all be green)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md §2 (F1)`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S4,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** none yet (use foundations from `14`–`16`; **your output becomes the golden example** for `21`+)
**Gate:** `MD-08` (representative 40-message fixture or approved synthetic fallback in `_state/SPEC-LOCK.md`) and `MD-04` (Task-owner permitted message fields)
**Human inputs needed:** Representative 40-message seed fixture if `MD-08` closed; otherwise confirmed synthetic fallback
**Produces:** Inbox domain module (`src/domain/inbox.ts`), seed-loader guard & inbox API route/Server Action, `/inbox` page with label/status filter, unit + PG integration tests (`MD-F1-P`, `MD-F1-F`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer implementing MailDesk's first vertical slice (F1) cleanly enough to serve as the codebase's golden example.

## Context
- **F1 (`PILOT_SPEC.md §2`):** Operator or authorized Task owner opens one seeded 40-message inbox (`EmailMessage`) with optional label/status filters.
- **Validation & Safety:** Only the approved `SEED_INBOX_PATH` fixture loads (exact `SEED_MESSAGE_COUNT=40`, body bounded by `SEED_MESSAGE_MAX_CHARS`); `seedKey` uniqueness prevents duplicate messages on reload (`MD-F1-F`); malformed fixture fails cleanly with retryable error and zero partial inserts. Render email sender/subject/body strictly as plain text / safe escaped content (script tags in email text must never execute — `MD-F1-F`).
- **Permissions (`PILOT_SPEC.md §F1`, `SPEC-LOCK.md`):** Anonymous and cross-business access denied; Task owner sees only permitted message/task fields per `MD-04` lock.
- **Golden Example Standard:** Keep domain logic in plain functions (`src/domain/inbox.ts`), Next.js route/page glue thin, domain naming strict (`EmailMessage`, `seedKey`, `handledLocallyAt`) and zero AI boilerplate.

## Task
1. Build pure inbox domain/validation functions (`validateSeedFixture`, `filterMessages`, `toPermittedMessageView` stripping disallowed fields for `Task owner`).
2. Build server-side inbox loader/query service (`loadApprovedSeedInbox`, `listInboxMessages`) scoped by `businessId` and role, using `16` error envelope and redacting logger (never log `EmailMessage.body`).
3. Build `/api/inbox` (GET with validated `labelId`/`status` query filters + POST idempotent seed reload for Operator only) and `/inbox` UI displaying the 40 messages, filter controls, truthful empty state (`"No messages match your filters"`), retryable error banner on load/seed failure and safe plain-text message detail view.

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md`, `PLAN.md`, `14` schema/seed and `15`/`16` auth/error/logger helpers.
2. **Plan:** ≤ 6 bullets naming exact F1 files, role-projection rules (`MD-04`) and tests for `MD-F1-P` / `MD-F1-F`.
3. **Tests first:** write unit + real-PG integration tests before implementation:
   - `MD-F1-P`: approved 40-message fixture loads once with stable IDs and label/handled/task state; filters return matching rows.
   - `MD-F1-F`: repeated seed load stays at 40 messages; malformed fixture rejects without partial writes; anonymous & cross-business access return `401`/`403`; Task owner only sees permitted fields; `<script>alert(1)</script>` in body renders as literal text, never HTML/script.
4. **Implement:** build F1 vertically (domain → service/API → `/inbox` UI).
5. **Verify:** run format, lint, typecheck, F1 unit/integration tests and `next build`.
6. **Self-review the diff:** trim noise, verify golden-example clarity and check no email body is logged.

## Constraints
- Follow `AGENTS.md`. Your code structure, naming and test layout become the **Anchor** for `21`–`39`.
- Standards: `02-STANDARDS.md §S1` (deny-by-default auth + `businessId` scope; text-only XSS defense), `§S4` (semantic list/table, keyboard filter controls, empty/error states), `§S6` (Zod validation, capped pagination, uniform error envelope), `§S7` (no mocking unit under test).
- Do not build: Gmail/IMAP OAuth, live mailbox sync, outbound send button, or literal rule matching (`21`).

## Acceptance (done means)
- [ ] `MD-F1-P` & `MD-F1-F` unit + real-PG integration tests pass with case IDs in test names
- [ ] Email body containing `<script>` or HTML renders strictly as inert text
- [ ] Repeated seed load is idempotent (`40` messages); malformed fixture shows retryable error with zero partial DB rows
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If idempotent seed loading or role field projection hits a schema conflict after 3 attempts, stop and report the exact DB error or `MD-04` ambiguity.

## Output contract
Finish with a **verification report**: (1) files changed (mark the golden-example paths clearly), (2) commands run and results, (3) case IDs covered (`MD-F1-P`, `MD-F1-F`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (XSS-safe message rendering, role field projection, golden-example style). Propose Conventional Commit `feat(inbox): implement F1 seeded inbox view and idempotent load`.

## Stop and ask if
`MD-08` or `MD-04` Task-owner permitted message fields lack approval in `_state/SPEC-LOCK.md`, or a new package seems needed.

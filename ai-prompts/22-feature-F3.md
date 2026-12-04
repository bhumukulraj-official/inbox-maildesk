# 22 — Feature F3: Saved Replies & Handled Locally · MailDesk

**Stage:** Build
**Mode:** Agent · **Fresh chat:** no
**Run after:** `20-feature-F1.md`, `21-feature-F2.md`
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md §2 (F3) & §"State and action rules"`, `docs/product/SCOPE.md`, `docs/engineering/TESTING_STRATEGY.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S4,§S5,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** F1 golden files (`20-feature-F1.md`) and F2 (`src/domain/rules.ts`)
**Gate:** `MD-03` (saved-reply variables, body limits, handled-locally & reopen semantics) and `MD-04` (Task owner visibility on `SavedReply`/`ComposedReply`)
**Human inputs needed:** Approved `MD-03` policy if still marked as assumption in `_state/SPEC-LOCK.md`
**Produces:** Saved-reply & composer domain module (`src/domain/replies.ts`), `/api/saved-replies` + `/api/messages/[id]/reply` + reopen route, composer UI (with explicit no-send copy & draft preservation on error), unit + PG integration tests (`MD-F3-P`, `MD-F3-F`), `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior full-stack TypeScript engineer building MailDesk's saved-reply variable substitution, local reply composer and handled-locally persistence with zero outbound mail capability.

## Context
- **F3 (`PILOT_SPEC.md §2`):** Operator manages `SavedReply` templates, inserts a template onto an `EmailMessage`, resolves only approved `MD-03` variables (e.g., sender name/subject), edits the body within `SAVED_REPLY_MAX_CHARS`, saves `ComposedReply` (`savedReplyId`, `savedReplyVersion`, `editedBy`, `editedAt`), and marks `handledLocally` (`labeled|inbox → reply_ready`, or `task_or_closed` if closed locally without a task).
- **Critical invariants (`SCOPE.md`, `PILOT_SPEC.md`):** NO send action, NO SMTP/Gmail call, and `handledLocally` MUST NEVER be labeled or represented as `"sent"`. Failed saves preserve the operator's edited body in the UI with a retryable error and leave `handledLocally` unset (`MD-F3-F`). Reopening a locally closed message requires an operator reason and keeps prior audit evidence.
- **Permissions (`PILOT_SPEC.md`, `SPEC-LOCK.md`):** Only `Operator` edits `SavedReply` or composes/marks handled; `Task owner` cannot edit saved replies or another owner's composed reply; anonymous/cross-business denied.

## Task
1. Build pure domain logic `src/domain/replies.ts`: allow-listed variable substitution from approved message fields only (HTML/script safe, unknown variables rejected or kept literal per `MD-03`), `SAVED_REPLY_MAX_CHARS` validation, and state transitions (`labeled|inbox → reply_ready`, local close `→ task_or_closed`, reopen requiring non-empty reason).
2. Build server endpoints/services for `SavedReply` CRUD, `ComposedReply` save/mark-handled-locally (inside a DB transaction updating `EmailMessage.handledLocallyAt`/`handledBy` and writing `AuditEntry`), and operator reopen — all enforcing `Operator` + `businessId` and logging zero unredacted reply bodies.
3. Build UI: saved-reply list (empty state shows `"Create saved reply"` and zero fake composer content), message reply composer with `"Mark handled locally (no email sent)"` action, and UI state preserving unsaved edits on API failure (`MD-F3-F`).

## Process
1. **Explore (read-only):** inspect F1/F2 anchor files, `SPEC-LOCK.md` (`MD-03`, `MD-04`), and `14` `SavedReply`/`ComposedReply` tables.
2. **Plan:** ≤ 6 bullets naming files, approved variable whitelist (`MD-03`), reopen target state and `MD-F3-P`/`MD-F3-F` tests.
3. **Tests first:** write unit + PG integration tests before code:
   - `MD-F3-P`: operator inserts saved reply, approved variables resolve safely, edits body and persists `ComposedReply` + `handledLocallyAt`/`handledBy` + `AuditEntry`.
   - `MD-F3-F`: unapproved variable or oversize body rejected; simulated DB/save error leaves `handledLocally` unset and returns retryable error; no send endpoint/action exists; `Task owner` cannot edit `SavedReply` or `ComposedReply` (`403`); cross-business denied; reopen without reason rejected.
4. **Implement:** write `src/domain/replies.ts`, routes/services and UI preserving edited textarea state on failed submit.
5. **Verify:** run format, lint, typecheck, tests and build.
6. **Self-review the diff:** verify zero outbound email imports/links and zero `reply.body` values in structured logs.

## Constraints
- Follow `AGENTS.md` and mirror `20-feature-F1` golden style.
- Standards: `02-STANDARDS.md §S1` (allow-list variable resolution, Operator auth + `businessId`, body redaction in logs), `§S4` (live error/status announcement, labelled textarea), `§S5` (no false success on failed save), `§S6` (transactional `AuditEntry`), `§S7` (unit + PG tests).
- Do not build: "Send email" button, SMTP client, email-tracking pixels or AI reply drafting.

## Acceptance (done means)
- [ ] `MD-F3-P` and `MD-F3-F` unit + real-PG integration tests pass
- [ ] Failed save keeps `handledLocally` false/null in DB and preserves draft text in UI
- [ ] Zero send action exists anywhere in routes or UI; reopen requires operator reason and preserves prior audit
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If saved-reply variable parsing or reopen state transitions conflict with `PILOT_SPEC.md` after 3 attempts, stop and surface the ambiguity against `MD-03`.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (`MD-F3-P`, `MD-F3-F`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (variable allow-list, no-send enforcement, failed-save preservation). Propose Conventional Commit `feat(replies): implement F3 saved replies and handled-locally state`.

## Stop and ask if
`MD-03` lacks approval in `_state/SPEC-LOCK.md`, or any requirement asks to deliver or simulate sending email externally.

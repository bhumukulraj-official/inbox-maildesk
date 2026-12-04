# 16 — Cross-Cutting Foundations (Run BEFORE 20+) · MailDesk

**Stage:** Start (prerequisite to all `20+` feature prompts)
**Mode:** Agent · **Fresh chat:** no
**Run after:** `14-data-model.md`, `15-auth-permissions.md` (and BEFORE `20-feature-F1.md` or any `20+` prompt)
**Attach / @-reference:** `ai-prompts/_state/PLAN.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S5,§S6,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/env.ts` and DB client from `14`
**Gate:** none
**Human inputs needed:** none
**Produces:** Structured redacting logger, request ID middleware/helper, uniform error envelope (`{ error: { code, message, details? } }`), `/api/health/live` & `/api/health/ready`, security headers (HSTS/CSP/`nosniff`/frame/referrer), `Task.version` optimistic-lock helper (`409`), transaction/idempotency/audit helpers, injectable `Clock`/`IdGenerator`, unit/integration tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a staff TypeScript engineer building MailDesk's shared observability, error, security-header and concurrency foundations once so feature slices stay minimal.

## Context
- `02-STANDARDS.md §S1, §S5, §S6`: every MailDesk feature needs uniform errors, structured JSON logs that redact `EmailMessage.body`, `ComposedReply.body`, passwords, cookies and `SESSION_SECRET`, health endpoints, strict CSP/HSTS headers, shared Zod validation, `Task.version` 409 conflict checks and append-only `AuditEntry` writing.
- `02-STANDARDS.md §S7`: deterministic tests require injectable `Clock` (`now()`) and `IdGenerator` across domain logic.
- This prompt MUST complete before `20-feature-F1.md` so F1 becomes the clean golden example.

## Task
Implement shared cross-cutting primitives in `src/lib/` (or `PLAN.md` paths):
1. **Env & Health:** finalize startup env validation (`src/env.ts`) and add `/api/health/live` (200) and `/api/health/ready` (verifies PostgreSQL connectivity, returns 503 without leaking connection strings on failure).
2. **Logger & Redaction:** structured JSON logger emitting `level`, `timestamp`, `requestId`, `event` with recursive key/value redaction stripping `password`, `cookie`, `authorization`, `SESSION_SECRET`, `DATABASE_URL`, `body`, `editedBody`, `sender`, `subject` unless explicitly safe metadata.
3. **Error Envelope & Headers:** `AppError` mapping to HTTP `400`/`401`/`403`/`404`/`409`/`422`/`429`/`500` with `{ error: { code, message, details? } }` (never stack traces/SQL); Next.js security headers (`Content-Security-Policy` blocking inline/eval scripts, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `X-Frame-Options: DENY` / `frame-ancestors 'none'`, HSTS in HTTPS prod).
4. **Concurrency, Audit & Determinism:** `assertVersionMatch` helper (`409 Conflict` on stale `version`), `appendAuditEntry` transactional helper, and `Clock` / `IdGenerator` interfaces with real + deterministic test implementations.

## Process
1. **Explore (read-only):** inspect `PLAN.md`, `src/env.ts`, `next.config.*` and auth guards from `15`.
2. **Plan:** ≤ 6 bullets listing shared modules, header policy and redaction keys.
3. **Tests first:** write unit/integration tests for: log redaction (verifying email `body` and `SESSION_SECRET` never appear in output), error envelope codes (incl. `409`), security headers present, `/api/health/ready` green vs DB error 503, and `version` mismatch returning `409`. Confirm failure first.
4. **Implement:** write the shared modules and health routes.
5. **Verify:** run format, lint, typecheck and all unit/integration tests.
6. **Self-review the diff:** confirm zero feature-specific logic leaked into shared helpers and zero unapproved dependencies added.

## Constraints
- Follow `AGENTS.md`. Keep helpers small and single-purpose; no generic `utils.ts` dumping ground.
- Standards: `02-STANDARDS.md §S1` (headers, error handling, V16 logging redaction), `§S5` (fail-fast config, health endpoints, JSON stdout logs), `§S6` (uniform error envelope, `409` version guard), `§S7` (injectable clock/IDs).
- Do not build: business domain logic for F1–F5 (`20`–`24`).

## Acceptance (done means)
- [ ] Logs never emit secrets, cookies or email/reply bodies in unit test probes
- [ ] `/api/health/live` and `/api/health/ready` work accurately against real PostgreSQL
- [ ] Security headers (CSP, `nosniff`, `frame-ancestors 'none'`, Referrer-Policy) applied on responses
- [ ] Uniform error envelope + `Task.version` 409 helper + `appendAuditEntry` + injectable `Clock`/`IdGenerator` tested and green
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If Next.js CSP headers break Next.js hydration scripts or health routes fail after 3 attempts, stop and report the exact Next.js config and header conflict.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs (foundation for `MD-F1`..`MD-F5` & `State/version`), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (CSP headers, log redaction list, health endpoints). Propose Conventional Commit `feat(core): add structured logging, error envelope, health checks and concurrency helpers`.

## Stop and ask if
CSP requirements conflict with an approved Next.js setup, or `DEPLOYMENT.md` requires a specific health URL convention not yet locked.

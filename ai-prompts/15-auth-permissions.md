# 15 — Authentication, Sessions & Role Authorization · MailDesk

**Stage:** Start
**Mode:** Agent · **Fresh chat:** no
**Run after:** `14-data-model.md` (DB schema and synthetic users exist)
**Attach / @-reference:** `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `docs/product/PILOT_SPEC.md §2`, `docs/architecture/ADR.md §ADR-003`, `docs/architecture/ARCHITECTURE.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S4,§S7`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/env.ts` and DB client from `14`
**Gate:** `MD-04` and `SPEC-LOCK.md` auth library decision approved
**Human inputs needed:** none (uses synthetic dev/test users)
**Produces:** Auth/session module, login/logout handlers & login page, CSRF protection, login rate limiter, server-side `requireAuth` / `requireRole` / `scopeBusiness` / `requireTaskAccess` guards, role denial tests, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior application-security engineer implementing MailDesk's authentication, session lifecycle and server-side RBAC.

## Context
- Roles (`PILOT_SPEC.md §2`, `ADR-003`):
  - **Operator:** full business-scoped access (rules, labels, saved/composed replies, handled-locally, task creation/assignment/reassignment, queue, export, audit).
  - **Task owner:** reads/updates only assigned tasks and permitted linked fields; cannot edit rules, saved replies, other owners' tasks/replies, assign/reassign or export.
  - **Worker/service:** internal context for rule evaluation and creating due `Reminder` records; forbidden from editing rules, assigning or closing tasks.
  - **Anonymous / Cross-business:** zero access; no public signup (`PILOT_SPEC.md §2`).
- `02-STANDARDS.md §S1` (ASVS L2 V6/V7/V8): Argon2id password hashing, login rate limit, `HttpOnly`/`Secure`/`SameSite` cookie, session rotation on login, server-side logout invalidation, CSRF protection on cookie mutations, paste-friendly login (`§S4`).

## Task
1. Implement login/logout using the locked auth mechanism in `PLAN.md`, Argon2id password hashing, server-stored/revocable session records rotated on login, `HttpOnly`/`Secure` (in prod)/`SameSite=Lax` cookies, login rate-limiting and CSRF validation on cookie-authenticated mutations. No public registration route.
2. Build server-side guard helpers (`requireSession`, `requireOperator`, `requireTaskAccess`, `assertBusinessScope`, `workerContext`) enforcing deny-by-default access on routes/Server Actions.
3. Build a clean, accessible login page (`/login`) allowing paste and password managers (`02-STANDARDS.md §S4`) and redirecting unauthenticated UI requests to `/login` while returning `401`/`403` on API routes.

## Process
1. **Explore (read-only):** inspect `SPEC-LOCK.md`, `PLAN.md`, `PILOT_SPEC.md §2`, DB `User`/session tables from `14`.
2. **Plan:** ≤ 6 bullets naming auth/session/CSRF/RBAC files and denial matrix test cases. Stop if `MD-04` is unclosed.
3. **Tests first:** write integration tests covering: login/logout/session rotation, expired/revoked cookie (`401`), login rate limit (`429`), CSRF failure (`403`), cross-business access denial (`MD-F1-F`, `MD-F3-F`, `MD-F5-F`), `Task owner` blocked from operator/other-owner actions, `Worker` context blocked from assign/close/rule-edit. Confirm failure first.
4. **Implement:** build auth, CSRF, rate limit, RBAC helpers and `/login`.
5. **Verify:** run format, lint, typecheck and auth/RBAC tests against real PostgreSQL.
6. **Self-review the diff:** confirm zero hard-coded credentials, zero `SESSION_SECRET` leaks and zero public signup path.

## Constraints
- Follow `AGENTS.md`. Never rely on client-side UI hiding for security.
- Standards: `02-STANDARDS.md §S1` (ASVS V6/V7/V8 L2: Argon2id, rotation, logout invalidation, CSRF, rate limit, deny-by-default), `§S4` (paste allowed on password field), `§S7` (real DB auth tests).
- Do not build: Gmail OAuth, public signup, password reset email sender (`SCOPE.md`: no SMTP/outbound mail), or multi-tenant admin UI.

## Acceptance (done means)
- [ ] Anonymous and cross-business requests return `401`/`403` (`MD-F1-F`, `MD-F3-F`, `MD-F5-F`)
- [ ] Login hashes with Argon2id, rotates session ID, invalidates on logout, rate-limits brute force (`429`) and enforces CSRF
- [ ] Role denial tests prove `Task owner` and `Worker` cannot perform forbidden actions (`MD-F2-F`..`MD-F5-F` auth gates)
- [ ] Format, lint, typecheck and all tests pass
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If session cookie, CSRF or Argon2id verification fails in tests after 3 attempts, stop and report the exact failure mode without loosening cookie flags or checks.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (`MD-F1-F`, `MD-F2-F`, `MD-F3-F`, `MD-F4-F`, `MD-F5-F` auth checks), (4) new dependencies (`none` or pre-approved in `PLAN.md`), (5) assumptions, (6) open questions, (7) **human review focus** (auth/CSRF/RBAC modules and denial tests). Propose Conventional Commit `feat(auth): implement session authentication and role-scoped guards`.

## Stop and ask if
`MD-04` is unclosed/unapproved in `_state/SPEC-LOCK.md`, or Argon2id requires native build tools missing in the environment.

# 53 — Negative Security & Privacy Tests (Fresh Chat) · MailDesk

**Stage:** Test (security-critical)
**Mode:** Agent · **Fresh chat:** YES (mandatory — do not reuse feature-build context)
**Run after:** `39-privacy-consent-retention.md` (and `52-e2e-acceptance.md`)
**Attach / @-reference:** `docs/product/PILOT_SPEC.md §2`, `docs/architecture/ARCHITECTURE.md §"Security and privacy model"`, `docs/architecture/ADR.md §ADR-003,§ADR-004`, `docs/engineering/TESTING_STRATEGY.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S2,§S3`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Route/handler inventory only (write test assertions from **docs**, not from reading implementation code internals)
**Gate:** none
**Human inputs needed:** Mandatory human review of every test case and result after completion (`02-STANDARDS.md §S2`)
**Produces:** Standalone security & privacy negative test suite (`tests/security/*`), `ai-prompts/_state/PROGRESS.md`

## Role
You are an independent application-security engineer writing adversarial tests strictly from MailDesk's specification and security model.

## Context
- `02-STANDARDS.md §S2`: security-critical tests (auth, authorization, validation, XSS/injection, privacy redaction) MUST be written test-first from the docs in a **fresh chat**, independent of implementation assumptions, and reviewed by a human.
- Threat surface from `PILOT_SPEC.md`, `ARCHITECTURE.md` and `TESTING_STRATEGY.md`:
  - **Roles:** `Anonymous`, `Cross-business user` (synthetic Business B), `Task owner A`, `Task owner B`, `Worker`, `Operator`.
  - **Forbidden actions:**
    - `Anonymous` & `Cross-business`: every inbox, rule, reply, task, queue, reminder, export, audit and privacy route (`MD-F1-F`, `MD-F3-F`, `MD-F5-F`).
    - `Task owner`: edit/create/reorder rules (`MD-F2-F`); edit `SavedReply` or another owner's `ComposedReply` (`MD-F3-F`); read unpermitted message fields; assign/reassign tasks (`MD-F4-F`); view/update another owner's task (`MD-F5-F`); trigger CSV export or read `AuditEntry` (`MD-F5-F`).
    - `Worker`: edit rules (`MD-F2-F`); assign/reassign tasks; close/`done` a task (`MD-F5-F`); mark a `Reminder` `"delivered"` (`MD-F5-F`).
  - **Injection, privacy & scope:** XSS payloads (`<script>`, `onerror=`, `javascript:`) in `EmailMessage` & `SavedReply` (`MD-F1-F`); CSV formula injection (`=`, `+`, `-`, `@`, `\t`, `\r`); path traversal on export download (encoded parent-directory segments or absolute path); unredacted email bodies/reply bodies/secrets/`SESSION_SECRET` absent from captured logs; hidden/forbidden fields absent from `Task owner` payloads; missing CSRF token rejected; login brute force rate-limited (`429`); malformed JSON/oversized bodies rejected; no mail-send route exists (`MD-F3-F`).

## Task
Without optimizing around implementation shortcuts, write and execute an adversarial negative test suite against real handlers and real PostgreSQL covering:
1. Complete **role × forbidden-action matrix** across all endpoints (`Anonymous`, `Cross-business`, `Task owner A` vs `Task owner B`, `Worker`).
2. **Input & content security:** XSS payloads in email body/subject/sender and saved-reply variables; CSV formula injection prefixes; path traversal on export download; malformed/oversized payloads.
3. **Auth & session defense:** missing/invalid CSRF on state-changing requests, expired/logged-out session token reuse, brute-force login `429`.
4. **Privacy & hidden fields:** inspect captured structured log stream during inbox/reply/auth failures to assert zero email `body`, zero `ComposedReply.body`, zero passwords and zero `SESSION_SECRET`; verify `Task owner` responses omit unpermitted fields and `AuditEntry` records; verify zero outbound mail-send routes exist.

## Process
1. **Explore (docs-first):** read ONLY the docs, `SPEC-LOCK.md` and API route paths/request schemas (not implementation logic shortcuts).
2. **Plan:** ≤ 6 bullets mapping every role, forbidden action, injection vector and privacy assertion to `MD-F1-F`..`MD-F5-F`.
3. **Tests first:** write the full negative test suite strictly from doc expectations. Run it: any passing probe stays; any failing security probe is reported immediately as a vulnerability finding (do NOT soften the test!).
4. **Implement:** add only missing negative test cases (fix app code ONLY if authorized or stop and report findings per Failure Budget).
5. **Verify:** run format, lint, typecheck and `tests/security/*` against real PostgreSQL.
6. **Self-review the diff:** confirm test integrity (no `skip`/`only`, no weakened assertions).

## Constraints
- Follow `AGENTS.md`. Do NOT copy expected error behavior from buggy code; derive expectations solely from `PILOT_SPEC.md`, `ARCHITECTURE.md` and `02-STANDARDS.md §S1,§S3`.
- **Anti-cheating clause:** no skipping failing probes, no mocking auth/DB checks, no swallowing exceptions, no reducing assertion counts.
- Standards: `02-STANDARDS.md §S1` (ASVS L2 V2/V4/V5/V6/V7/V8/V14/V16), `§S2` (fresh-chat security tests, human review), `§S3` (no PII/message bodies in logs).
- Do not build: penetration testing against external hosts or real customer data.

## Acceptance (done means)
- [ ] Every role (`Anonymous`, `Cross-business`, `Task owner`, `Worker`) tested against every forbidden action (`MD-F1-F`..`MD-F5-F`)
- [ ] XSS-in-email-body, CSV formula injection, path traversal, CSRF, login rate limit, hidden-field absence and log redaction tests pass (or vulnerabilities clearly flagged without weakening tests)
- [ ] Format, lint, typecheck and security test suite pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If a security test fails because the implementation has a vulnerability, **STOP immediately**, keep the failing test intact and report the finding for `90-bugfix.md` + human review. Never alter a security test to pass.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs covered (`MD-F1-F`..`MD-F5-F`, `TESTING_STRATEGY.md §Security`), (4) new dependencies (`none`), (5) assumptions, (6) security findings (if any), (7) **human review focus (REQUIRED)**: every role denial assertion, log-redaction check and XSS/CSV probe. Propose Conventional Commit `test(security): add fresh-chat negative security and privacy tests`.

## Stop and ask if
Any negative test reveals an authorization, injection or log-redaction flaw in the built app.

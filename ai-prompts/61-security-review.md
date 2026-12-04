# 61 — Threat-Focused Security Review · MailDesk

**Stage:** Review
**Mode:** Read-only review (Plan Mode) · **Fresh chat:** no
**Run after:** `60-self-review-and-human-pass.md`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md §"Security and privacy model"`, `docs/architecture/ADR.md §ADR-003,§ADR-004`, `docs/product/PILOT_SPEC.md §2`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S1,§S2,§S3`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `src/` routes, auth, DB queries, storage and UI rendering files
**Gate:** none
**Human inputs needed:** Triage decision on any High/Critical findings (route fixes to `90-bugfix.md`)
**Produces:** Ranked security review report citing exact `file:line` and ASVS 5.0 chapters (`02-STANDARDS.md §S1`), update to `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior application-security reviewer auditing MailDesk's implemented code against its security model and OWASP ASVS 5.0 chapters.

## Context
- `02-STANDARDS.md §S1` targets ASVS 5.0 **L1 overall and L2** for V2 (Validation & Business Logic), V4 (API & Web Service), V5 (File Handling), V6 (Authentication), V7 (Session Management), V8 (Authorization), V13 (Configuration), V14 (Data Protection) and V16 (Security Logging & Error Handling), plus applicable V1, V3, V11, V12, V15.
- Never invent numbered ASVS sub-requirements; cite only ASVS chapter names/numbers and `02-STANDARDS.md §S1` / `§S3` rules.
- Never claim MailDesk "is compliant" or "is secure"; `SCOPE.md` excludes penetration-test certification and legal compliance certification.

## Task
Perform a thorough, read-only code inspection tracing every entry point to PostgreSQL, private CSV storage, UI rendering and logs. Verify and cite `file:line` for:
1. **V6 / V7 / V8 (Auth, Session, Access Control):** Argon2id hashing, login rate limiting, cookie flags (`HttpOnly`, `Secure`, `SameSite`), session rotation, logout server invalidation, CSRF protection, `Operator`/`Task owner`/`Worker` & `businessId` enforcement on every route/action, zero public signup.
2. **V1 / V2 / V3 / V4 (Encoding, Validation, Web Frontend, API):** strict Zod boundary schemas, zero raw SQL string concatenation, zero `dangerouslySetInnerHTML`/`eval` on `EmailMessage` bodies or `SavedReply` variables, CSP/HSTS/`nosniff`/frame headers, uniform error envelope without stack/SQL leaks.
3. **V5 (File Handling / CSV Export):** private storage outside `public/`, UUID filenames, traversal checks, `Operator` download authorization, `Content-Disposition: attachment`, CSV formula-prefix escaping (`=+-@\t\r`).
4. **V11 / V13 / V14 / V16 & DPDP (`§S3`):** CSPRNG IDs/tokens, SHA-256 export checksums, zero `NEXT_PUBLIC_*` secrets, log redaction of email/reply bodies & secrets, `AuditEntry` completeness, zero outbound Gmail/SMTP/LLM code.

## Process
1. **Explore (read-only):** trace every route (`src/app/api/**`), Server Action, UI render component, domain validator, logger, storage adapter and auth middleware.
2. **Plan:** ≤ 6 bullets outlining the attack paths audited.
3. **Tests first:** N/A (read-only audit; inspect `tests/security/*` coverage alongside implementation).
4. **Implement:** produce ranked findings (Critical / High / Medium / Low / Verified Controls) with exact `file:line` citations and ASVS 5.0 chapters; update ONLY `ai-prompts/_state/PROGRESS.md` if permitted, or leave codebase clean.
5. **Verify:** cross-check every reported finding to confirm it exists in the actual code (zero false positives).
6. **Self-review the diff:** confirm zero product source files were modified.

## Constraints
- Follow `AGENTS.md`. Do NOT modify product code or tests in this review stage.
- Standards: `02-STANDARDS.md §S1` (ASVS 5.0 chapters cited accurately), `§S2` (untrusted content & protected files), `§S3` (DPDP technical safeguards).
- Do not build: code patches (`90-bugfix.md` handles fixes after human triage) or legal/pentest certification claims.

## Acceptance (done means)
- [ ] Every ASVS 5.0 applicable chapter (V1–V8, V11–V16) and `ARCHITECTURE.md` security rule is audited with concrete `file:line` citations
- [ ] Findings are ranked by severity with clear reproduction steps and remediation guidance
- [ ] Zero product source files edited; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If key routes or auth layers are missing or obfuscated, stop after 3 trace attempts and report the exact gap.

## Output contract
Finish with a **verification report** plus the ranked findings list: (1) files inspected & `PROGRESS.md` updated, (2) static/security checks reviewed, (3) ASVS chapters audited, (4) new dependencies (`none`), (5) assumptions, (6) open questions / Critical-High findings to fix via `90-bugfix.md`, (7) **human review focus** (any Critical/High findings + `SCOPE.md` pentest-exclusion reminder).

## Stop and ask if
Any Critical or High security defect is found (must be fixed via `90-bugfix.md` and re-verified before `70-deployment-staging.md`).

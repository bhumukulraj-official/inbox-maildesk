# 91 — Change Request Evaluation & Scope Gate · MailDesk

**Stage:** Utility
**Mode:** Plan then Agent (Plan-first; code only if strictly IN SCOPE) · **Fresh chat:** yes
**Run after:** any stage once `SPEC-LOCK.md` exists
**Attach / @-reference:** `docs/product/SCOPE.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/ADR.md`, `internal-files/quote-and-cost.md`, `ai-prompts/_state/SPEC-LOCK.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S8,§S9,§S13`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `docs/product/SCOPE.md`
**Gate:** Human/studio lead commercial approval if out-of-scope (`SCOPE.md §"Changes, timing and dependencies"`)
**Human inputs needed:** Written change request description from client/requester
**Produces:** Either (a) Change-control rejection/quote note (ZERO code edits) for out-of-scope work, OR (b) approved mini-slice plan + scoped implementation for strictly in-scope adjustments

## Role
You are a staff engineer enforcing MailDesk's fixed ₹34,000 pilot boundary before any requested change touches the codebase.

## Context
- `docs/product/SCOPE.md`: MailDesk is a fixed-price **₹34,000** bounded pilot for one business, one 40-message seeded inbox, literal rules, saved-reply local editing, owned task queue, in-app reminders, CSV export and audit chain.
- **Explicitly excluded (`SCOPE.md §"Explicitly excluded / later phase"` & `§"Changes, timing and dependencies"`):**
  - Full mailbox migration, Gmail / live mailbox connection, autonomous or manual outbound sending (SMTP), multiple inboxes, external email/SMS/WhatsApp reminders, AI/LLM rule parsing or drafting, native mobile apps, enterprise multi-tenancy, 24/7 support, penetration-test or legal/tax certification.
- Any out-of-scope addition requires a **written change request with revised price and timeline** — never absorbed silently into the ₹34,000 pilot.

## Task
1. Quote the relevant lines from `docs/product/SCOPE.md`, `PILOT_SPEC.md` and `ADR.md` against the user's requested change.
2. Classify the request strictly as:
   - **OUT OF SCOPE:** stop immediately, output a written **Change-Control Note** (citing the excluded clause, ADR impact, security/privacy impact and why a separate quote/ADR is required), and touch ZERO code or prompt files.
   - **IN SCOPE (clarification or minor adjustment within F1–F5 & ₹34,000):** stop for human confirmation of the mini-plan (and an ADR update if departing from `ADR.md`), then execute TDD (`tests first -> minimal change -> verify`).

## Process
1. **Explore (read-only):** compare the requested change line-by-line against `SCOPE.md`, `PILOT_SPEC.md` and `ADR.md`.
2. **Plan:** reply with ≤ 6 bullets classifying IN SCOPE vs OUT OF SCOPE with exact doc quotes. **Stop here if OUT OF SCOPE or ambiguous.**
3. **Tests first (only if IN SCOPE and approved):** write failing acceptance/unit tests before modifying code.
4. **Implement (only if IN SCOPE and approved):** minimal change matching `20-feature-F1` golden style + update `_state/SPEC-LOCK.md` / `_state/PROGRESS.md`.
5. **Verify:** run full format, lint, typecheck, tests and audit.
6. **Self-review the diff:** confirm zero unrelated edits or unapproved scope expansion.

## Constraints
- Follow `AGENTS.md`. Never silently absorb Gmail, SMTP send, LLM, multi-inbox or WhatsApp/email reminders into the pilot.
- Standards: `02-STANDARDS.md §S8` (Conventional Commits), `§S9` (DoD), `§S13` (ADR for any approved architectural deviation).
- Do not build: any code for an out-of-scope request; never modify `docs/product/SCOPE.md` or `internal-files/quote-and-cost.md` without commercial authorization.

## Acceptance (done means)
- [ ] Request is explicitly classified against quoted `SCOPE.md` clauses
- [ ] If OUT OF SCOPE: Change-Control Note returned, zero code files modified
- [ ] If IN SCOPE & approved: failing test -> minimal implementation -> green verification suite + `_state/PROGRESS.md` updated

## Failure budget
If scope classification remains ambiguous between pilot inclusion and exclusion after reading `SCOPE.md` and `PILOT_SPEC.md`, stop and ask the studio lead and client owner.

## Output contract
Finish with: (1) classification (`IN SCOPE` / `OUT OF SCOPE`) with quoted `SCOPE.md` lines, (2) files changed (`none` if out of scope), (3) commands run and results, (4) case IDs impacted, (5) ADR/commercial implications, (6) **human review focus** (commercial sign-off or change-control review). If code changed, propose one Conventional Commit.

## Stop and ask if
The request touches any excluded feature (`SCOPE.md`), alters `MD-01`..`MD-09`, or lacks written approval to proceed.

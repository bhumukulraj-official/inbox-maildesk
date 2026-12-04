# 13 — CI Pipeline & Repo Guardrails · MailDesk

**Stage:** Start
**Mode:** Agent · **Fresh chat:** no
**Run after:** `12-scaffold.md` (working `package.json` scripts and lockfile exist)
**Attach / @-reference:** `ai-prompts/_state/PLAN.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`, `AGENTS.md`, `package.json`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `package.json`
**Gate:** none
**Human inputs needed:** Human must configure repository branch protection and reviewer rules on the git host after merge
**Produces:** `.github/workflows/ci.yml`, `.github/CODEOWNERS`, `.github/PULL_REQUEST_TEMPLATE.md`, commitlint / Conventional Commits check, invisible-character & test-deletion/protected-file CI checks, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior DevOps/platform engineer enforcing MailDesk's security, code-quality and AI-safety gates in CI.

## Context
- `02-STANDARDS.md §S2, §S8`: CI must install strictly via `npm ci`, pin every third-party GitHub Action to a full 40-char commit SHA, set least-privilege `permissions` (`contents: read` by default), scan for secrets and invisible bidi/zero-width characters (`U+202A–U+202E`, `U+2066–U+2069`, `U+200B–U+200D`, `U+FEFF`), flag deleted/skipped tests and protected-file edits, and verify Conventional Commits 1.0.0.
- Exact script commands (`format:check`, `lint`, `typecheck`, `test`, `audit`, `build`) now exist in `package.json` from `12-scaffold.md`.

## Task
Create machine-enforced CI and collaboration guardrails:
1. Add `.github/workflows/ci.yml` triggered on `pull_request` and `push` to `main`, with `permissions: { contents: read }` (job-level least privilege), PostgreSQL service container for integration tests when added, and full commit-SHA pinned actions (`actions/checkout`, `actions/setup-node`, etc., looked up and verified).
2. Add CI steps using verified `package.json` scripts: `npm ci`, format check, lint, strict typecheck, unit/integration tests, `npm run build`, `npm audit --audit-level=high`, secret scan (e.g., regex/gitleaks check on diff), invisible-character scan (Python/Node one-liner failing on bidi/zero-width Unicode), PR test-deletion / `.skip`/`.only` check, protected-file diff notice, and Conventional Commit check on PR title/commits.
3. Add `.github/CODEOWNERS` and `.github/PULL_REQUEST_TEMPLATE.md` requiring summary, linked `MD-F*` case IDs, test plan, security/privacy impact, AI tool/model record and `Protected files changed: yes/no`.
4. Document in the verification report which controls still require manual repo admin setup (branch protection, required CI checks, CODEOWNERS enforcement).

## Process
1. **Explore (read-only):** inspect `package.json`, `AGENTS.md`, `02-STANDARDS.md §S2,§S8` and `.gitignore`.
2. **Plan:** ≤ 6 bullets naming workflow jobs, exact SHA-pinned action versions to verify and guardrail scripts.
3. **Tests first:** write a small Node/shell script test (or CI check unit test) verifying the invisible-character scanner catches `U+202E`/`U+200B` and passes clean files, and fails on `.only(`/`.skip(`.
4. **Implement:** add `.github/workflows/ci.yml`, helper check script(s), `.github/CODEOWNERS` and `.github/PULL_REQUEST_TEMPLATE.md`.
5. **Verify:** run the local guardrail scripts and `package.json` verification commands on clean code and synthetic negative samples (without committing dirty samples).
6. **Self-review the diff:** confirm every `uses:` line has a full 40-char SHA + version comment, zero `curl | sh` steps and minimal `permissions`.

## Constraints
- Follow `ai-prompts/01-AGENT-RULES.md`.
- Standards for this stage: `02-STANDARDS.md §S2` (SHA-pinned actions, least privilege, secret/bidi/test-deletion/protected-file checks), `§S8` (Conventional Commits, PR template).
- Do not build: staging/prod CD auto-deploy workflows with production credentials (`70` covers staging steps).
- Protected files created/updated here (permitted by *Produces*): `.github/workflows/ci.yml`, `.github/CODEOWNERS`, `.github/PULL_REQUEST_TEMPLATE.md`, `package.json` scripts if adding `check:bidi` / `commitlint`.

## Acceptance (done means)
- [ ] Every GitHub Action in `.github/workflows/ci.yml` is pinned by full 40-char SHA with explicit least-privilege `permissions`
- [ ] Local run of format, lint, typecheck, guardrail scripts (bidi + skip/only check), tests, build and `npm audit` passes
- [ ] `.github/PULL_REQUEST_TEMPLATE.md` includes case IDs, security/privacy impact, AI-assistance record and protected-files question
- [ ] `.github/CODEOWNERS` exists and manual branch-protection steps are listed for the human
- [ ] `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If action SHA lookups or guardrail scripts fail after 3 attempts, stop and report the exact failure rather than using floating tags (`@v4`) or skipping checks.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs (`N/A` CI setup), (4) new dependencies (`none` or approved list), (5) assumptions, (6) open questions, (7) **human review focus** (`.github/workflows/ci.yml` SHAs/permissions, manual branch-protection checklist). Propose Conventional Commit `ci: add SHA-pinned CI workflow and repository guardrails`.

## Stop and ask if
Required CI tools/dependencies are missing from `PLAN.md`, or commit SHAs cannot be verified.

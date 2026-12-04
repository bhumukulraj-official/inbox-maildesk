# 63 — Supply Chain & Licence Audit · MailDesk

**Stage:** Review
**Mode:** Read-only / Agent · **Fresh chat:** no
**Run after:** `60-self-review-and-human-pass.md` (and any dependency updates resolved)
**Attach / @-reference:** `package.json`, `package-lock.json`, `.github/workflows/ci.yml`, `docs/product/SCOPE.md`, `docs/handover/HANDOVER.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S2,§S13`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** `package.json`, `package-lock.json`
**Gate:** `MD-09` (client IP/licence transfer terms — flag any incompatible licence)
**Human inputs needed:** Client/studio review if any transitive dependency has a non-permissive (copyleft/SSPL) licence
**Produces:** Dependency, vulnerability & licence inventory (`docs/handover/DEPENDENCY_LICENSES.md` or handover draft input for `72`), CI action SHA verification, update to `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior release and supply-chain engineer auditing every MailDesk npm dependency, lockfile entry and CI action for security and client IP handover compatibility.

## Context
- `02-STANDARDS.md §S2` & `HANDOVER.md`:
  - Every package in `package.json` and `package-lock.json` must exist on npm, have known maintainer history, be ≥ 30 days old (flag any newer package), pass `npm audit` cleanly (`0` unmitigated High/Critical) and carry a licence compatible with handing source IP over to the client (`MD-09` — e.g., MIT, Apache-2.0, BSD-2/3-Clause, ISC; **flag** GPL/AGPL/LGPL/SSPL or unlicenced packages as findings).
  - Lockfile integrity: `npm ci` reproduces exact resolved versions; zero unapproved lifecycle scripts (`postinstall`/`prepare`) from untrusted packages.
  - CI hygiene (`13`): every action in `.github/workflows/*.yml` pinned to a full 40-char commit SHA with least-privilege permissions.

## Task
1. Inspect `package.json`, `package-lock.json` and `.github/workflows/*.yml`. Verify `npm ci --dry-run` / lockfile consistency and run `npm audit --omit=dev` + full `npm audit`.
2. Extract every direct and transitive package name, pinned version, SPDX licence and npm registry age/status; flag any package < 30 days old, deprecated, unmaintained or carrying copyleft/unknown/non-commercial licences.
3. Verify zero Gmail, SMTP/nodemailer, LLM SDK or unnecessary packages exist in the dependency tree.
4. Write the verified inventory to `docs/handover/DEPENDENCY_LICENSES.md` (facts from actual lockfile/npm output only) and update `ai-prompts/_state/PROGRESS.md`.

## Process
1. **Explore (read-only):** read `package.json`, `package-lock.json`, `.github/workflows/*.yml` and `PLAN.md`.
2. **Plan:** ≤ 6 bullets listing audit commands (`npm audit`, licence extractor, SHA check) and output document.
3. **Tests first:** N/A (audit stage); define explicit pass/fail thresholds (`0` High/Critical vulns, `0` unflagged copyleft/unknown licences, `100%` SHA-pinned CI actions).
4. **Implement:** run audit commands, collect real outputs and write `docs/handover/DEPENDENCY_LICENSES.md` + update `_state/PROGRESS.md`.
5. **Verify:** check that every listed version and licence matches `package-lock.json` verbatim.
6. **Self-review the diff:** confirm zero edits to `package.json`, `package-lock.json` or `.github/workflows/*` (any fixes route to `93-dependency-update.md`).

## Constraints
- Follow `AGENTS.md`. Do NOT upgrade or swap dependencies inside this audit prompt (`93-dependency-update.md` handles updates one at a time).
- Standards: `02-STANDARDS.md §S2` (slopsquatting/age/audit/SHA-pinning checks), `§S13` (handover dependency/licence list).
- Do not build: code changes or legal advice ("legally cleared") — classify licences factually and flag non-permissive licences for human/counsel review.

## Acceptance (done means)
- [ ] `npm audit` results, package age/existence checks, full direct + transitive licence list and CI action SHA check are recorded in `docs/handover/DEPENDENCY_LICENSES.md`
- [ ] Any copyleft/unknown licence, High/Critical vulnerability or floating CI tag is clearly flagged as a finding
- [ ] Zero edits to lockfile or workflows; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If registry metadata or licence extraction fails due to network/sandbox limits after 3 attempts, record the exact missing checks as `NOT VERIFIED` and stop cleanly.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and audit summary, (3) standards verified (`§S2`, `§S13`, `MD-09` input), (4) new dependencies (`none`), (5) assumptions, (6) flagged vulnerabilities or licences, (7) **human review focus** (client IP/licence review & any flagged packages). Propose Conventional Commit `docs(audit): record supply-chain and dependency licence inventory`.

## Stop and ask if
`npm audit` finds High/Critical vulnerabilities, any package is < 30 days old, a copyleft/unknown licence blocks handover (`MD-09`), or a CI action lacks a 40-char SHA pin.

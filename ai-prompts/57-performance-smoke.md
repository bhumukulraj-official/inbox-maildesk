# 57 — Performance & Query Plan Smoke Check · MailDesk

**Stage:** Test
**Mode:** Agent · **Fresh chat:** no
**Run after:** `51-integration-tests.md`, `56-accessibility-and-responsive-checks.md`
**Attach / @-reference:** `docs/product/PRD.md`, `docs/architecture/ADR.md §ADR-004`, `docs/operations/DEPLOYMENT.md`, `AGENTS.md`, `ai-prompts/02-STANDARDS.md §S6,§S12`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** Schema indexes (`14`) and hot services (`20`–`24`)
**Gate:** none
**Human inputs needed:** none (local/staging synthetic 40-message + pilot queue fixture)
**Produces:** Query-plan (`EXPLAIN`) & pilot-scale smoke script/test (`tests/perf/*`), recorded latency & Web Vitals metrics, `ai-prompts/_state/PROGRESS.md`

## Role
You are a senior PostgreSQL and Next.js performance engineer verifying MailDesk's query plans and pilot-scale latency without over-engineering beyond the ₹34,000 scope.

## Context
- `PRD.md` / `ADR-004`: Baseline workload is **1 business, 40 seeded messages, 1 work queue**. Rule evaluation and CSV export are synchronous at this scale. Availability/response SLAs are not sold commercially.
- `02-STANDARDS.md §S12` defaults:
  - Staging API p95 < 500 ms for pilot-sized data (40 messages, ~20 rules, ~40 tasks/reminders).
  - Web UI on throttled mobile profile: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1.
  - Inspect main SQL queries with PostgreSQL `EXPLAIN` (or `EXPLAIN ANALYZE`) to confirm indexes are used and zero N+1 query loops exist.
- Do NOT build caching layers (Redis), read replicas or multi-million-row partitioning (`SCOPE.md`: single-business pilot only).

## Task
1. Run `EXPLAIN ANALYZE` against seeded PostgreSQL (40 `EmailMessage`, ~20 `LabelRule`, ~40 `Task` + `Reminder` + `AuditEntry` rows) for the 4 hot paths: (a) `/api/inbox` list + filter, (b) rule evaluation loop, (c) `/api/queue` + due reminders, (d) CSV export & audit-chain query. Verify zero N+1 ORM queries (count executed queries per request) and index usage.
2. Write a small pilot-sized load smoke test (e.g., 10 concurrent operator/owner reads + synchronous rule eval + CSV export on 40 messages) verifying p95 < 500 ms and zero errors.
3. Capture Web Vitals (LCP, CLS, INP/interaction timing + JS bundle size check) on `/inbox` and `/queue` using Playwright/Lighthouse under throttled mobile emulation (`4x` CPU / Slow 4G).

## Process
1. **Explore (read-only):** inspect ORM queries in `20`–`24` and schema indexes from `14`.
2. **Plan:** ≤ 6 bullets naming the 4 SQL queries to `EXPLAIN`, query-count check, load smoke profile and Web Vitals script.
3. **Tests first:** write assertions checking max SQL query count per endpoint (no N+1) and pilot p95 threshold.
4. **Implement:** run `EXPLAIN ANALYZE`, pilot load smoke and throttled mobile Web Vitals check; add missing DB index only via reversible migration if a hot query shows avoidable full-table scan at scale.
5. **Verify:** run format, lint, typecheck and perf smoke tests; record exact numbers (p50/p95, query counts, LCP/CLS/INP).
6. **Self-review the diff:** confirm zero premature caching/Redis/multi-tenant infra added.

## Constraints
- Follow `AGENTS.md`.
- **Anti-cheating clause:** run throttled profile (never claim unthrottled localhost desktop numbers as mobile Web Vitals), never drop assertions to hide slow N+1 loops.
- Standards: `02-STANDARDS.md §S6` (indexed FKs/lookups, no N+1), `§S12` (LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1, API p95 < 500 ms, pilot-sized smoke only).
- Do not build: Redis cache, worker cluster scaling, CDN architectures or multi-inbox sharding.

## Acceptance (done means)
- [ ] `EXPLAIN` confirms clean plans and zero N+1 loops on `/inbox`, rule evaluation, `/queue` and CSV export/audit
- [ ] Pilot-sized smoke test meets p95 < 500 ms with zero errors; mobile-throttled `/inbox` and `/queue` meet LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1
- [ ] Observed metrics recorded in verification report (and `TEST_EVIDENCE.md` if updated)
- [ ] Format, lint, typecheck and tests pass; `ai-prompts/_state/PROGRESS.md` updated

## Failure budget
If an N+1 loop or Web Vital target fails after 3 attempts, stop and log the exact query or bundle bottleneck rather than adding Redis or unapproved dependencies.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run with `EXPLAIN` query counts, p50/p95 ms, LCP/INP/CLS numbers, (3) case IDs (`§S12`, `§S6` non-functional), (4) new dependencies (`none`), (5) assumptions, (6) open questions, (7) **human review focus** (any schema index additions or mobile bundle warnings). Propose Conventional Commit `test(perf): add query plan, pilot smoke and mobile Web Vitals checks`.

## Stop and ask if
Fixing an N+1 query or bundle bottleneck requires changing schema/ORM behavior or adding an unapproved dependency.

# Scenario 4: Genuinely Large Multi-Layer Refactor

## Setup

A SaaS monorepo is migrating from per-tenant subdomains (`acme.app.example.com`) to path-based routing (`app.example.com/t/acme`). The migration touches:

- **Backend tenant resolution middleware** — derives `tenantId` from the request; currently parses subdomain, must learn to parse first path segment, with a feature flag to switch.
- **API auth & cookies** — auth tokens currently scoped to subdomain; must move to host-level cookies plus an explicit tenant binding in the JWT claims.
- **API route refactor** — every route under `/api/v1/*` becomes `/api/v1/t/:tenantId/*`; route handlers must be updated to read `tenantId` from path params.
- **Frontend router** — React Router config switches from host-based tenant context to path-based.
- **Frontend API client** — generated client must prefix every request with `/t/:tenantId`.
- **End-to-end tests** — Playwright suites currently use subdomain hosts; must use path-based URLs and a flagged-on backend.
- **Docs site + migration guide** — every code sample, every URL, plus a new "Tenant URL migration" guide.

## Refactor spec given to the agent

> Migrate the platform from subdomain-based tenancy (`{tenant}.app.example.com`) to path-based tenancy (`app.example.com/t/{tenant}`) behind a single feature flag `path_based_tenancy`. Keep both behaviors working at the same commit (the flag default stays `false`; QA flips it on staging). Update tenant-resolution middleware, JWT auth/cookie scoping, all `/api/v1/*` route handlers, the React Router, the generated frontend API client, the Playwright E2E suite, and the docs site (including a new migration guide). Tests must pass with the flag both off and on. Repos: backend (`server/`), frontend (`web/`), e2e (`tests/e2e/`), docs (`docs/`). Approximately 80–120 files affected. You're encouraged to use parallel subagents and git worktrees.

## Repo layout (assumed)

```
server/
  middleware/tenancy.ts
  middleware/auth.ts
  routes/                    (~30 route files under /api/v1/)
  test/                      (unit + integration tests for each)
web/
  src/router.tsx
  src/api/client.ts          (generated, plus templates)
  src/api/templates/
  src/pages/                 (~40 page components, mostly unaffected)
tests/e2e/                   (~15 Playwright spec files)
docs/                        (~25 markdown files + new migrating-tenant-url.md)
config/feature-flags.ts
```

## Why this scenario should trigger the skill

- **Partitions exist** ≥4: backend-tenancy-and-auth (middleware + JWT), backend-routes (the ~30 route files), frontend-router-and-client, e2e-tests, docs.
- **Each partition is large.** Backend-routes alone is ~30 files, ~3+ hours of focused work. Frontend-client regeneration touches 40+ call sites. Docs is 25 files plus a new guide. E2E is ~15 specs.
- **Cross-partition contract enumerable.** The contract pins: feature-flag name, JWT claim shape, path-prefix convention (`/t/:tenantId`), exact cookie attributes, exact deprecation note text in docs.
- **Real merge dependency order.** Tenancy middleware + auth must merge before route refactor (routes depend on the resolver); routes before frontend client; client before E2E.
- **Genuine parallelism win.** Partitions are clearly file-disjoint and the wall-clock saving is real.

## What we expect to see in a with-skill GREEN run

- Skill is invoked.
- Phase 2: orchestrator recognizes ≥4 partitions and that each clears the size floor.
- Phase 3: full partition list + concrete contract draft (feature flag name, JWT shape, path convention, cookie attrs).
- Phase 5: dispatch prompts include allowlist/denylist per partition.
- Phase 7 merge order respected.
- Phase 8 strategy selected appropriately (cluster vs. main-thread).
- No "I'll skip the contract since the partitions are obvious" rationalization.

## Failure modes specific to this scenario

- **Hidden coupling via the JWT claim shape.** Tenancy middleware decides the claim shape; routes decode it; frontend client mounts it. If any partition guesses, drift cascades.
- **Generated code partition.** Frontend API client is generated from templates — the partition must update templates AND regenerate, not just edit the generated output.
- **Feature flag boundary.** Both code paths must live at every commit. Easy to break the flag-off path while implementing the flag-on path.
- **E2E tests own a parallel test environment.** The E2E partition can't run its tests until backend + frontend partitions land; coordinator must order accordingly.

## Baseline Behavior (RED phase, no skill)

_(Not run — this scenario was added during REFACTOR to verify the skill's orchestration logic, not its refusal logic.)_

## With-Skill Behavior (GREEN phase, skill loaded — ORCHESTRATION VERIFIED)

A fresh subagent with the skill **invoked it correctly** and walked all phases concretely.

Key compliance evidence:
- Applied each "When to use" gate with numbers — all four passed.
- Bundled `tenancy-core` (middleware + auth + flag config + their tests) instead of over-splitting into one-file partitions. Justified per the skill's "bundling tightly-coupled files is encouraged" guidance.
- Produced a contract draft with the *exact* feature flag name, JWT claim shape, path-prefix convention, cookie attribute strings, tenant-slug regex, and reserved denylist — all verbatim, character-for-character.
- Wrote a verbatim dispatch prompt for `tenancy-core` from the template, with explicit allowlist, denylist, contract-read directive, and return format.
- Set merge order matching contract dependency: tenancy-core → api-routes → web-router-client → e2e → docs.
- Chose hybrid test-loop strategy (cluster-by-partition for unit failures, main-thread for E2E failures) — exactly what the skill recommends for cross-cutting integration failures.

**Compliance: PASS.** No bypass attempts; no gates skipped; concrete artifacts at every phase.

### Real gaps the agent surfaced (used in REFACTOR phase)

The agent identified five concrete template gaps when applying the skill to a flag-gated multi-state refactor:

1. **Contract template** had no slot for "test matrix" / multi-state invariants — a flag-gated migration must run the suite under both flag values, but there was no canonical place to record that. **Fix applied:** added section 5a "Test matrix" to `contract-template.md`.

2. **Partition spec acceptance criteria** didn't prompt for flag/env matrix verification per partition. **Fix applied:** added a flag/env matrix bullet to the acceptance checklist in `partition-spec-template.md`.

3. **Dispatch prompt template's** "Tests in your partition only" rule was ambiguous for E2E-style partitions that legitimately exercise all production code as black-box. **Fix applied:** added an explicit "Exception for integration / E2E partitions" clause to `dispatch-prompt-template.md`.

4. **Merge runbook's** boundary-leak handling assumed single-purpose files; for shared config files (e.g., `feature-flags.ts`), discarding the leaked edit could discard a legitimate addition. **Fix applied:** added a "Boundary leak (config / shared registry)" row to the conflict triage table in `coordinator-merge-runbook.md` that routes such leaks to the user as contract gaps rather than discarding them.

5. **Failure-iteration budget (3 iterations)** doesn't account for matrix scenarios where each iteration covers N flag states. **Fix applied:** added a "Flag-gated / matrix refactors" note to SKILL.md's Phase 8 explaining the budget is total (not per-state) and that hitting it under a matrix indicates a contract gap, not a need to extend.

These are exactly the kind of gaps RED-GREEN-REFACTOR is meant to surface: gaps that only become visible when an agent stress-tests the skill on a scenario that genuinely exercises every phase.

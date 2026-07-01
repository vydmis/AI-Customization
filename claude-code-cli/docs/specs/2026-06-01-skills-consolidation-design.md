# Design: Consolidate 10 skills into 4 lifecycle skills

**Date:** 2026-06-01
**Status:** Approved (design); pending implementation plan
**Repo:** FabricAir/claude-code-cli, branch `feature/skills-for-developers`

## Goal

Replace the current flat collection of 10 developer skills with **4 lifecycle
skills** that map to the natural flow of work, fold the proven detail of the
existing skills into a clean router-plus-reference structure, and apply the
optimizations identified in the 2026-06-01 skills audit during the same rewrite.

Each new skill is **independently invocable**. The intended order is documented,
not enforced.

## Final disposition of the 10 existing skills

| Existing skill | Disposition |
|----------------|-------------|
| `read-jira-ticket` | → **Analytical** (reference flow) |
| `discovery-interview` | → **Analytical** (reference flow) |
| `create-branch` | → **Developer** (reference flow) |
| `tdd-bugfix` | → **Developer** (reference flow) |
| `parallel-refactor` | → **Developer** (reference flow) |
| `triad-review` | → **Code review** (the only flow) |
| `review-codex` | → **Code review** — content absorbed as triad's Codex-engine reference (no standalone skill) |
| `end-of-day` | → **Finish work day** |
| `multi-review` | **Deleted** — triad shares 2/3 engines; its deep-recall middle engine is the built-in `/code-review` |
| `commit-and-raise-pr-test` | **Deleted** — no commit/PR step in the new structure |

Net result: 10 skill directories removed, 4 created.

**Why triad subsumes the other reviewers (verified):** triad-review's first
engine *is* the Codex review — it dispatches the `review-codex` flow as one of
its three engines — so triad contains review-codex outright. multi-review shares
two of triad's three engines (Codex + security); its only distinct part is the
deep 7-angle middle engine, which is exactly the Anthropic built-in `/code-review`
skill (always available, outside this collection). So no review capability is
lost by collapsing to triad. **Dependency caveat:** triad's Codex-engine prompt
currently says "invoke the review-codex skill" — deleting that skill would break
triad, so review-codex's Codex-invocation content is absorbed into
`code-review-triad/references/codex-review.md` and the prompt is repointed there.

## Architecture

Each new skill follows the **router + reference** pattern (writing-skills'
"heavy reference → separate files" guidance):

- `SKILL.md` — a thin router: a short overview, a **menu** of the paths the user
  can pick, and frontmatter whose `description` unions the trigger conditions of
  all merged children (so auto-triggering still fires on a Jira key, a vague
  idea, "fix this bug", "review my branch", etc.).
- `references/*.md` — the migrated, optimized content of each old skill, one file
  per path.
- Subagent prompt files (e.g. `verify-test-prompt.md`) stay as separate files —
  they are injected into subagents verbatim and must not be inlined.

Internal routing is **menu-driven**: the skill presents its options and the user
picks. (It may pre-highlight the obvious choice from context, but the user
confirms — no silent auto-routing.)

```
skills/
├── analytical/
│   ├── SKILL.md
│   └── references/
│       ├── jira-ticket.md
│       ├── discovery-interview.md
│       ├── category-questions.md
│       └── spec-template.md
├── developer/
│   ├── SKILL.md
│   └── references/
│       ├── create-branch.md
│       ├── tdd-bugfix.md
│       ├── verify-test-prompt.md
│       ├── audit-root-cause-prompt.md
│       ├── parallel-refactor.md
│       └── (parallel-refactor's existing reference/scenario files)
├── code-review-triad/     (display "Code review"; see Naming)
│   ├── SKILL.md          (the triad-review flow — no menu)
│   └── references/
│       └── codex-review.md   (absorbed review-codex methodology; used by triad's Codex engine)
└── finish-work-day/
    └── SKILL.md           (end-of-day flow; small enough to stay inline)
```

## The four skills

### 1. Analytical  (`analytical`)

- **Purpose:** turn an incoming task into an implementable brief or spec.
- **Menu:** ① Read a Jira ticket (key/URL given) · ② Discovery interview (vague
  idea / no clear acceptance criteria).
- **Trigger union:** Jira ticket key or URL; OR a vague idea / feature request /
  problem without acceptance criteria.
- **Output artifact:** a structured brief (ticket path) or a spec file (interview
  path), consumed downstream by Developer.
- **Optimizations folded in (from audit):**
  - Jira: fetch the main ticket first, then issue parent/linked/sub-task/comment
    calls in one parallel batch; field-limit related issues to key+summary+status
    (don't full-fetch neighbors); add a failure-mode table (404 vs 403 vs empty);
    name the `cloudId` discovery call; treat MCP tool names as resolved at runtime.
  - Discovery: give Phase 1.5 background research an explicit collect/await step
    (the parallelism is currently aspirational); fold the CLAUDE.md/MEMORY.md/
    AGENTS.md constraints scan into Phase 1.5 instead of re-scanning at Phase 5;
    delta-scan the conflict checklist instead of re-running all checks every round;
    scale the question floor by project type.

### 2. Developer  (`developer`)

- **Purpose:** set up and make the change.
- **Menu:** ① Create a branch · ② Fix a bug (TDD, verification-gated) · ③ Parallel
  refactor (multi-layer, worktrees).
- **Trigger union:** "create a branch / start working on"; "fix this bug / resolve
  PROJ-123 / this is broken"; "parallel refactor / large multi-layer change".
- **Output artifact:** committed code on a branch.
- **Optimizations folded in:**
  - create-branch: guard for no remote (branch from local source, note it); clean-
    tree / detached-HEAD pre-check; detect branch-name collision before `checkout -b`
    using the already-listed branches; drop the dead `gh` policy-fetch suggestion.
  - tdd-bugfix: pin the exact subagent-dispatch tool name once and reference it;
    add a risk-tiered path (single combined gate / re-send diff-only on re-runs)
    for low-surface fixes; state one global fix-attempt budget; collapse the
    duplicated Red-flags/Common-mistakes/Quick-reference content (~30% over-written);
    specify "narrow suite during iteration, full affected-package suite once before
    the audit"; keep working notes in todos by default, never commit them.
  - parallel-refactor: cap concurrency (≤4–5 worktrees; batch the rest, note that
    beyond the cap fan-out stops being parallel); inline small contracts instead of
    re-reading from disk every dispatch; add a Phase 9 worktree/branch cleanup step;
    scope iterative test runs to affected partitions, full suite once at the end;
    parameterize `<base>` everywhere (no literal `main`) and add a Windows worktree
    caveat.

### 3. Code review  (`code-review-triad`, display "Code review" — see Naming)

- **Purpose:** lean three-engine review of a diff.
- **Content:** exactly the current `triad-review` skill, unchanged in behavior —
  three engines (Codex + superpowers requirements-and-quality + security),
  parallel dispatch, severity normalization, Lite/Standard/Critical profiles,
  Step-6 targeted P0 verification, ordered synthesis rules.
- **No menu, no commit/PR step.** triad subsumes the old single-Codex review;
  the deep 7-angle pass remains available as the built-in `/code-review`.
- **Trigger union:** "review this PR/branch/changes"; "triad / 3-agent / balanced
  / thorough / comprehensive review".
- **Migration detail:** triad is migrated as-is, but its Codex-engine prompt is
  repointed from "invoke the review-codex skill" to the absorbed
  `references/codex-review.md` (since the standalone review-codex skill is being
  removed). That reference also carries review-codex's audit fixes — threadId
  reuse on follow-ups, a line-citation verification gate, a pre-flight Codex
  availability check, and the PowerShell `$LASTEXITCODE` fallback fix.

### 4. Finish work day  (`finish-work-day`)

- **Purpose:** end-of-day commit + push backstop.
- **Content:** the current `end-of-day` flow, inline (small).
- **Trigger union:** "done for the day / end of day / wrap up".
- **Optimizations folded in:** pre-check `git remote` (if none → "committed
  locally, no remote to push to", don't fail); guard empty branch name (detached
  HEAD); batch the status/diff/unpushed git calls; resolve the "survey all
  repositories" claim (either rename to single-repo or actually enumerate).

## Sequence and handoff (documented, not enforced)

USING.md will describe the lifecycle: **Analytical → Developer → Code review**
(1→2→3), with **Finish work day** as a daily backstop run whenever the user is
done. Handoff is via artifacts only — Analytical writes a brief/spec, Developer
reads it, Code review reads the diff. No skill auto-invokes the next. Each is
callable on its own (`/analytical`, `/developer`, `/code-review`,
`/finish-work-day`).

## Naming

Display names follow the user's wording: **Analytical, Developer, Code review,
Finish work day**. Directory/slug: `analytical`, `developer`,
**`code-review-triad`**, `finish-work-day`.

**Resolved:** the third skill uses slug `code-review-triad` (display "Code
review") to avoid shadowing the built-in `code-review` skill when typing
`/code-review`. Invoke with `/code-review-triad`.

## Migration plan (for the implementation plan)

1. Create the 4 new skill directories with `SKILL.md` + `references/` and migrate
   the content of the 7 surviving skills into them, applying the per-skill
   optimizations above.
2. Delete the 10 old skill directories: seven after their content is migrated;
   `review-codex` after its Codex methodology is absorbed into
   `code-review-triad/references/codex-review.md`; and `multi-review` +
   `commit-and-raise-pr-test` dropped outright.
3. Rewrite `skills/README.md` inventory (10 rows → 4) and `skills/USING.md`
   (lifecycle diagram, workflows, "choosing a review skill" → folded into Code
   review, skill count).
4. Sync the 4 new skills to `~/.claude/skills` (delete the old mirrors there too).
5. Commit and push to `feature/skills-for-developers`.

## Non-goals / out of scope

- No auto-handoff or orchestrator skill — sequence is documentation only.
- No new review engines — Code review is triad only; the deep 7-angle pass stays
  available as the built-in `/code-review`.
- No commit/PR automation in any of the 4 skills.
- No change to triad-review's review behavior — only its name/location.

## Risks

- **Lost detail during migration** — mitigate by migrating reference content
  faithfully and diffing word counts before/after; optimizations are additive,
  not lossy.
- **Trigger regressions** — each new `description` must union all children's
  triggers, or auto-invocation silently degrades. Verify with the writing-skills
  test approach (pressure/recognition scenarios) after migration.
- **Name shadowing** — see Naming open decision.

# Parallel refactor

A refactor that splits cleanly across 3+ layers can finish faster as parallel subagents in isolated worktrees behind a frozen contract — but only if the partitions are *genuinely* independent and the contract is *binding before* any subagent starts. This path encodes that discipline and refuses to skip the gates.

**Core principle:** *Pin the contract first, dispatch second, merge in dependency order, iterate on tests last. No subagent runs before the user approves the partitions and contract.*

---

## When to use

All four must hold:

1. **Three or more naturally independent partitions** exist (e.g., model / API / frontend; or migration / ORM / serializer / fixtures). Two partitions don't justify the overhead — do them sequentially.
2. **Each partition's surface is ≥3 files or ≥30 minutes of focused work.** Smaller partitions don't beat the dispatch cost.
3. **The cross-partition contract is enumerable** — every shared shape, signature, and literal can be written down before dispatch.
4. **The user invoked this path or described a multi-layer refactor.** Don't volunteer parallelism for a six-file rename even when it spans layers.

## When NOT to use

- Single-language, single-layer refactors that the type system / linter alone can chase (e.g., one TS rename across a typed monorepo). Sequential edit + `tsc --noEmit` beats parallelism.
- Exploratory refactors where the target shape is still negotiable. The contract must be pinnable before dispatch.
- Refactors with one dominant file everyone has to edit. Partitions can't isolate.
- The user said "feel free to use parallel agents" but the work is small. **"Feel free" is not a request — it's permission.** Don't perform parallelism theater.

---

## The 9-phase workflow

```
1. Prepare base branch
2. Analyze the change surface
3. Propose partitions + contract  ──→  USER APPROVAL GATE  ◀── hard stop
4. Materialize contract.md and partition specs
5. Dispatch N partitions in parallel  (Agent + isolation:"worktree")
6. Collect partition results
7. Coordinator merges in dependency order
8. Failure-iteration loop (bounded, max 3 iterations)
9. Hand off + clean up worktrees
```

### Phase 1 — Prepare base branch

Ensure the working tree is clean and checked out on a known base branch — call it `<base>` (e.g. `main` or `test`). Don't plan a refactor against a feature branch. Use `<base>` everywhere below; never hardcode a branch name.

### Phase 2 — Analyze the change surface

Read the spec. Read the affected code. Identify:
- Shared shapes that cross partition boundaries (types, signatures, schemas, literal strings).
- Files that **must** be touched by exactly one partition.
- Files that **could** be touched by multiple partitions — these are partition-boundary risks; either reassign ownership or carve a tighter slice.
- Dependency order (what must merge before what).

If the change surface doesn't yield ≥3 clean partitions per the "When to use" criteria, **stop and tell the user**: "This refactor doesn't justify parallelization — the partitions aren't clean / it's not big enough. Recommend sequential pass on a single branch." Do not proceed.

### Phase 3 — Propose partitions + contract  ◀ hard gate

Present, in one message:

1. **The partition list.** Each partition: name, files owned (write), files visible (read-only), files forbidden, acceptance criteria.
2. **The contract draft.** Every frozen shape, signature, schema, and literal string — verbatim. Every string the code must emit (e.g., a deprecation warning) appears in the contract in fenced code, character-for-character, so subagents can quote it.
3. **The merge order** with one-line dependency rationale per partition.

Then ask the user: *"Approve this partition + contract, or call out changes?"*

**Do not dispatch until the user approves.** This gate is the most violated step under time pressure — see Common Mistakes below. The whole skill collapses if the contract isn't pinned before dispatch.

### Phase 4 — Materialize files

Choose `<refactor-id>` (kebab-case slug from the spec). Write:
- `.parallel-refactor/<refactor-id>/contract.md` — from `contract-template.md`
- `.parallel-refactor/<refactor-id>/partitions/<name>.md` — one per partition, from `partition-spec-template.md`

Add `.parallel-refactor/` to `.gitignore` if not present (these are coordination scratch, not code).

**Small contracts:** if the contract is short (a handful of signatures/strings), **embed it verbatim directly in each dispatch prompt** and skip the file-read round-trip. Reserve the separate `contract.md` file for large contracts where inlining would bloat every prompt.

### Phase 5 — Dispatch partitions in parallel

**Use the Agent tool with `isolation: "worktree"` and `subagent_type: "general-purpose"`.** Build each prompt from `dispatch-prompt-template.md`. Send all partition Agent calls **in a single assistant message** (parallel tool calls). Do not dispatch sequentially.

**Concurrency cap:** keep to **≤4–5 concurrent worktree agents**. If there are more partitions, batch them (dispatch a wave, collect, dispatch the next). Beyond ~5 the fan-out stops being truly parallel (host contention) and worktree setup/teardown cost dominates.

Cross-reference: this is the discipline taught in `superpowers:dispatching-parallel-agents`. The partitions are the "independent problem domains" that skill describes. The worktree isolation is what `superpowers:using-git-worktrees` provides — the Agent harness handles directory selection automatically when `isolation: "worktree"` is set.

### Phase 6 — Collect partition results

Each partition returns: branch name, files changed, acceptance pass/fail, contract gaps surfaced, out-of-scope temptations rejected. Read all returns before merging anything.

If any partition: failed, surfaced a contract gap, or edited files outside its allowlist — **stop and report to the user** before any merge. Re-dispatching one partition is cheap; merging a tainted branch is expensive.

### Phase 7 — Coordinator merge

Follow `coordinator-merge-runbook.md`. Merge sequentially in the contract's dependency order on an integration branch. Run `git diff --stat` after every merge — anything outside that partition's allowlist is a boundary leak; surface it.

### Phase 8 — Failure-iteration loop (bounded)

Run tests. **Scope tests to the affected partition suites during iteration** (fast feedback); run the **project's full suite once at the end** to confirm green. If failing:

- **Cluster the failures by partition affinity** (file paths in stack traces → owning partition).
- **If failures cluster cleanly per-partition** — dispatch parallel fix-agents (one per cluster), each in a fresh worktree branched from the integration tip (respect the same ≤4–5 concurrency cap).
- **If failures cross-cut partitions** — fix on the main thread / orchestrator (do *not* dispatch parallel fix-agents). Cross-cutting failures need whole-context reasoning; parallel fix-agents will diverge.

Maximum 3 iterations. After iteration 3, stop and produce the failure report from `failure-report-template.md`. Do not loop forever.

**Flag-gated / matrix refactors:** when the test suite runs under N flag/env states (see contract section 5a), each iteration covers all N. Failures may appear in only one state — track per-state pass/fail explicitly. The 3-iteration budget is *total*, not per-state; hitting the budget under a matrix almost always means the contract under-specified one of the states. Stop and surface that, don't extend the budget.

### Phase 9 — Hand off + clean up

- Green: report which partitions merged, the integration branch, and (per `superpowers:verification-before-completion`) cite the test command and exit code that confirms green. Don't claim success without evidence.
- Not green after 3 iterations: hand the user the failure report and stop.

**Clean up the worktrees** (whether success or failure):
- `git worktree remove <path>` for each partition worktree (or `git worktree prune` for stale entries).
- Delete the merged partition branches once their work is on the integration branch.
- Note the `.parallel-refactor/<refactor-id>/` scratch dir — leave it or remove it per the user's preference.
- **Windows caveat:** worktree paths can hit the 260-char path limit and files may stay locked by an editor/AV — if `worktree remove` fails, close handles and retry, or use `git worktree remove --force`.

For PR creation, hand off to the **Code review (triad)** skill or `superpowers:requesting-code-review` — this path stops at integration-branch ready.

---

## Contract patterns (three valid realizations)

The contract is a *concept*, not a single file format. Pick the realization that catches drift earliest:

1. **Type-system contract.** For typed languages, the source-of-truth file (the type def) plus `tsc --noEmit` / equivalent is the contract. The written `contract.md` only adds non-type decisions (e.g., which partition owns which file).
2. **Embedded-verbatim.** For exact strings (deprecation warnings, error messages, SQL fragments), embed them character-for-character in *every* dispatch prompt, in fenced code. Add a final byte-identity grep gate post-merge.
3. **Separate-file contract.** For untyped or cross-language refactors, `contract.md` is the binding reference. Subagents read it before any edit.

Most refactors use a combination. The dispatch prompt should be explicit about which realization is binding.

---

## Boundary discipline

Each subagent prompt MUST contain:

- An **allowlist** of writable paths (exact paths or specific globs).
- A **denylist** of explicitly-forbidden paths, including tempting drive-by targets ("internal/migrator/* — DO NOT TOUCH").
- A **return-format requirement** that includes `git diff --name-only` so the coordinator can verify boundary respect.

After each partition returns, run `git diff --stat <base>..<branch>` and reject any branch that touched files outside its allowlist. Re-dispatch with a sharpened prompt if needed.

---

## Common mistakes & rationalizations

| Rationalization | Reality / counter |
|---|---|
| "User said 'feel free to' — so they want parallelism." | Permission ≠ request. Apply the "When to use" criteria. Performing parallelism on a six-file change is theater. |
| "The partitions are obvious, I'll skip writing the contract." | The contract isn't documentation — it's the *binding spec subagents read*. Without it, agents pick different field names, different casing, different exact strings. |
| "I'll dispatch first and pin the contract during the merge." | This guarantees rework. Subagents that finish before the contract is final produce work to the wrong shape. **Hard rule: contract first, dispatch second.** |
| "Tests fail across partitions — I'll dispatch parallel fix-agents." | If failures cross-cut, parallel fix-agents diverge. Cross-cutting failures need whole-context reasoning; fix on the main thread. |
| "Skip the worktree, two branches in one checkout works." | Shared working tree means racing builds, lock contention, and one agent reading another's half-done state. Use `isolation: "worktree"`. |
| "Let one of the partition agents also fix the tests." | Tests touch all partitions; whichever agent fixes them is overstepping its allowlist. Tests in a partition's allowlist are *only* the tests for that partition's owned files. |
| "While I'm in here I'll also..." | Any drive-by edit is a boundary leak. Surface it as a follow-up; don't fold it in. |
| "I'll loop test fixes until green — what's another iteration?" | Three iterations is the budget. Past that you're masking a contract gap that won't be fixed by more iteration. Stop and produce the failure report. |

---

## Red flags — STOP

- About to dispatch a subagent before the user approved the partition + contract → **stop, gate first.**
- Two partitions both list the same file in "may edit" → **stop, repartition.**
- Contract is missing an exact string the code must emit → **stop, pin it before dispatch.**
- A partition agent surfaced a contract gap and the orchestrator silently picked a resolution → **stop, route the gap back to the user.**
- Fourth iteration of the failure-loop → **stop, write the failure report.**
- Boundary leak detected post-merge and the orchestrator merged anyway → **stop, revert that merge.**

---

## Integration with other skills

- `superpowers:dispatching-parallel-agents` — the underlying discipline for parallel subagent dispatch. This path specializes that pattern for refactors.
- `superpowers:using-git-worktrees` — directory selection and ignore-verification. With `isolation: "worktree"` on the Agent tool the harness handles most of this; respect any project-local convention (`.worktrees/`, CLAUDE.md preferences) the harness exposes.
- `superpowers:verification-before-completion` — REQUIRED before claiming Phase 9 success. Cite the green-test command and its exit code.
- `superpowers:requesting-code-review` — recommended after the integration branch is green and before opening a PR.
- `superpowers:systematic-debugging` — invoke when a failure-loop iteration can't make progress.

---

## Reference files (siblings of this file)

- `contract-template.md` — the binding contract skeleton.
- `partition-spec-template.md` — per-partition scope file.
- `dispatch-prompt-template.md` — verbatim prompt for each partition Agent call.
- `coordinator-merge-runbook.md` — Phase 7 merge sequence and conflict triage.
- `failure-report-template.md` — Phase 9 hand-off when iterations exhaust.
- `scenarios/` — RED-phase scenarios used to develop and pressure-test this skill, kept for future regression checks.

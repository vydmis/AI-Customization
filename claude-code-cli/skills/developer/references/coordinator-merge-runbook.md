# Coordinator Merge Runbook

> The orchestrator follows this runbook in Phase 7 to merge partition branches back into the working branch in dependency order. The orchestrator runs in the main worktree (the user's session), **not** in any partition worktree.

## Pre-flight

Before any merge:

1. Confirm every partition agent returned. If any failed or timed out, **stop**: report the failure and ask the user how to proceed (re-dispatch, drop the partition, or abort the refactor).
2. Verify each partition returned a branch name. If a returned branch doesn't exist (`git branch --list <branch>`), surface as a hard error.
3. Re-read the contract's section 4 (dependency / merge order). The order in section 4 is binding.
4. Pick or create the **integration branch** from the base branch. Convention: `parallel-refactor/<refactor-id>/integration`.

## Merge sequence

For each partition in dependency order:

1. `git checkout <integration-branch>`
2. `git merge --no-ff <partition-branch>`
3. If the merge succeeds with no conflicts → continue to next partition.
4. If the merge has conflicts → see "Conflict triage" below.
5. After each successful merge, run the **owning partition's tests** (from the partition spec). If they fail, the merge introduced a regression *within* that partition's scope — that's a contract sharpness failure, not an integration failure. Stop and surface to the user.

After all partitions are merged, run the **full integration test suite** (Phase 8).

## Conflict triage

Classify each conflict before resolving:

| Conflict type | Examples | Resolution |
|---|---|---|
| **Trivial** | Both partitions added imports to the same file in alphabetical order; both edited the same generated file in the same way | Resolve inline using the contract as tiebreaker |
| **Contract-bound** | Two partitions wrote different versions of a contract-frozen shape | The contract wins. Take the version that matches it; if neither matches, that's a contract violation by both — surface it. |
| **Boundary leak (single-purpose file)** | A partition edited a file it didn't own (e.g., another partition's source file) | The owning partition wins. Discard the leaked edit. Note the violation in the post-merge report. |
| **Boundary leak (config / shared registry)** | A partition edited a config file (`feature-flags.ts`, `routes.json`, registry maps) it didn't own | Do NOT silently discard — the leaked edit may add a *legitimate* new entry. Treat as a contract gap: stop the merge, surface to the user with both versions side-by-side, decide whether the contract needs to grow or the leaking partition needs to be re-dispatched without the edit. |
| **Genuinely ambiguous** | Both partitions changed adjacent logic in a non-owned shared file (e.g., a barrel export both extended) | Dispatch a focused fix-agent with the conflicting hunks, both partitions' rationale, and the contract — let it decide and produce a single resolved file. |

For "genuinely ambiguous," the fix-agent prompt:

```
You are resolving a merge conflict in <file>. The conflicting hunks are below. The contract is at <path>. Two partitions made compatible-but-different edits. Choose a resolution that:
- Honors the contract verbatim
- Keeps both partitions' user-visible behavior
- Does not introduce changes outside the conflicting hunks

Return: the final file contents and a one-line rationale.
```

## After all merges

- Run `git log --oneline <base>..<integration-branch>` and verify each merge commit is present.
- Run `git diff --stat <base>..<integration-branch>` and sanity-check the file list against the union of all partitions' "files owned." Anything outside that union is a boundary leak — surface it.
- Confirm contract amendments (if any) are commit themselves on the integration branch via the orchestrator, not via subagents.

## When to stop and ask the user

- Any partition agent failed.
- A "contract-bound" conflict reveals the contract was wrong (not just one partition diverging).
- A boundary leak isn't trivially reversible.
- The full test suite has failures the failure-iteration loop (Phase 8) doesn't make progress on across two iterations.

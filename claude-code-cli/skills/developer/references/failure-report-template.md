# Failure Report — `<refactor-id>`

> Produced when the Phase 8 failure-iteration loop exhausts its budget (3 iterations) without reaching a green test suite. The orchestrator hands this to the user and stops.

---

## Status

- **Refactor:** `<refactor-id>`
- **Integration branch:** `parallel-refactor/<refactor-id>/integration`
- **Iterations used:** 3 of 3
- **Final state:** `<n>` failing tests across `<m>` files

## Headline

One sentence: what is broken at the bottom of all this. (Example: "All partition merges succeeded; integration tests fail because the new `OrderStatus` enum is enforced inconsistently between API validation and the frontend reducer.")

## Failure clusters

For each cluster, one block:

### Cluster 1 — `<short name>`

- **Tests failing:** list with file:test_name
- **Suspected partition / origin:** which partition's code this points back to
- **First failure introduced in:** baseline merge / iteration 1 / iteration 2 / iteration 3
- **Attempted fixes (per iteration):**
  - Iter 1: `<short description>` — outcome
  - Iter 2: `<short description>` — outcome
  - Iter 3: `<short description>` — outcome
- **What's still broken:** specific assertion or behavior
- **Hypothesis:** the orchestrator's best guess at root cause
- **Why iteration didn't fix it:** e.g., contract gap, cross-cluster interaction, environment / data dependency

## Boundary leaks observed (if any)

Files edited outside their owning partition. List with the offending partition and the file.

## Contract gaps surfaced

Sections of the contract that proved underspecified. List with the symptom they caused.

## Recommended next steps

Pick one or more, in priority order:

1. **Amend the contract.** Specific section + new wording.
2. **Re-dispatch one partition.** Which partition, and with what new constraint.
3. **Drop a partition's changes and try a different split.** Why the current split was wrong.
4. **Hand-fix a specific test.** When the failure is genuinely orthogonal to the refactor and the loop just got unlucky.
5. **Abort and revert.** If the refactor's premise was wrong.

## Artifacts

- Integration branch: `parallel-refactor/<refactor-id>/integration`
- Partition branches (preserved for inspection):
  - `<partition-1-branch>`
  - `<partition-2-branch>`
  - …
- Worktree paths (if not auto-cleaned):
  - …
- Contract: `.parallel-refactor/<refactor-id>/contract.md`
- Per-iteration logs: `.parallel-refactor/<refactor-id>/iterations/`

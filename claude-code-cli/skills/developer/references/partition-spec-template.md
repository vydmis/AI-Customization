# Partition Spec — `<partition-name>`

> This file describes one partition's scope. The orchestrator writes one of these per partition before dispatch and stores them at `.parallel-refactor/<refactor-id>/partitions/<partition-name>.md`.

## Identity

- **Partition name:** `<partition-name>` (kebab-case, used as the worktree branch suffix)
- **Refactor:** `<refactor-id>`
- **Contract:** `.parallel-refactor/<refactor-id>/contract.md` (read-only, must read before any edits)

## Scope

### Files this partition may edit (write)

```
src/models.ts
test/models.test.ts
```

Globs are allowed but be specific. Anything not listed is **read-only** for this partition.

### Files this partition may read for context

```
src/routes/orders.ts        # to understand existing call sites — DO NOT EDIT
src/web/OrderList.tsx       # ditto
```

### Files this partition must NOT touch

Anything not listed in "may edit". Explicitly call out tempting-but-forbidden targets:

- `src/utils/**` — out of scope for this refactor
- `package.json` — locked
- Other partitions' files

## Contract sections this partition must honor

List the specific sections of the contract this partition is bound by:

- Section 2 — frozen `Order` and `OrderStatus` shapes
- Section 3 — file ownership of `src/models.ts`
- Section 4 — this partition is the first merge; produces the type

## Acceptance criteria for this partition

The partition is "done" when:

- [ ] `src/models.ts` exports the new `Order` and `OrderStatus` matching contract section 2 verbatim
- [ ] `test/models.test.ts` covers both old and new fields' presence as specified
- [ ] `tsc --noEmit` passes within the partition's worktree
- [ ] Tests for `models.ts` pass (other tests may fail until other partitions land — that is expected)
- [ ] **Flag / env matrix (if contract section 5a applies):** the partition's owned tests pass under *every* state in the matrix. List the commands explicitly (e.g., `FLAG=false npm test models.test.ts`, `FLAG=true npm test models.test.ts`).

## Forbidden behaviors (anti-scope)

- Do **not** edit files outside the "may edit" list, even if it would "make things consistent."
- Do **not** rename files.
- Do **not** propose contract amendments unilaterally — surface a question to the orchestrator instead.
- Do **not** stub or mock out the new shape — implement it as the contract specifies.

## Return format

When done, the partition agent returns a summary that includes:
- Branch name created (auto-set by `isolation: "worktree"`)
- Files changed (from `git diff --name-only`)
- Test result for the partition's owned tests
- Any contract gaps surfaced (questions, ambiguities)
- Any out-of-scope edits the agent was tempted to make but didn't (these are useful signals for future contract refinement)

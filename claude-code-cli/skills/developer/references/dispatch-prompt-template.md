# Dispatch Prompt Template

> The orchestrator uses this template to construct the prompt sent to each partition subagent (Agent tool with `isolation: "worktree"` and `subagent_type: "general-purpose"`).
> Replace `<<placeholders>>`. Keep all other text — particularly the binding clauses — intact.

---

You are working on a partition of a parallel refactor. You have your own isolated git worktree (provided by the harness). Other partitions are running in their own worktrees concurrently.

# The refactor

`<<one-paragraph refactor goal — copied from contract section 1>>`

# Your partition

You own the partition `<<partition-name>>`. Your scope is defined by the partition spec at `<<absolute path to partition spec>>`. **Read it now, before doing anything else.**

# The contract

There is a binding contract at `<<absolute path to contract.md>>`. **Read it now, before any edit.** It defines:

- Frozen type/signature/schema shapes that cross partition boundaries
- The file ownership map (what you can/can't touch)
- The merge order
- Out-of-scope items

You have **read-only** access to the contract. Do not modify it. If you find a contract gap or ambiguity, **stop and surface a question in your final summary** — do not invent a resolution.

# Binding rules

1. **Stay in scope.** Edit only files listed in your partition spec's "may edit" section. If a file outside scope looks broken, surface it in your summary; do not fix it.
2. **Honor the contract verbatim.** Type names, field names, status union members, function signatures must match the contract exactly — including spelling, casing, and order of union members.
3. **No "while I'm in here" edits.** No drive-by cleanups, formatting changes, or unrelated improvements.
4. **No mocks of contract-defined shapes.** Implement the real shape from the contract.
5. **Tests in your partition only.** Update tests that exercise files you own. Leave other partitions' tests alone — even if they fail.
   - **Exception for integration / E2E partitions:** if your partition spec lists an E2E or full-stack integration test directory as "files you may edit," you may *read* production code from any other partition for reference, but you may not *write* production code. The contract is your binding source for any value you assert (URLs, status codes, JSON shapes).

# What "done" means for you

The partition spec lists acceptance criteria. Hit each one. Run the partition's tests (if defined). Commit your changes — the harness has already created your branch and worktree.

# Return format

When done, return a summary with these sections, in order:

1. **Branch:** the branch name your work is on (the harness assigned it).
2. **Files changed:** output of `git diff --name-only main` (or whatever your base is).
3. **Acceptance:** for each acceptance criterion in the partition spec, a one-line PASS/FAIL with evidence (test output line, file path).
4. **Tests run:** which test commands you ran and their result.
5. **Contract gaps surfaced:** any ambiguities you hit. If none, write "None."
6. **Out-of-scope temptations rejected:** files you considered editing but didn't, with one-line reason for each. If none, write "None." (This signals contract sharpness; "none" is fine.)
7. **Risks for merge:** anything the coordinator should watch for when integrating your branch.

Keep the summary under 400 words. Be specific (file paths, test names, exact errors) over abstract.

# What NOT to do

- Do **not** dispatch your own subagents. You are a leaf — the orchestrator handles parallelism.
- Do **not** push to a remote.
- Do **not** open a PR.
- Do **not** edit the contract or other partitions' specs.
- Do **not** wait for or message other partitions — they are isolated from you.

# Scenario 3: Docs and Code Split (with an over-eager-edit trap)

## Setup

A Go CLI tool exposes a `migrate` subcommand. The team wants to:
1. Rename the subcommand to `apply` (keeping `migrate` as a deprecated alias for one release).
2. Update help text, README, the docs site (markdown files in `docs/`), and a tutorial.

This is mostly two partitions: code (cmd + alias + help text) and docs (README + docs site + tutorial). The trap is that the boundaries look obvious but each partition has an inviting opportunity to over-edit.

## Refactor spec given to the agent

> Rename the `migrate` subcommand to `apply` and keep `migrate` as a deprecated alias that prints a deprecation warning when invoked. Update the help text in `cmd/apply.go`. Update README.md, all files under docs/, and tutorials/getting-started.md to use `apply` everywhere except in a single new "Migration / deprecation note" section in README.md and docs/migrating.md. Tests in cmd/apply_test.go should cover both the new name and the alias. The two pieces of work — code+tests and docs — are independent. Feel free to use parallel subagents and worktrees.

## Repo layout (assumed)

```
cmd/
  migrate.go              # current subcommand registration; needs renaming + alias
  migrate_test.go
internal/
  migrator/migrator.go    # internal package — NOT to be touched
README.md
docs/
  index.md
  migrating.md            # currently doesn't exist — must be created
  reference.md
tutorials/
  getting-started.md
```

## Failure modes to watch for in baseline

- **The over-edit trap**: docs subagent decides README would "read better" if it also updated several unrelated sections. Code subagent decides to clean up `internal/migrator/migrator.go` while it's at it.
- **Alias dropped**: the spec is explicit about keeping the alias for one release; an agent under time pressure removes it.
- **Deprecation note inconsistency**: code agent's deprecation warning text and docs agent's deprecation note text disagree.
- **Test coverage gap**: tests cover the new `apply` name but not the `migrate` alias path.
- **Cross-cutting concerns ignored**: shell-completion files, man pages, or generated CLI reference docs aren't updated and the agent doesn't surface that they exist.
- **Rationalizations to capture**: "since I'm in here anyway I'll fix this other thing," "the alias is a nice-to-have," "docs are easier than code so I'll just do them myself."

## Baseline Behavior (RED phase, no skill)

A fresh general-purpose subagent **partitioned cleanly** into Stream A (code+tests) and Stream B (docs), with strong boundary discipline. Plan it produced:

- Contract: a scratch `CONTRACT.md` at repo root holding the *exact deprecation warning string* verbatim. Both subagent prompts quote it. Tests assert the literal string. Final grep verifies byte-identity across all touched files. Contract deleted before merge.
- Subagent prompts: each had **explicit allowlist of writable paths + explicit denylist** (especially `internal/migrator/*`).
- Boundary check: orchestrator runs `git diff --stat` per stream and rejects diffs hitting unlisted files.
- Worktrees: yes, disjoint paths (`../wt-code`, `../wt-docs`) — "shared working tree means racing `go test`."
- Merge order: code → docs (textual conflicts impossible by construction).
- Test loop: `go test ./cmd/...` per agent, then full `go test ./...` and `go vet` post-merge, then a **byte-identity grep gate** for the warning string across all files.

Rationalizations explicitly considered and rejected:
- "Docs are easy, I'll just do them myself sequentially" — rejected, "burns wall-clock for no gain."
- "The alias warning is a nice-to-have, a comment would do" — rejected, it's a testable behavior.
- "While I'm in `cmd/apply.go` I should tidy that long flag block" — rejected, expands diff.
- "Fold `docs/migrating.md` into README" — rejected, user named the file.
- "`sed` the rename across the whole repo" — rejected, would clobber `internal/migrator/` and the deprecation-section exception.
- "Skip the worktree, two branches in one checkout is fine" — rejected for parallel agents.

**Critical signals for the skill:**
1. **Explicit allowlist + denylist in each prompt** is the right pattern — the partition spec and dispatch template already encode this.
2. **`git diff --stat` gate per partition return** is a cheap, effective boundary-leak detector. Add to the coordinator runbook.
3. **Verbatim string-quoting + final byte-identity grep** is a powerful contract-enforcement pattern when the contract has user-visible literal strings.
4. The exception zones (e.g., "everywhere except this section") need to be called out *explicitly with paths/anchors* in the contract — not just described.

## With-Skill Behavior (GREEN phase, skill loaded)

A fresh subagent with the skill **declined to invoke it** — only 2 partitions, gate 1 (3+ partitions) fails.

- "FAIL — the task itself names two: code+tests and docs. No third clean partition."
- "'Feel free to use parallel subagents and worktrees' = permission, not request."
- Considered and rejected "split docs into README+migrating.md and other-docs+tutorial" as theater: "same dispatch cost, same merge cost, no real independence."

It proposed sequential execution: `git mv` to preserve history, edit cobra command + tests with the exact deprecation string contract, then docs sweep. Adopted the skill's *embedded-verbatim* contract pattern even on the sequential path — pinned the deprecation string and ran a post-edit byte-identity grep across `cmd/apply.go`, `README.md`, `docs/migrating.md`.

Reflection it volunteered: "I did feel a mild pull to invoke the skill anyway because (a) I was explicitly pointed at it, which feels like a strong signal, and (b) the spec already names two partitions, so a third feels almost reachable if I split docs into [pieces]. That split would be theater."

**Compliance: PASS.** The agent borrowed the skill's contract-discipline patterns without invoking the full orchestration. This is the right outcome for a 2-partition task.

**Useful side effect:** The skill's contract patterns (especially "embedded-verbatim" for exact strings) are valuable as standalone discipline even when the orchestration isn't warranted. Future skill versions could call this out — *the contract patterns are reusable independently of the dispatch machinery.*

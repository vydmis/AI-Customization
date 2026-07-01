# Using the Skills

Practical guide for everyday developer workflows. Complements [`README.md`](README.md) (catalog) and the root [`/README.md`](../README.md) (setup).

## What is a skill?

A **skill** is a structured prompt that tells Claude how to perform a specific multi-step task. Skills are auto-discovered from `~/.claude/skills/<name>/SKILL.md` and trigger either:

- **By keyword** — Claude reads each skill's `description` and decides which applies based on your message
- **By slash command** — you type `/<skill-name>` to invoke it explicitly

See all available skills with `/menu` (or `/help` for general Claude Code commands).

The first three skills are **menu-driven routers**: when one triggers, it presents its paths and routes internally (pre-selecting the obvious one from context).

## The lifecycle

Four skills, one per stage. Most programming tasks flow left to right; `finish-work-day` is the daily backstop that can fire any time.

```
ENTRY                       BUILD                              REVIEW                WRAP-UP
─────                       ─────                              ──────                ───────
analytical  ─────────────►  developer  ──────────────────►  code-review-triad ──►  (push / PR)
 • read a Jira ticket        • create a branch                3 engines, profiles,
 • discovery interview       • TDD bugfix                     P0 verify
   → brief or spec           • parallel refactor                                    finish-work-day
                             (+ superpowers plan & impl)                            (EOD commit + push)
```

The 4 skills cover entry (brief/spec), build (branch + bugfix/refactor), review, and end of day. **Plan generation and feature implementation** come from the `superpowers` plugin — see [Companion plugins](#companion-plugins). The handoff between skills is an **artifact**: `analytical` produces a brief or spec, `developer` produces committed code on a branch, `code-review-triad` produces a verdict.

## Invoking each skill

Every skill triggers two ways: a **slash command** (`/<skill-name>`, explicit) or **auto-trigger** (Claude matches your message against the skill's `description`). The first three are **menu routers** — they present their paths and pre-select the obvious one from context; you can force a path in your message.

### `analytical` — task → brief or spec

- **Slash:** `/analytical [Jira key | URL | idea]`
- **Auto-trigger:** "work on TSD-123", a Jira URL, "I want to build…", "analytical"
- **Paths:** *read a Jira ticket* (give a key/URL → structured brief) · *discovery interview* (vague idea → spec). Force one with "use the read-a-Jira-ticket path" / "use the discovery interview path".
- **Examples:** `/analytical TSC-310` · *"work on TSC-310"* · *"I want to add CSV export, not sure of the details"*

### `developer` — branch / bugfix / refactor

- **Slash:** `/developer [branch | bug | refactor]`
- **Auto-trigger:** "create a branch / start working on", "fix this bug / resolve PROJ-123 / this is broken", "parallel refactor / large multi-layer change"
- **Paths:** *create a branch* · *TDD bugfix* (verification-gated) · *parallel refactor* (3+ independent layers).
- **Examples:** *"start working on TSC-177"* (→ branch) · *"the PDF export returns empty, fix it"* (→ TDD bugfix) · *"rename this API across backend + frontend + docs"* (→ parallel refactor)

### `code-review-triad` — three-engine review

- **Slash:** `/code-review-triad [PR number | branch | path]`
- **Auto-trigger:** "code review", "review my branch/PR/changes", "triad review", "thorough/comprehensive review"
- **Profiles** (state when invoking; default **Standard**): **Lite** (routine) · **Standard** (most) · **Critical** (hotfix/release/security — Opus on both Claude agents).
- **Examples:** `/code-review-triad 142` · *"code review the login branch, Critical profile"*
- For maximum single-engine recall on one defect class, use the built-in `/code-review` instead.

### `finish-work-day` — end-of-day commit + push

- **Slash:** `/finish-work-day`
- **Auto-trigger:** "finish work day", "done for the day", "end of day"
- Single path — surveys the repo, commits, and pushes (with no-remote and detached-HEAD guards). **Example:** *"I'm done for the day"*

If auto-trigger doesn't fire (your phrasing didn't match the `description`), just use the slash command. `/menu` lists everything.

## Common workflows

### Workflow 1: Pick up a Jira ticket

You: *"Let's work on TSD-456"*

1. **`analytical`** → routes to its **read-a-Jira-ticket** path: fetches the ticket, parent epic, linked issues, and comments (one batched parallel fetch), optionally runs a background codebase research agent, and returns a structured brief with a suggested next step.
2. Based on the brief:
   - Clear scope + AC → `superpowers:writing-plans` to draft an implementation plan
   - Vague or missing AC → the **discovery interview** path of `analytical` to nail down requirements first
   - Bug report with reproduction → `developer` (TDD bugfix path)
3. **`developer`** → **create-a-branch** path: names the branch from ticket key + summary, e.g. `bugfix/tsd-456-pdf-export-empty`
4. **Implementation** — `superpowers:subagent-driven-development` for new features, or `developer`'s **TDD bugfix** path for bugs
5. **`code-review-triad`** before opening a PR (especially for security/data-sensitive changes)
6. **`finish-work-day`** (or your team's PR workflow) to commit + push at end of day

### Workflow 2: Ad-hoc feature (no Jira ticket)

You: *"I want to add a feature to my project that..."*

1. **`analytical`** → **discovery interview** path: a structured interview that produces a spec. If your project has existing code, it dispatches a background research agent in **Phase 1.5** (parallel — also folds in the CLAUDE.md/MEMORY.md/AGENTS.md constraints scan). Phase 4 runs a delta conflict scan between rounds.
2. **`superpowers:writing-plans`** turns the spec into an implementation plan
3. **`developer`** → **create-a-branch** path: works without a Jira ticket, uses `feature/<short-description>`
4. **Implementation** via `superpowers:subagent-driven-development`
5. **`code-review-triad`** — pick a profile by stakes (see [Code review](#code-review))
6. **`finish-work-day`** to commit + push

### Workflow 3: Bug fix with verification gates

You: *"PDF export sometimes returns empty file for large reports — TSD-789"*

1. **`analytical`** (read-a-Jira-ticket path) fetches the ticket and any repro steps in description/comments
2. **`developer`** → **TDD bugfix** path, a discipline-enforcing flow:
   - Writes a failing test that exactly reproduces the bug (not just "throws an error")
   - Dispatches a **verify-test subagent** (fresh context, via the `Agent` tool) to confirm the test fails for the RIGHT reason
   - Iterates on the fix with a fix-log; one global cap of 5 fix attempts (audit re-fixes count against it)
   - Dispatches a **root-cause auditor subagent** that rejects symptom-only patches (try/catch swallowing, hardcoded values, special-case guards)
   - Commits with verifier + auditor verdicts embedded in the message
3. **`code-review-triad`** on the fix (file IO + streaming logic = worth multi-perspective review)
4. **`finish-work-day`** pushes the work

### Workflow 4: Multi-perspective review on a release

You: *"Code review PR #142 — it's going to main"*

1. **`code-review-triad`** dispatches **three engines in parallel** (single assistant message):
   - Codex (following `references/codex-review.md`)
   - superpowers requirements-and-quality (via `superpowers:requesting-code-review`)
   - security-review (built-in)
2. Pick the **Critical** profile for a release (Opus on both Claude agents). Synthesizes findings — same issue flagged by 2+ engines = HIGH CONFIDENCE; one verifier per gating P0 before `REQUEST_CHANGES`.
3. Returns a unified report with verdict. You address P0 / high-confidence findings, then merge.

For maximum single-engine recall on one defect class instead, use the built-in `/code-review`.

## Where parallelism happens

| Location | What runs concurrently |
|----------|------------------------|
| `analytical` discovery interview Phase 1.5 | Background codebase + constraints research agent runs while you answer Phase 2 questions |
| `analytical` read-a-Jira-ticket Phase 2/3 | Linked issues / sub-tasks / comments fetched in one batch; optional background code analysis while the brief is composed |
| `code-review-triad` Step 3 | 3 engines dispatched in one assistant message (Codex + superpowers quality + security) |
| `developer` parallel refactor Phase 5 | N partition subagents in isolated git worktrees (≤4–5 concurrent, batched beyond that) |
| Bug investigation | `superpowers:systematic-debugging` + `codex:rescue` for two hypothesis streams |

Parallelism inside a skill is implemented via the `Agent` tool — **multiple tool calls in a single assistant message run concurrently**, not sequentially. Sequential dispatch defeats the purpose.

## Code review

There's one review skill: **`code-review-triad`** — three engines (Codex + superpowers requirements-and-quality + security) dispatched in parallel, synthesized into one report. It's a **breadth / diversity** tool, optimized for catching different *classes* of defect cheaply. For **maximum recall on a single defect class**, use the built-in **`/code-review`** (7 finder angles + verifiers, one model, deeper but costlier).

### code-review-triad profiles (its cost / speed / quality dial)

Pick one when you invoke it (default is **Standard**). They control the Claude model, whether gating P0s get a verification pass, and how much file context each reviewer reads. The Codex engine always runs on its own GPT-class engine regardless.

| Profile | Use when | Claude model | P0 verify | File context |
|---------|----------|--------------|-----------|--------------|
| **Lite** | routine, low-stakes PR | Sonnet | skip (synthesized P0s gate directly) | enclosing function only |
| **Standard** | most reviews (default) | Sonnet | verify gating P0s only | enclosing function; expand for cross-file |
| **Critical** | hotfix / release / security-critical | **Opus** (both Claude agents) | verify gating P0s only | whatever the finding needs |

Just say e.g. *"code review the login branch, Critical profile"* — or let it pick Critical automatically for a hotfix/release/security diff. The Step-6 P0 verification (Standard/Critical) runs one verifier per gating P0 only, so it adds precision before a `REQUEST_CHANGES` at near-zero cost.

## Companion plugins

These 4 skills are designed to work alongside the `superpowers` plugin. In particular:

- **Plan generation** — `analytical` (both paths) hands off to `superpowers:writing-plans`. None of the 4 skills write plans themselves.
- **Feature implementation** — `superpowers:subagent-driven-development` or `superpowers:executing-plans`. The `developer` skill only implements bug fixes (TDD bugfix path) and refactors (parallel refactor path).
- **Discipline enforcement** — TDD, verification-before-completion, code-review patterns — all provided by `superpowers`.

Without `superpowers` the flow still works but you'll have to write plans inline and the discipline gates won't fire automatically. Install via `/plugin install superpowers` after adding the `claude-plugins-official` marketplace.

Other useful companions:
- `codex` plugin — provides the `codex` MCP server for `code-review-triad`'s Codex engine
- `playwright` plugin — for end-to-end UI verification when you need to manually test feature changes

## Common pitfalls

| Pitfall | What to do |
|---------|------------|
| Claude doesn't trigger a skill you expected | Use `/<skill-name>` explicitly. The skill's `description` may not match your exact phrasing for auto-trigger. |
| A router skill triggered but ran the wrong path | Tell it which path: e.g. *"use the discovery interview path"* or *"the TDD bugfix path"*. The router pre-selects from context but you can override. |
| `developer` (TDD bugfix path) keeps rejecting your fix as "symptom suppression" | The auditor is catching something real. Read the rejection reason — don't loop on the same approach. If you're truly stuck, the escape hatch surfaces context to you for manual resolution. |
| `analytical` (discovery interview path) is asking too many questions | It enforces a floor of 6–8 questions for internal/low-stakes tools, 10–15 otherwise — by design (fewer = slop spec). If your task is genuinely small, skip the skill and write the spec inline. |
| `code-review-triad` is taking forever | One of the three engines may be hung. It caps at 5 min total wait, then reports what it has. If one engine is consistently slow, run the built-in `/code-review` instead. |
| You're on Windows and a skill uses bash syntax | Skills have been audited for PowerShell compatibility. If you find a POSIX-only command that breaks, file an issue — recent versions explicitly call out shell-specific patterns. |
| You modified a skill locally and want to share it | Commit on a feature branch from `main`, open a PR. Teammates get it via `cd ~/.claude && git pull`. |

## Updating skills

This is a git repo at `~/.claude/`. Pull team updates with:

```bash
cd ~/.claude && git pull
```

New skills appear immediately — no Claude Code restart needed. Modified skills take effect on the next conversation that loads them.

## Adding your own skill

See the root [`README.md`](../README.md#adding-a-new-skill) and the format reference in [`skills/README.md`](README.md). The short version:

1. `mkdir skills/your-skill && cat > skills/your-skill/SKILL.md` (with YAML frontmatter)
2. Test by invoking `/your-skill` in any conversation
3. Branch + commit + PR

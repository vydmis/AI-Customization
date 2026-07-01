---
name: code-review-triad
description: Use when a code change needs a lean three-engine review and you want diverse perspectives over deep single-model recall (release branch, security-sensitive change, or user asks for a "code review / triad / 3-agent / balanced / thorough review"). Dispatches three reviewers — Codex, superpowers requirements-and-quality, and security — in parallel, then synthesizes one report. Trigger phrases — "code review", "review my branch/PR/changes", "triad review", "/code-review-triad".
argument-hint: "[PR number | branch name | path]"
---

# Code Review (Triad)

Three different review *engines*, one diff, parallel dispatch. Optimized for
**perspective diversity at low cost**, not exhaustive single-model recall.

**Core principle:** a GPT-class reviewer, a Claude requirements-and-quality
reviewer, and a Claude security reviewer each catch a different *class* of
defect; cross-engine agreement is a high-confidence signal. Breadth, not depth —
for maximum recall on one defect class, use the built-in `/code-review`.

## When to Use

- You want a fast, cheap, diverse review (3 agents, 2 on Claude)
- Release branch / hotfix to production
- Security-sensitive change — auth/authz, PII or employee data, payments,
  external input parsing, file upload/download, crypto
- User asks for a "code review", "triad", "3-agent", or "balanced" review

## When NOT to Use

- Small, obvious change (one-line fix, doc tweak) — a single Codex pass
  (`references/codex-review.md`) or the built-in `/code-review` is enough
- You need maximum recall on one bug class — use the built-in `/code-review`
  (7 angles + verify)
- A single reviewer is already running on this diff — don't duplicate
- Only one engine is available — fall back to it, drop the "triad" framing

## When to reach for this vs. the built-in code-review

| Approach | Engines | Bias | Cost |
|----------|---------|------|------|
| Code Review (Triad) — this | 3 (Codex + requirements-and-quality + security) | breadth / diversity | low |
| built-in `/code-review` | 7+ finders + verifiers, one model | max recall, one model | higher |

## Profiles (pick one before dispatching — the cost / speed / quality dial)

Default is **Standard**. The Codex engine always runs on its own GPT-class
engine; the model column controls only the two Claude agents.

| Profile | Use when | Claude model | P0 verify (Step 6) | File context (Step 3) |
|---------|----------|--------------|--------------------|-----------------------|
| **Lite** | routine, low-stakes PR | Sonnet (default) | skip — synthesized P0s gate directly | enclosing function only |
| **Standard** | most reviews (default) | Sonnet (default) | yes — gating P0s only | enclosing function; expand for cross-file |
| **Critical** | hotfix / release / security-critical | **Opus** (both agents) | yes — gating P0s only | whatever the finding needs |

State the chosen profile in the final report header.

## Workflow

### Step 1: Determine target

Same branch-determination logic as `references/codex-review.md` Step 1: explicit
branches win; for "review this PR" the current branch is source and the target
comes from `gh pr view --json baseRefName -q .baseRefName` (or Azure DevOps
equivalent), falling back to `develop` → `main` → `master`; a PR number →
`gh pr view <N> --json headRefName,baseRefName`. Confirm the target with the
user before dispatching.

### Step 2: Generate the diff ONCE

`git diff <target>...HEAD` (three-dot, against merge base). **Generate once, pass
to all three reviewers as text** — never have each re-fetch. If >50KB or >200
files, warn the user and offer to scope to specific directories.

### Step 3: Dispatch 3 reviewers IN PARALLEL

**All three Agent calls MUST go in a single assistant message** to run
concurrently. Reference each reviewer skill **by name** (the subagent loads it
via the Skill tool) — never hardcode absolute or plugin-version paths.

For the **Critical** profile, set `model: "opus"` on the two Claude agents
(uncomment the lines below) **and drop the "do not read entire large files"
clause from the scoping rule** so reviewers can pull whatever a finding needs.
Lite/Standard leave the model on the default and keep the full scoping rule.

Every reviewer prompt carries the same **context-scoping rule** to control cost:
*"Read only the enclosing function/class of each changed hunk. Expand to other
files only to trace a caller/callee or a cross-file invariant. Do not read
entire large files."*

```
Agent(
  description: "Codex review",
  subagent_type: "general-purpose",
  prompt: "Review this PR diff following the Codex-review methodology in
           references/codex-review.md (read it first). <context-scoping rule>.
           Diff: <diff>. Source/Target: <branch>. Return findings with severity
           (P0/P1/P2), file:line, and a fix."
)
Agent(
  description: "Requirements & quality review",
  subagent_type: "general-purpose",
  // model: "opus",   // Critical profile only
  prompt: "Review this PR diff against requirements and code quality. Invoke the
           superpowers:requesting-code-review skill via the Skill tool and follow
           its code-reviewer methodology (plan alignment, separation of concerns,
           error handling, edge cases, architecture, tests). <context-scoping
           rule>. Diff: <diff>. Return Strengths, then Issues labeled
           Critical/Important/Minor with file:line and how to fix."
)
Agent(
  description: "Security review",
  subagent_type: "general-purpose",
  // model: "opus",   // Critical profile only
  prompt: "Review this PR diff for security issues ONLY — auth, injection,
           secrets, input validation, data exposure, crypto misuse. Use the
           security-review skill (invoke via the Skill tool). <context-scoping
           rule>. Diff: <diff>. Return findings with severity (P0/P1/P2),
           file:line, and a fix."
)
```

### Step 4: Collect returns

Wait for all three (cap 5 min). If one fails or returns nothing, note it
**"reviewer unavailable"** and continue — never block on a single failure.

### Step 5: Synthesize

**Normalize every engine's severity onto one P-scale first** (engines differ:
Codex P0/P1/P2; quality Critical/Important/Minor; security P0/P1/P2 or
High/Med/Low):

| Engine label | Normalized |
|--------------|------------|
| Critical / High / P0 | **P0** |
| Important / Medium / P1 | **P1** |
| Minor / Low / P2 | **P2** |

Then per unique finding:
- **2+ engines** = **HIGH CONFIDENCE** (confidence ≠ severity — see Synthesis rules)
- **1 engine** = keep its normalized severity, note the source
- **Conflicting verdicts** = present both, let the user decide

Deduplicate by `file:line + first 30 chars of description`; on a severity tie
between engines, keep the **higher**.

### Step 6: Verify gating findings (Standard & Critical only — skip for Lite)

Before issuing REQUEST_CHANGES, run **one verifier agent per gating P0** (only
P0s — never the full set; verifying everything defeats the cost profile). Give
it the finding + the enclosing hunk/function; it returns **CONFIRMED / REFUTED**
with a one-line reason.
- REFUTED **non-security** P0 → demote to P1 labeled "unconfirmed", no longer gates.
- **Security P0** → drop only on a *conclusive* refutation with proof; if the
  verifier is uncertain or merely unconvinced, keep it gating (rule 4 — never
  drop a security finding on doubt). A conclusively-disproven finding is a false
  positive being removed, not a downgrade — so this does not violate rule 4.
- 0 P0s → skip this step entirely.

### Step 7: Present unified report

```markdown
## Code Review (Triad): <source> → <target>  ·  profile: <Lite|Standard|Critical>

**Engines:** Codex ✓ | Requirements & Quality ✓ | Security ✓
**Files changed:** N | **Lines:** +X / -Y

### High-confidence findings (2+ engines agreed)
- **[file:line]** — <description> *(Codex, Security)* — Fix: <suggestion>

### Single-engine findings
#### P0 — Must fix    #### P1 — Should fix    #### P2 — Consider
- **[file:line]** *(engine)* — <description> — Fix: ...

### Conflicting verdicts
- **[file:line]** — Codex says X, Quality says Y. Recommended: <synthesis>

### Verdict
APPROVE | REQUEST_CHANGES | COMMENT — gated on any gating P0
correctness/security/behavior finding (must survive Step 6 under
Standard/Critical; synthesized P0s gate directly under Lite) — not on cosmetic nits

---
*Code Review (Triad) · profile <…>*
```

## Synthesis rules

Apply **in order** — first match wins:

1. **Cosmetic or substantive?** Cosmetic = pure style, no behavior change
   (formatting, naming, comment, provably-dead-and-harmless code). Substantive =
   correctness, security, behavior, or anything that *might* mask a logic bug.
   **When in doubt, substantive.** E.g. a redundant `x > 0 && x > 5` may be a
   half-finished edit → substantive (low severity, "confirm intent").
2. **Cosmetic never gates and is never upgraded**, even with 2+ engines — list
   as "high-confidence, minor". *Overrides rule 3.*
3. **Substantive: agreement raises confidence and severity by at most one level
   — total.** 2+ engines → HIGH CONFIDENCE + one-level upgrade (P2→P1, P1→P0),
   whether 2 or 3 agreed. Never twice. P0 is the ceiling.
4. **Security: never downgrade, never reclassified as cosmetic** — always gates
   per its severity. *Overrides rule 2.*
5. Single-engine, non-security, **non-hot-path** P2: list, don't gate.
6. **Performance on a hot path** (request handler, tight loop, query builder) can
   be P0 even from one engine. *Overrides rule 5.*

## Important rules

- **NEVER dispatch sequentially** — parallel wall-clock is the only value; all
  three Agent calls in one message.
- **Generate the diff once**, pass as text; reviewers never re-fetch.
- **NEVER auto-approve or auto-merge** — present the verdict, the user decides.
- **NEVER drop a security finding** even from a single engine.
- **ALWAYS cite which engine flagged each finding** — provenance is the trust signal.
- **Don't expect built-in code-review-level recall** — this is a breadth tool.

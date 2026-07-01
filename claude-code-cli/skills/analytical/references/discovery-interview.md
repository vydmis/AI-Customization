# Discovery interview

## Overview

Transform vague ideas into implementable specs through iterative interview. Never write code from a one-line request — extract problem, users, journey, data, scale, integrations, security, and ops first.

**Core principle:** If you can't write 10+ specific questions about a request, you don't understand it well enough to build it.

## When to Use

- User describes a feature/product in 1-3 sentences without acceptance criteria
- User says "build me an app/tool/service that..."
- Spec is missing user journeys, data model, or success metrics
- You catch yourself starting to code without knowing who will use the result

## When NOT to Use

- Bug fix with reproducible steps (use the Developer skill — TDD bugfix path)
- Refactor with explicit scope
- Spec already exists and is detailed enough — go implement
- Single-file utility script the user can describe completely in one sentence

## Process

### Phase 1: Orient (3 questions, count toward total)

Use `AskUserQuestion` to learn:
1. The problem in one sentence
2. Who uses it
3. New build vs. improving existing

Classify project type → backend / frontend / CLI / mobile / fullstack / script / library / internal tool. This determines which categories to prioritize in Phase 2.

**Abort check:** If Phase 1 reveals the goal is better solved by an existing tool (spreadsheet, Jira saved view, off-the-shelf SaaS, a 30-line script against an existing API), recommend that and skip to Phase 7 with "don't build" as the proposal. Not every vague request deserves a custom build.

### Phase 1.5: Background codebase + constraints research (optional)

If Phase 1 reveals a codebase exists (existing repo in cwd, user mentions specific files/modules/integrations), dispatch a background research agent BEFORE starting Phase 2 — it runs **while** the user answers your category questions, no extra wall-clock cost.

```
Agent(
  description: "Codebase + constraints research for discovery",
  subagent_type: "Explore",
  run_in_background: true,
  prompt: "Find code related to <topic from Phase 1 Q1>. Look for: existing similar features, relevant modules, current data model, integration points with external services. ALSO scan CLAUDE.md, ~/.claude/MEMORY.md, and AGENTS.md for project/user constraints (banned libraries, naming conventions, security rules, build commands). Report file paths + one-line summaries AND a 'Constraints' section. Under 350 words."
)
```

This single dispatch covers **both** the codebase scan and the constraints scan (CLAUDE.md / MEMORY.md / AGENTS.md) — Phase 5 then *verifies* they were surfaced rather than scanning again.

**Collect before the data/tech questions:** before you ask the first Category **C (Data) / D (Tech) / F (Integrations)** question, explicitly collect the background result — **await it if still running**, because that's the point where its findings change what you ask. Fold findings into the next `AskUserQuestion` to ground it in actual code:

> *"I see you already have `Repositories/ProjectRepository.cs` using HttpClient — should new allocation data live alongside it, or in a separate module?"*

**Don't block earlier phases waiting for the agent.** If it's still running when you reach the first C/D/F question, wait there (2 min cap).

**Skip when:** greenfield project, no codebase named, or user said no integration with existing code.

**Edge cases:**

- **Phase 1 Q1 is multi-select or "something else"** → delay dispatch until Phase 1 answers land. Better to lose 2 min of parallelism than scan with a wrong seed.
- **Agent still running at the first C/D/F question or Phase 5** → 2 min cap. If not back, proceed noting "codebase scan incomplete" as a risk in the spec's Open Questions section.
- **Agent returns mid-Phase-2** → ground only *future* questions; don't re-open already-answered ones.
- **Phase 2 reveals a brand-new area not in initial seed** (e.g., a separate billing system surfaces) → dispatch a second targeted Explore. Max 2 dispatches total per interview.
- **Phase 1 abort check fires** ("use existing tool") → ignore the background agent's result when it returns. You can't cancel `run_in_background`, just don't read.

### Phase 2: Category Deep Dive

Work through relevant categories. For each: 2-4 questions, detect uncertainty, offer research when needed. See [category-questions.md](category-questions.md) for the question bank and project-type priority matrix.

Categories: Problem & Goals, UX & Journey, Data & State, Tech Landscape, Scale & Performance, Integrations, Security & Access, Deployment & Ops.

### Phase 3: Research Loops

When user uses uncertain language ("I think...", "I've heard X is good", picks tech without rationale) — offer research via WebSearch / Context7 / oracle agent. Return with **informed follow-up questions**, not just an info dump.

### Phase 4: Resolve Conflicts (delta scan after each Phase 2 round; verbose verdict once at close)

**Forcing function — non-negotiable:** between Phase 2 rounds, run the conflict scan — but only over the checks whose **inputs now both exist** (a delta scan: don't re-evaluate a check whose second input you still haven't collected). The moment a conflict's two inputs are both known, surface it immediately:

> *"Conflict scan: detected — A vs. B. Surfacing now."*

State the full verbose "clean" verdict **once, at Phase 2 close** (not every round), listing what was checked:

> *"Conflict scan clean (checked: SLA vs. scope, solo vs. shared, greenfield vs. integration, stack vs. ecosystem, scale vs. infra, greatest-hits patterns)."*

Silently skipping a now-checkable conflict is a Phase 4 violation. Surfacing early is cheaper than at the end.

**Scan checklist** (evaluate a check once both its inputs are collected):

1. **SLA vs. scope** — Is a performance/time target stated? Multiply by current scope. *Example caught in testing: "5 min run" + "auto-check every package via NuGet API" = API-bound work that may exceed SLA for big solutions.*
2. **Solo vs. shared visibility** — "Only me" + "shared dashboard" = conflict. "Distributable CLI" + "centralized config" = conflict.
3. **Greenfield vs. integration** — "New tool" + "must replace existing X" = hidden migration scope. "Greenfield" + "must match existing patterns from system Y" = constraint conflict.
4. **Stack vs. ecosystem** — Tech choice + required integrations compatible? *Examples: PowerShell + "cloud function" mismatch; "static site" + "real-time updates" mismatch; "mobile-only" + "needs background tasks" platform mismatch.*
5. **Scale vs. infra** — "Millions of users" + "single server" = conflict. "Real-time" + "polling backend" = conflict.
6. **Greatest-hits legacy patterns** (always check):
   - "Simple AND feature-rich"
   - "Real-time AND cheap infrastructure"
   - "Highly secure AND frictionless UX"
   - "Fast to build AND future-proof"
   - "Offline-first AND always-fresh data"
   - "Read-only AND triggers actions"
   - "Auto-suggest commands AND no write permissions"

**Surface mechanism:** When a conflict is detected, use `AskUserQuestion` with options "Prioritize X / Prioritize Y / Explore alternatives" — each describing what's lost. ("Explore alternatives" serves as the uncertainty option here — don't add a fourth.)

**Output requirement at Phase 2 close:** Before moving to Phase 5, the orchestrator must have **either** resolved every detected conflict via user choice, **or** explicitly logged it in the spec's "Open Questions for Implementation" section with the deferred decision. No silent carry-over.

### Phase 5: Completeness Check

Before writing the spec, verify:

- [ ] Problem statement clear, success metrics defined
- [ ] User journey mapped, core actions + error states defined
- [ ] Data model understood
- [ ] Integrations + scale + security + deployment specified
- [ ] All tradeoffs explicitly chosen (no TBDs)
- [ ] Verified the Phase 1.5 research surfaced project/user constraints (banned libraries, naming, security rules from `CLAUDE.md` / `~/.claude/MEMORY.md` / `AGENTS.md`) and folded the relevant ones into the spec — only scan now if Phase 1.5 was skipped

Missing items → go back to Phase 2.

### Phase 6: Confirm & Write Spec

Summarize understanding back to the user in plain language. After they confirm, write the spec using [spec-template.md](spec-template.md).

**Spec location (resolve in this order):**
1. An existing `docs/specs/` directory at the repo root → write there.
2. Else an existing `specs/` directory at the repo root → write there.
3. Else the superpowers default `thoughts/shared/specs/` (relative to repo root via `git rev-parse --show-toplevel`).

Filename: `YYYY-MM-DD-<name>.md`. If none of those dirs exist or you're not in a git repo, ask the user where to write — never silently drop the file in `cwd`. Offer concrete alternatives: create `docs/specs/`, an existing project repo, a Confluence/Notion page, or `~/Documents/specs/`.

### Phase 7: Handoff

Ask via `AskUserQuestion` how to proceed. Name the specific next step for each choice so the user knows what's about to happen:

- **Write an implementation plan from this spec** → `superpowers:writing-plans` (recommended for any non-trivial build)
- **Start implementing now** → `superpowers:subagent-driven-development` or `superpowers:executing-plans` (the latter if a plan already exists)
- **Create the working branch first** → the Developer skill (create-a-branch path), then back to plan/impl
- **Review the spec first / done for now** → stop. Provide the trigger phrase to resume later: "implement the `<name>` spec"

If `superpowers` is not installed, fall back to inline planning in the conversation — but flag that to the user, since the discipline skills (TDD, verification-before-completion) won't be enforced automatically.

## Iteration Rules

| Rule | Why |
|------|-----|
| Question floor by type: **6–8** for internal-tool / low-stakes CRUD, **10–15** otherwise (Phase 1 counts toward this) | Too few = slop spec; over-interviewing a trivial internal tool wastes the user's time |
| Min 2 questions per relevant category | One question = surface answer |
| Min 1 research loop for non-trivial projects* | Uncovered assumptions = bugs later |
| Always run completeness check | Easy to miss ops/security |
| Always summarize before writing spec | Catches misinterpretations |

*Non-trivial = any of: external integrations, >100 users expected, security/compliance constraints, real-time/async behavior, or tech unfamiliar to the team.

## Knowledge Gap Signals

| Signal | Response |
|--------|----------|
| "I think...", "Maybe..." | Probe deeper, offer research |
| "That sounds good" to your suggestion | Verify they understand implications |
| "Just simple X" | Challenge — define "simple" |
| Tech buzzwords without context | Ask what they think it does |
| "Whatever is standard" | There is no universal standard — explain options |
| Long pauses / very short answers | Simplify, they may be overwhelmed |

## AskUserQuestion Best Practices

**Bad:** "What database do you want?" (assumes domain knowledge)
**Good:** "What kind of data will you store, and how often will it be read vs. written?"

Each question takes **2-4 options** (tool spec maximum). Always include at least one uncertainty option:
- "I'm not sure — let's explore"
- "Research this for me"

For feature lists, use `multiSelect: true`.

## User Type Adjustments

- **Technical:** less education, more tradeoffs. Still probe ("You said Kubernetes — have you considered operational complexity?")
- **Non-technical:** use analogies, offer research often, don't dump tech options
- **In a hurry:** "If we have 10 min, let's focus on UX + data model" — note uncovered areas as risks

## Common Mistakes

- Writing spec after 3-5 questions → vague spec, rework
- Accepting first answer ("just basic login") → security holes discovered late
- Skipping conflict surfacing → impossible scope, missed deadlines
- Researching without returning with follow-up questions → user gets info dump, no closer to spec
- Treating completeness check as optional → ops/monitoring forgotten
- Not considering "don't build" as a valid outcome → custom tool ships when a saved Jira view or 30-line script would have done

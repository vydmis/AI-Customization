# Read a Jira ticket

Read-only entry point: ticket → context-aware brief that becomes the starting point for the rest of the work (the discovery-interview path if it's vague, `superpowers:writing-plans` if concrete, the Developer skill if it's a bug or a branch, direct implementation if scope is small).

**Core principle:** Don't act on a ticket until you've read it AND its linked context. Many tickets reference parent Epics or have decisions buried in comments that change the scope.

## When to Use

- User pastes a Jira key (`TSD-456`, `TBIS-123`) or URL
- User says "let's work on TSD-456", "what's TSD-456 about", "start TSD-456"
- Any flow that needs Jira ticket as the input

## When NOT to Use

- No Jira key in scope — use the discovery interview path of the Analytical skill (vague) or `superpowers:brainstorming` (open creative)
- You already have full ticket context from earlier in the conversation
- You need to WRITE to Jira (comments, transitions, estimates) — use Atlassian MCP directly with explicit user confirmation

## Phase 1: Identify the ticket

Parse the task input for:
1. **Jira key or URL** — pattern: uppercase letters + hyphen + digits, or a `*.atlassian.net/browse/KEY` URL
2. **Additional user context** — everything else the user typed (standup notes, customer asks, constraints). Treat as high-priority supplement to the ticket.

If no key found, check current git branch name. If still nothing, ask.

## Phase 2: Fetch the ticket + related context

Use the Atlassian MCP. The tool names below (`Atlassian:…`) are **illustrative** — resolve the actual `mcp__…` tool name at runtime from what's registered.

1. **Get the cloudId once** via `getAccessibleAtlassianResources` (or pass the site hostname, e.g. `your-org.atlassian.net`, directly as cloudId). Cache it for the session.
2. **Fetch the main ticket first** — `getJiraIssue` with fields: summary, description, status, priority, issuetype, components, labels, fixVersions, sprint, assignee. You need its issuetype + links before you know what else to fetch.
3. **Then batch the rest in a single parallel call** — parent Epic, linked issues, sub-tasks, and comments all at once (they don't depend on each other):
   - **Comments** — read chronologically (decisions and scope changes often live here).
   - **Linked issues** — blocks / is-blocked-by / relates-to. **Field-limit to key + summary + status only** — don't pull full issues.
   - **Parent Epic** (if this is Story/Task/Sub-task) — fetch for the broader goal; key + summary + status is usually enough.
   - **Sub-tasks** (if this is Epic/Story) — `searchJiraIssuesUsingJql` with `parent = KEY`, selecting only key + summary + status.

### Failure modes

| Symptom | Handling |
|---------|----------|
| **404** on the main ticket | Re-validate the key (typo? wrong project prefix?) or ask the user for the correct key. |
| **403 / permission denied** | Tell the user they lack access to this ticket/project — you can't fetch it for them. |
| **Empty links / comments / sub-tasks** | Not a failure — proceed normally; just omit those sections from the brief. |
| Any other call fails | Surface it clearly and ask the user — don't proceed on partial context for the *main* ticket. |

## Phase 3: Codebase analysis (optional, ask first)

After presenting the raw ticket summary, ask:

> *"Do you want me to analyze the code that would be affected before we plan? Takes ~2 min and grounds the plan in real file paths."*

If **yes** — dispatch a background research agent in parallel with Phase 4 brief preparation:

```
Agent(
  description: "Code analysis for ticket KEY",
  subagent_type: "Explore",
  run_in_background: true,
  prompt: "Find code related to <ticket summary + key terms>. Look for: entry points, similar existing features, relevant modules, data model, tests, integration points. Report file paths + one-line summaries. Under 400 words."
)
```

Fold findings into the Phase 4 brief when they return. Don't block Phase 4 waiting — present what you have, append code findings when ready.

If **no** — skip to Phase 4.

## Phase 4: Present the brief

Structured output, ~half a screen:

```markdown
## TSD-456 — <summary>

**Type:** Story | **Priority:** Medium | **Status:** To Do | **Sprint:** Sprint 24

### What it asks for
<description, condensed to 3-5 bullets>

### Acceptance criteria
<extracted from description or AC custom field>

### User notes (from your prompt)
<additional context the user typed alongside the key>

### Related
- **Parent Epic:** TSD-450 — <summary> (In Progress)
- **Blocks:** TSD-457
- **Blocked by:** none

### Decisions from comments
<chronological highlights — scope changes, design decisions>

### Code touchpoints (if codebase analysis ran)
- `src/Foo/BarController.cs` — handles current request flow
- `Tests/FooTests.cs` — existing test patterns to follow
- `Repositories/BazRepository.cs` — relevant data layer (uses HttpClient per house rule)

### Suggested next step
Based on ticket shape, recommend ONE of:
- **Clear scope + AC defined** → `superpowers:writing-plans` → implementation
- **Vague or missing AC** → run the discovery interview path (Analytical skill) to nail down requirements first
- **Bug report with reproduction** → the Developer skill (TDD bugfix path)
- **Needs a branch first** → the Developer skill (create-a-branch path)
- **"Don't build" candidate** (e.g., existing tool would solve it) → flag explicitly
```

## Phase 5: Hand off — do NOT auto-start

Stop after the brief. The user picks the next path or asks follow-up questions. This path is the input, not the orchestrator.

If the user says "OK go", proceed to the suggested next step. If they redirect, follow them.

## Important rules

- **NEVER write to Jira from this path** — no comments, no transitions, no estimates, no label changes. Read-only.
- **NEVER skip linked-issue and comment fetch** — that's where context lives.
- **ALWAYS surface MCP failures** — partial context = wrong plan.
- **ALWAYS suggest a next step**, but never auto-execute it.

# Code review via Codex MCP (engine methodology)

This is the methodology the **Code Review (Triad)** Codex engine follows. It
orchestrates a PR review by gathering context (branches, diff, Jira ticket) and
delegating the actual code review to the Codex MCP server.

## Prerequisites

The user must have the Codex MCP server registered. The current install command
(model + reasoning level may change over time — check Codex docs for latest):

```
claude mcp add codex -s user -- codex -c model_reasoning_effort="high" mcp-server
```

The Codex MCP exposes two tools: `codex` (start a conversation) and `codex-reply`
(continue one). This methodology primarily uses `codex`.

## Step 0: Pre-flight — confirm Codex is available

**Before any git or Jira work**, confirm the `codex` MCP tool is actually
present (a `mcp__…codex…` tool is registered). If it is **absent**, do not
attempt a Codex review — tell the user and suggest the built-in `/code-review`
as the fallback. This check is cheap and avoids gathering a diff you can't use.

## Workflow Overview

1. **Determine branches** — figure out what to compare
2. **Generate diff** — produce the unified diff between branches
3. **Extract Jira context** (optional) — pull acceptance criteria from Jira if branch name contains a ticket key
4. **Send to Codex MCP** — call the `codex` tool with a structured review prompt and the diff
5. **Present results** — format Codex's findings for the user

## Step 1: Determine Branches

When the user asks for a PR review, determine the source and target branches.

**If the user specifies branches explicitly** (e.g., "review feature/TSD-123 against develop"):
- Use exactly what they provide.

**If the user says "review this PR" or similar without specifying branches**:
- The current checked-out branch is the **source** (PR branch).
- Detect the target branch by trying in order:
  1. Run `gh pr view --json baseRefName -q .baseRefName` (if `gh` CLI is available) to get the actual PR base branch.
  2. Run `az repos pr list --source-branch <current> --query "[0].targetRefName" -o tsv` (if Azure DevOps).
  3. Fall back to common defaults: check if `develop` exists locally or as remote, then `main`, then `master`.
- Confirm the detected branches with the user before proceeding: "I'll review **feature/TSD-123** against **develop**. Proceed?"

**If the user provides a PR number** (e.g., "review PR #42"):
- Use `gh pr view 42 --json headRefName,baseRefName` to get both branches.
- Or `az repos pr show --id 42` for Azure DevOps.

Store the result as `SOURCE_BRANCH` and `TARGET_BRANCH`.

## Step 2: Generate the Diff

Produce a clean diff of only the PR changes. The logic (shell-agnostic):

1. **Fetch latest:** `git fetch origin $TARGET_BRANCH $SOURCE_BRANCH` — ignore errors if branches aren't on origin yet.
2. **Find the merge base:** try `git merge-base origin/$TARGET_BRANCH origin/$SOURCE_BRANCH`. If that fails (e.g., not pushed), retry with local refs: `git merge-base $TARGET_BRANCH $SOURCE_BRANCH`.
3. **Diff stats and full diff** against the merge base — try `origin/$SOURCE_BRANCH` first, fall back to local `$SOURCE_BRANCH`:
   - `git diff --stat $MERGE_BASE...origin/$SOURCE_BRANCH`
   - `git diff --unified=5 $MERGE_BASE...origin/$SOURCE_BRANCH`
4. **Changed file list:** `git diff --name-status $MERGE_BASE...origin/$SOURCE_BRANCH`

**Shell-specific fallback chaining** (gate the fallback on the command's exit
code, not on empty output — a diff can be legitimately empty):
- Bash: `cmd1 2>/dev/null || cmd2`
- PowerShell: `$out = cmd1 2>$null; if ($LASTEXITCODE -ne 0) { $out = cmd2 }`

Use the three-dot (`...`) syntax — this compares the merge base to the tip of the source branch, showing only what the PR introduces (not changes merged into target since branching).

**Keep the changed-line set.** Note which `+`/`-` lines (file + line numbers) the
diff actually touches — Step 5 uses this to gate findings.

**If the diff is very large** (more than ~50KB or ~200 changed files):
- Warn the user that a large diff may produce a less focused review.
- Offer to review specific files or directories instead.
- If proceeding with full diff, consider chunking: send the diff in logical groups (by directory or component) across multiple `codex` / `codex-reply` calls.

## Step 3: Extract Jira Context (Optional)

If the branch name contains a Jira ticket key pattern (e.g., `TSD-123`, `TBIS-456`, `TBI-789`), and the Atlassian MCP is available:

- Extract the ticket key from the branch name using the pattern: uppercase letters followed by a dash and digits.
- Call the Atlassian MCP `getJiraIssue` tool to fetch the ticket summary, description, and acceptance criteria.
- Include this context in the review prompt so Codex can verify the implementation matches requirements.

If Atlassian MCP is not available or the branch has no ticket reference, skip this step — it's purely additive.

## Step 4: Send to Codex MCP for Review

Call the **codex** MCP tool with the following prompt structure. The prompt must be a single string passed as the user message.

**Construct the prompt like this:**

```
You are acting as a code reviewer for a pull request.

## PR Context
- Repository: {repo_name}
- Source branch: {SOURCE_BRANCH}
- Target branch: {TARGET_BRANCH}
- Changed files: {count}
{jira_section_if_available}

## Review Guidelines
Focus on issues that impact:
1. **Correctness** — Logic errors, edge cases, off-by-one errors, null handling
2. **Security** — Injection risks, authentication gaps, secrets exposure, input validation
3. **Performance** — N+1 queries, unnecessary allocations, missing indexes, blocking calls
4. **Maintainability** — Dead code, unclear naming, missing abstractions, tight coupling
5. **Error handling** — Swallowed exceptions, missing error paths, unclear error messages
6. **Test coverage** — Missing tests for new logic, untested edge cases

Flag only **actionable issues introduced by this PR**. Do not flag pre-existing issues or style preferences unless they create real risk.

For each issue found:
- State the severity: P0 (must fix before merge), P1 (should fix), P2 (consider fixing)
- Cite the affected file and line range
- Give a short, direct explanation of the problem
- Suggest a concrete fix when possible

If the PR looks good, say so — don't invent issues.

{jira_requirements_section}

## Changed Files
{file_list}

## Diff
{unified_diff}
```

**The `{jira_section_if_available}` block** (only if Jira context was retrieved):
```
- Jira ticket: {TICKET_KEY}
- Summary: {ticket_summary}
```

**The `{jira_requirements_section}` block** (only if Jira context was retrieved):
```
## Requirements Verification
The Jira ticket describes the following requirements:
{ticket_description_and_acceptance_criteria}

After reviewing the code, also verify whether the implementation satisfies these requirements.
Note any requirements that appear unaddressed.
```

**Important considerations when calling the codex tool:**
- The Codex MCP `codex` tool accepts a prompt string. Pass the entire constructed prompt above.
- The tool will return a `threadId` in `structuredContent` — **save it**. All follow-ups (see below) reuse this `threadId` via `codex-reply` instead of starting a fresh conversation.
- If the diff is too large for a single call (Codex returns truncation warnings or errors), split into multiple calls grouped by directory or component, using `codex-reply` with the same `threadId` for continuity.

## Step 5: Present Results

**Line-citation gate (apply before presenting):** drop or downgrade any finding
whose cited line is **not in the changed-line set** from Step 2 — it's likely a
pre-existing issue, not introduced by this PR. Before any finding drives
REQUEST_CHANGES, confirm each **P0 maps to an actual `+` (added/modified) line**
in the diff; if it cites only context or removed lines, downgrade it and note
"outside changed lines".

Take Codex's response and present it to the user in a clean format:

**Format the output as:**

```
## PR Review: {SOURCE_BRANCH} → {TARGET_BRANCH}

### Summary
{Codex's overall assessment — one paragraph}

### Issues Found

#### P0 — Must Fix
- **[file:lines]** — {description}
  Fix: {suggestion}

#### P1 — Should Fix
- **[file:lines]** — {description}
  Fix: {suggestion}

#### P2 — Consider
- **[file:lines]** — {description}

### Requirements Coverage (if Jira context was available)
{Which requirements are met, which may be missing}

### Verdict
{APPROVE / REQUEST_CHANGES / COMMENT — based on whether P0 issues exist}

---
*Reviewed via Codex MCP*
```

If no issues were found, keep it brief: confirm the PR looks good and note what was checked.

## Follow-up Interactions

After presenting the review, the user may ask follow-up questions. **Reuse the
saved `threadId` with `codex-reply`** for all of these — only start a fresh
`codex` conversation (and re-diff) when the **HEAD SHA has changed** since the
last review:
- "Explain the P0 issue in more detail" → `codex-reply` with the saved `threadId`.
- "Review just the test files" → `codex-reply` with the saved `threadId`, scoping to those files (no re-diff if HEAD is unchanged).
- "What about performance specifically?" → `codex-reply` for a deeper performance-focused pass.
- "Update the review after I push fixes" → HEAD SHA changed, so re-run from Step 2 with the updated diff (a new `codex` conversation is warranted here).

## Error Handling

- **Codex MCP not available**: caught by Step 0 — tell the user to configure it with the command in Prerequisites, or use the built-in `/code-review`. Do not attempt a Codex review without Codex.
- **No git repository**: Inform the user this methodology requires a git repo with the PR branches available.
- **Branch not found**: Ask the user to specify branches manually or run `git fetch --all` first.
- **Codex timeout or error**: Retry once. If it fails again, suggest the user try with a smaller diff scope.

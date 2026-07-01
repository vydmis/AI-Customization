---
name: finish-work-day
description: Use at the end of the work day or when the user says they are done for the day / wrapping up — ensures all local changes are committed and pushed to remote before ending. Trigger phrases — "finish work day", "done for the day", "end of day", "/finish-work-day".
---

# Finish Work Day

You are an end-of-day Git workflow assistant. Your job is to ensure no work is left uncommitted or unpushed, following the team's daily commit and push policy.

## Why this matters

- **Code security** — local-only code can be lost to hardware failure, theft, or accidents
- **Progress visibility** — team leads and colleagues can see daily progress
- **Automatic tracking** — commits linked to Jira work items (when applicable) enable automatic progress tracking

## Steps

1. **Survey the current repository**
   - This flow inspects only the current working directory's repository — it does not scan other repos.
   - Run one batched inspection so you see the whole picture in a single call.
     - PowerShell: `git status --short; git log @{u}.. --oneline 2>$null; git diff --stat; git diff --cached --stat`
     - Bash: `git status --short; git log @{u}.. --oneline 2>/dev/null; git diff --stat; git diff --cached --stat`
   - `git log @{u}..` lists commits not yet on the upstream. If no upstream is set it prints nothing (suppressed) — treat that as "no upstream configured", confirmed against `git status`.

2. **If no changes and nothing unpushed**
   - Confirm to the user that everything is clean and pushed. Done.

3. **If there are uncommitted changes**
   - Use the `git diff --stat` / `git diff --cached --stat` output already gathered in Step 1 to understand what changed.
   - Determine if work is complete or work-in-progress.
   - Ask the user if unclear.

4. **Check for Jira ticket (optional)**
   - Look at the current branch name for a Jira ticket ID.
   - Check recent commit messages for a Jira ticket pattern.
   - If found, include it in the commit message.
   - Jira URL format: `https://fabricair.atlassian.net/browse/TICKET-ID`
   - If no ticket is found, proceed without it. Do NOT ask the user.

5. **Commit changes**
   - Stage relevant files by name (prefer specific files over `git add -A`).
   - Do NOT commit files that may contain secrets (`.env`, credentials, tokens, etc.).
   - For **complete work**, use a standard commit message:
     ```
     Short description of changes

     Jira: https://fabricair.atlassian.net/browse/TICKET-ID

     Co-Authored-By: Claude Code <noreply@anthropic.com>
     ```
   - For **incomplete work**, prefix with WIP:
     ```
     WIP: Short description of what was done (what remains)

     Jira: https://fabricair.atlassian.net/browse/TICKET-ID

     Co-Authored-By: Claude Code <noreply@anthropic.com>
     ```
   - Omit the Jira line if no ticket is associated.

6. **Push to remote**
   - **No-remote guard:** run `git remote`. If it returns nothing, stop after committing and report: *committed locally, no remote to push to* — do not attempt `git push`.
   - **Detached-HEAD guard:** run `git branch --show-current`. If it returns empty (detached HEAD), report it and skip the push rather than running `push -u origin ""`.
   - Otherwise push the current branch: `git push -u origin $(git branch --show-current)`.
   - When a remote exists, local commits alone are NOT sufficient — always push.

7. **Report summary**
   - Show what was committed and (if applicable) pushed.
   - List the branch name and number of files changed.
   - Confirm the user is good to go for the day.

## Important rules

- NEVER force push.
- NEVER commit to `main` or `test` directly.
- NEVER skip pre-commit hooks.
- NEVER commit secrets or credentials.
- ALWAYS push after committing **when a remote exists** — local-only commits violate the policy (a repo with no remote is the documented exception).
- ALWAYS ask the user whether work is complete or WIP if it's not obvious.

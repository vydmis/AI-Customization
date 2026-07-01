# Create a branch

Create branches that follow the team's version control policy.

## Step 1: Branch Naming Policy

Use the inline policy below. (The authoritative source lives at `FabricAir/dev_policies/policies/version-control.md`; the rules below are kept in sync periodically.)

### Fallback Naming Convention

**Branch prefixes:**

| Prefix | Purpose | Example |
|---|---|---|
| `feature/{name}` | New feature development | `feature/user-authentication` |
| `bugfix/{name}` | Bug fixes | `bugfix/login-validation-error` |
| `refactor/{name}` | Code refactoring / technical improvements | `refactor/database-connection-pooling` |
| `release/{date}` | Desktop application releases | `release/2025-02-05` |
| `explore/{name}` | Experiments, research, proof of concepts | `explore/graphql-integration` |

**Naming rules:**
- Lowercase letters only — no uppercase, ever
- Hyphens between words — no underscores, no spaces
- Descriptive but concise — the name should explain the purpose at a glance
- Include Jira ticket ID when applicable — e.g., `feature/tsd-123-user-login`

---

## Step 2: Gather Context

Collect three pieces of information: branch type, description, and Jira ticket ID. Use every source available before asking the user.

**From conversation context (preferred):**
If this path is running after the Analytical skill's read-a-Jira-ticket path or a planning session, all three may already be known:
- **Jira ticket ID**: From the recently-read ticket (e.g., `TSD-456`)
- **Branch type**: Infer from the issue type — Story → `feature`, Bug → `bugfix`, Task → check if it's refactoring → `refactor`, otherwise `feature`
- **Description**: Derive from the ticket summary or the plan — condense to 2-4 hyphenated words

**From the task input:**
Parse for branch type, description, and Jira ticket ID in any order. The ticket ID pattern is uppercase letters + hyphen + digits.

**From the user:**
If any piece is missing after checking context and arguments, ask — but ask for everything missing in a single question, not one at a time.

---

## Step 3: Determine Source Branch

Run `git branch -a` to see what's available. **Keep this branch list** — Step 4.5 uses it for the collision check.

**Default logic:**
- `test` is the recommended default — it contains the latest integrated code
- `main` for stable baseline work
- QA-related fixes may branch from `test`
- Hotfixes may branch from a release branch

If the source isn't obvious from context, suggest `test` and ask the user to confirm.

---

## Step 4: Build the Branch Name

Compose the name following the policy:

- **With Jira ticket**: `{type}/{ticket-id}-{short-description}`
  Example: `feature/tsd-456-pdf-export`
- **Without Jira ticket**: `{type}/{short-description}`
  Example: `bugfix/cart-total-calculation`
- **For releases**: `release/{date}`
  Example: `release/2025-02-05`

Everything lowercase, hyphens between words, ticket ID lowercase too.

---

## Step 4.5: Pre-flight checks, then confirm the name

Before running `git checkout -b`, run these checks:

1. **Collision check (proactive):** look for the composed name in the `git branch -a` output from Step 3. If it already exists (locally or on remote), tell the user *now* and ask how to proceed — switch to existing, delete and recreate, or pick a different name. Don't wait for `checkout -b` to fail.
2. **Clean-tree / detached-HEAD pre-check:** run `git status --porcelain` (and `git branch --show-current`). If there are uncommitted changes, warn the user they'll carry into the new branch (offer to stash/commit first). If HEAD is detached, surface that before branching.

Then present the composed branch name and wait for confirmation.

## Step 5: Create and Switch to the Branch

**No-remote guard:** run `git remote`. 
- **If a remote exists:**
  ```bash
  git fetch origin
  git checkout -b {branch-name} origin/{source-branch}
  ```
- **If no remote:** branch from the local source and note it to the user (no `git fetch origin`):
  ```bash
  git checkout -b {branch-name} {source-branch}
  ```

Verify with `git branch --show-current` and report the result.

---

## Step 6: Report and Suggest Next Steps

Confirm the branch was created. Example:

> *"Branch `feature/tsd-456-pdf-export` created from `test`. You're ready to go."*

---

## Issue Type to Branch Type Mapping

When a Jira issue type is available, use this mapping to suggest the branch prefix:

| Jira Issue Type | Branch Prefix | Rationale |
|---|---|---|
| Story | `feature/` | New functionality |
| Bug | `bugfix/` | Fixing broken behavior |
| Task (refactoring) | `refactor/` | If description indicates tech improvement |
| Task (other) | `feature/` | Default for general tasks |
| Sub-task | Inherit from parent | Match the parent issue's type |
| Spike / Research | `explore/` | Investigation, POC |

---

## Important Rules

- **NEVER create branches with uppercase letters, underscores, or spaces.**
- **NEVER branch without a proper prefix from the policy.**
- **ALWAYS fetch latest from remote before branching — when a remote exists.**
- **ALWAYS confirm the branch name with the user before creating.**
- **ALWAYS check if the branch already exists (proactively, from the branch list) before attempting to create it.**

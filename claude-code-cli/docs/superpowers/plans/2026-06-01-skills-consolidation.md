# Skills Consolidation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the 10 flat developer skills with 4 lifecycle skills (Analytical, Developer, Code review, Finish work day), folding in the 2026-06-01 audit optimizations during the rewrite.

**Architecture:** Each new skill is a router — a thin `SKILL.md` (overview + menu + frontmatter whose `description` unions all merged children's triggers) plus `references/*.md` carrying the migrated, optimized content. Subagent prompt files stay separate. Internal routing is menu-driven. Sequence (1→2→3, then Finish work day) is documented in USING.md, not enforced.

**Tech Stack:** Markdown skills (Claude Code skill format), git, PowerShell/git-bash on Windows. "Tests" are subagent application/recognition scenarios (per superpowers:writing-skills) — there is no code test runner.

**Spec:** `docs/specs/2026-06-01-skills-consolidation-design.md`

**Working locations:** repo `C:\Users\vbr\source\repos\claude-code-cli\skills\` (source of truth, branch `feature/skills-for-developers`); mirror `C:\Users\vbr\.claude\skills\` (what Claude Code loads). Edit repo first, sync to mirror, commit/push repo.

**Migration content rule:** "Migrate file X" means copy the existing file's body verbatim into the new path, then apply ONLY the explicitly-listed optimization edits and the frontmatter change. Do not rewrite unaffected prose. The existing files are the source of truth for bulk content; this plan enumerates the deltas.

---

## Task 1: Build skill 4 — Finish work day (warm-up, smallest)

**Files:**
- Create: `skills/finish-work-day/SKILL.md` (from `skills/end-of-day/SKILL.md`)

- [ ] **Step 1: Create the directory and migrate the body**

Copy `skills/end-of-day/SKILL.md` body into `skills/finish-work-day/SKILL.md`. Set frontmatter:
```yaml
---
name: finish-work-day
description: Use at the end of the work day or when the user says they are done for the day / wrapping up — ensures all local changes are committed and pushed to remote before ending. Trigger phrases — "finish work day", "done for the day", "end of day", "/finish-work-day".
---
```
Keep the display heading `# Finish Work Day`.

- [ ] **Step 2: Apply optimization edits (audit findings)**

Apply these four concrete changes to the migrated body:
1. **No-remote guard** before any push: add a step "Run `git remote`. If it returns nothing, stop after committing and report: *committed locally, no remote to push to* — do not attempt `git push`."
2. **Detached-HEAD guard:** before `push -u origin <branch>`, add "Run `git branch --show-current`; if empty (detached HEAD), report and skip the push rather than running `push -u origin ""`."
3. **Batch the git inspection:** replace the separate `git status` / `git diff` / `git diff --cached` / unpushed-log steps with one chained call: `git status --short; git log @{u}.. --oneline 2>$null; git diff --stat; git diff --cached --stat`.
4. **Resolve the "survey all repositories" claim:** rename Step 1 to "Survey the current repository" and remove the multi-repo promise (the flow only inspects cwd).

- [ ] **Step 3: Test — recognition + application scenario**

Dispatch a subagent (general-purpose): give it the new SKILL.md and the prompt *"I'm done for the day."* in a repo with (a) a remote and (b) no remote. Verify it: triggers on the phrase, commits, and for case (b) reports "no remote to push to" instead of erroring. Returns CLEAN or a list of gaps. Fix gaps inline.

- [ ] **Step 4: Commit**

```bash
git add skills/finish-work-day/
git commit -m "Add finish-work-day skill (migrated + hardened from end-of-day)"
```

---

## Task 2: Build skill 3 — Code review (`code-review-triad`)

**Files:**
- Create: `skills/code-review-triad/SKILL.md` (from `skills/triad-review/SKILL.md`)
- Create: `skills/code-review-triad/references/codex-review.md` (from `skills/review-codex/SKILL.md`)

- [ ] **Step 1: Migrate triad-review verbatim**

Copy `skills/triad-review/SKILL.md` body into `skills/code-review-triad/SKILL.md` unchanged except frontmatter:
```yaml
---
name: code-review-triad
description: Use when a code change needs a lean three-engine review and you want diverse perspectives over deep single-model recall (release branch, security-sensitive change, or user asks for a "code review / triad / 3-agent / balanced / thorough review"). Dispatches three reviewers — Codex, superpowers requirements-and-quality, and security — in parallel, then synthesizes one report. Trigger phrases — "code review", "review my branch/PR/changes", "triad review", "/code-review-triad".
argument-hint: "[PR number | branch name | path]"
---
```
Keep display heading `# Code Review (Triad)`.

- [ ] **Step 2: Create the absorbed Codex-engine reference**

Copy `skills/review-codex/SKILL.md` body into `skills/code-review-triad/references/codex-review.md`. This is the methodology triad's Codex engine follows now that the standalone skill is gone. Apply review-codex's audit fixes:
1. **threadId reuse:** on follow-ups ("update after I push", "just test files"), use `codex-reply` with the saved `threadId`; only re-diff when HEAD SHA changed.
2. **Line-citation gate:** drop/downgrade any finding whose cited line isn't in the changed-line set; confirm each P0 maps to an actual `+` line before it drives REQUEST_CHANGES.
3. **Pre-flight Codex check:** Step 0 — confirm the `codex` MCP tool is present before any git/Jira work; if absent, suggest the built-in `/code-review` fallback.
4. **PowerShell fix:** gate the diff fallback on `$LASTEXITCODE -ne 0`, not `-not $out`.

- [ ] **Step 3: Repoint triad's Codex engine to the reference**

In `skills/code-review-triad/SKILL.md` Step 3, change the Codex agent prompt from "using the review-codex skill (invoke via the Skill tool)" to "following the Codex-review methodology in `references/codex-review.md` (read it first)". This removes the dependency on the deleted standalone skill.

- [ ] **Step 4: Test — application scenario + dependency check**

Dispatch a subagent: give it the new SKILL.md + the codex-review.md reference + the auth-hotfix diff scenario used in prior triad tests. Verify: (a) it still produces the correct Critical-profile, two-P0, REQUEST_CHANGES result; (b) the Codex engine now points at `references/codex-review.md` and NOT at a "review-codex skill"; (c) no dangling reference to a deleted skill remains. Returns CLEAN or gaps. Fix inline.

- [ ] **Step 5: Commit**

```bash
git add skills/code-review-triad/
git commit -m "Add code-review-triad skill (triad migrated; review-codex absorbed as Codex-engine reference)"
```

---

## Task 3: Build skill 1 — Analytical

**Files:**
- Create: `skills/analytical/SKILL.md` (new router)
- Create: `skills/analytical/references/jira-ticket.md` (from `skills/read-jira-ticket/SKILL.md`)
- Create: `skills/analytical/references/discovery-interview.md` (from `skills/discovery-interview/SKILL.md`)
- Create: `skills/analytical/references/category-questions.md` (copy from discovery-interview)
- Create: `skills/analytical/references/spec-template.md` (copy from discovery-interview)

- [ ] **Step 1: Write the router SKILL.md**

```markdown
---
name: analytical
description: Use at the start of a task to turn it into an implementable brief or spec — when given a Jira ticket key/URL to work from, OR a vague idea / feature request / problem without clear acceptance criteria. Trigger phrases — "analytical", "work on TSD-123", a Jira URL, "I want to build…", "/analytical".
argument-hint: "[Jira key | URL | idea]"
---

# Analytical

Turn an incoming task into something implementable. Two paths — pick one:

1. **Read a Jira ticket** — a ticket key or URL was given. Fetch the ticket +
   linked context + comments and return a structured brief. Follow
   `references/jira-ticket.md`.
2. **Discovery interview** — a vague idea or feature with no clear acceptance
   criteria. Run a structured interview to produce a spec. Follow
   `references/discovery-interview.md` (uses `references/category-questions.md`
   and `references/spec-template.md`).

Present these two options and let the user pick (pre-select the obvious one from
context — a Jira key → option 1, a free-form idea → option 2 — but confirm).

**Output artifact:** a brief (path 1) or a spec file (path 2), handed to the
Developer skill.
```

- [ ] **Step 2: Migrate the jira-ticket reference + optimizations**

Copy `skills/read-jira-ticket/SKILL.md` body into `references/jira-ticket.md` (drop its YAML frontmatter — reference files don't need it; keep a `# Read a Jira ticket` heading). Apply audit fixes:
1. **Batch fetch:** "Fetch the main ticket first; then issue parent, linked-issue, sub-task, and comment calls in a single parallel batch."
2. **Field-limit neighbors:** related/linked/sub-task fetches request only key + summary + status (JQL/field-limited), not full `getJiraIssue`.
3. **Failure-mode table:** 404 → re-validate key/ask; 403 → tell user they lack access; empty links/comments → proceed normally (not a failure).
4. **cloudId discovery:** name the `getAccessibleAtlassianResources` call for obtaining cloudId once.
5. Note MCP tool names (`Atlassian:…`) are illustrative — resolve the actual `mcp__…` name at runtime.

- [ ] **Step 3: Migrate the discovery-interview reference + optimizations**

Copy `skills/discovery-interview/SKILL.md` body into `references/discovery-interview.md` (drop frontmatter; keep `# Discovery interview` heading). Copy `category-questions.md` and `spec-template.md` verbatim. Apply audit fixes:
1. **Phase 1.5 collect step:** add an explicit "collect/await the background research result before the Phase 2 data/tech question" instruction (the parallelism is otherwise aspirational).
2. **Single constraints scan:** fold the CLAUDE.md / MEMORY.md / AGENTS.md scan into Phase 1.5's research prompt; make Phase 5 *verify* constraints were surfaced rather than re-scan.
3. **Delta conflict scan:** Phase 4 scans only checks whose inputs now both exist; emit the verbose "clean" verdict once at Phase 2 close, not every round.
4. **Question floor by type:** 6–8 questions for internal-tool/low-stakes, 10–15 otherwise.
5. Make the spec output dir a resolved variable (prefer existing `docs/specs/` or `specs/` before the superpowers `thoughts/` default).

- [ ] **Step 4: Test — both paths recognize + apply**

Dispatch a subagent: give it the analytical SKILL.md + both references. Probe with (a) "work on TSD-456" → must route to jira-ticket path and batch the fetch; (b) "I want to add a CSV export feature, not sure of the details" → must route to discovery-interview. Verify the menu/routing, the trigger union in frontmatter covers both, and the optimizations are present. Returns CLEAN or gaps. Fix inline.

- [ ] **Step 5: Commit**

```bash
git add skills/analytical/
git commit -m "Add analytical skill (read-jira-ticket + discovery-interview, optimized)"
```

---

## Task 4: Build skill 2 — Developer

**Files:**
- Create: `skills/developer/SKILL.md` (new router)
- Create: `skills/developer/references/create-branch.md` (from `skills/create-branch/SKILL.md`)
- Create: `skills/developer/references/tdd-bugfix.md` (from `skills/tdd-bugfix/SKILL.md`)
- Create: `skills/developer/references/verify-test-prompt.md` (copy from tdd-bugfix)
- Create: `skills/developer/references/audit-root-cause-prompt.md` (copy from tdd-bugfix)
- Create: `skills/developer/references/parallel-refactor.md` (from `skills/parallel-refactor/SKILL.md`)
- Create: `skills/developer/references/<parallel-refactor's existing reference + scenario files>` (copy each)

- [ ] **Step 1: Write the router SKILL.md**

```markdown
---
name: developer
description: Use to set up and make a code change — creating a branch, fixing a reported bug test-first, or running a multi-layer refactor. Trigger phrases — "create a branch / start working on", "fix this bug / resolve PROJ-123 / this is broken", "parallel refactor / large multi-layer change", "/developer".
argument-hint: "[branch | bug | refactor]"
---

# Developer

Set up and make the change. Pick a path:

1. **Create a branch** — name a branch per team policy. Follow
   `references/create-branch.md`.
2. **Fix a bug (TDD, verification-gated)** — a reported bug with a repro. Follow
   `references/tdd-bugfix.md` (uses `references/verify-test-prompt.md` and
   `references/audit-root-cause-prompt.md`).
3. **Parallel refactor** — a refactor spanning 3+ independent layers. Follow
   `references/parallel-refactor.md` and its reference files.

Present these options and let the user pick (pre-select from context, confirm).
Branch creation usually precedes the other two.

**Output artifact:** committed code on a branch, ready for Code review.
```

- [ ] **Step 2: Migrate create-branch + optimizations**

Copy `skills/create-branch/SKILL.md` body → `references/create-branch.md` (drop frontmatter; `# Create a branch` heading). Apply fixes:
1. **No-remote guard:** check `git remote`; if none, branch from local source and note it (don't `git fetch origin`).
2. **Clean-tree / detached-HEAD pre-check:** `git status --porcelain` and warn before `checkout -b`.
3. **Pre-creation collision check:** detect an existing branch name from the already-listed branches before `checkout -b`, not reactively.
4. Drop the dead `gh` policy-fetch suggestion (gh not installed).

- [ ] **Step 3: Migrate tdd-bugfix + prompt files + optimizations**

Copy `skills/tdd-bugfix/SKILL.md` body → `references/tdd-bugfix.md` (drop frontmatter; `# Fix a bug (TDD)` heading). Copy `verify-test-prompt.md` and `audit-root-cause-prompt.md` verbatim. Apply fixes:
1. **Pin dispatch tool:** state once that subagents are dispatched via the `Agent` tool (`subagent_type: general-purpose`) and reference that from the gate steps.
2. **Cost-tiered path:** for low-surface fixes, allow a single combined verify+audit dispatch; on auditor re-runs, re-send the diff only (not full materials).
3. **Global fix budget:** state one global fix-attempt cap and that audit-reject re-fixes count against it.
4. **Suite scoping:** "narrow suite during iteration; full affected-package suite once before the audit."
5. **Dedup:** collapse the duplicated Red-flags / Common-mistakes / Quick-reference content; let the prompt files own the rejection-category detail.
6. **Working notes:** keep in todos by default (files only on request); never commit them.

- [ ] **Step 4: Migrate parallel-refactor + its files + optimizations**

Copy `skills/parallel-refactor/SKILL.md` body → `references/parallel-refactor.md` (drop frontmatter; `# Parallel refactor` heading). Copy each of parallel-refactor's existing reference/scenario files into `references/`. Apply fixes:
1. **Concurrency cap:** "≤4–5 concurrent worktree agents; batch the rest; note that beyond the cap the fan-out stops being truly parallel."
2. **Inline small contracts:** for short contracts, embed in the prompt and skip the file-read round-trip; reserve file-read for large contracts.
3. **Worktree cleanup:** add a Phase 9 step — `git worktree remove` per partition, delete merged partition branches, note scratch dir; add a Windows path-length/lock caveat.
4. **Scoped iter tests:** iterate on affected partition suites; full suite once at the end.
5. **Parameterize `<base>`:** no literal `main` anywhere — use `<base>`.

- [ ] **Step 5: Test — three paths recognize + apply**

Dispatch a subagent: give it the developer SKILL.md + the three references (tdd-bugfix + its prompt files, create-branch, parallel-refactor head). Probe with (a) "start working on TSD-99" → create-branch; (b) "the PDF export returns empty, fix it" → tdd-bugfix; (c) "rename this API across backend + frontend + docs" → parallel-refactor. Verify routing, trigger-union frontmatter, internal cross-references resolve (prompt files, parallel-refactor reference files), and the optimizations are present. Returns CLEAN or gaps. Fix inline.

- [ ] **Step 6: Commit**

```bash
git add skills/developer/
git commit -m "Add developer skill (create-branch + tdd-bugfix + parallel-refactor, optimized)"
```

---

## Task 5: Delete the 10 old skill directories

**Files:**
- Delete: `skills/read-jira-ticket/`, `skills/discovery-interview/`, `skills/create-branch/`, `skills/tdd-bugfix/`, `skills/parallel-refactor/`, `skills/triad-review/`, `skills/multi-review/`, `skills/review-codex/`, `skills/commit-and-raise-pr-test/`, `skills/end-of-day/`

- [ ] **Step 1: Verify no surviving cross-references to old skills**

Grep the 4 new skill dirs for references to old skill names/paths:
```
Grep pattern: review-codex|multi-review|triad-review|read-jira-ticket|discovery-interview|create-branch|tdd-bugfix|parallel-refactor|commit-and-raise-pr|end-of-day
Path: skills/analytical skills/developer skills/code-review-triad skills/finish-work-day
```
Expected: only intra-reference mentions that are now self-contained (e.g. code-review-triad referencing its own `references/codex-review.md`). Any pointer to a soon-deleted skill path is a bug — fix it before deleting.

- [ ] **Step 2: Delete the 10 directories**

```bash
cd "C:/Users/vbr/source/repos/claude-code-cli"
git rm -r skills/read-jira-ticket skills/discovery-interview skills/create-branch skills/tdd-bugfix skills/parallel-refactor skills/triad-review skills/multi-review skills/review-codex skills/commit-and-raise-pr-test skills/end-of-day
```
Expected: `ls skills/` now shows only `analytical/`, `developer/`, `code-review-triad/`, `finish-work-day/`, `README.md`, `USING.md`.

- [ ] **Step 3: Commit**

```bash
git commit -m "Remove the 10 legacy skills (migrated into 4 lifecycle skills)"
```

---

## Task 6: Rewrite README.md and USING.md

**Files:**
- Modify: `skills/README.md` (inventory table)
- Modify: `skills/USING.md` (lifecycle, workflows, counts, review section)

- [ ] **Step 1: Rewrite the README inventory table**

Replace the 10-row "Skill inventory" table with:
```markdown
| Skill | Purpose | Stage |
|-------|---------|-------|
| `analytical` | Jira ticket → brief, or vague idea → spec (menu). | Entry |
| `developer` | Create branch / TDD bugfix / parallel refactor (menu). | Build |
| `code-review-triad` | Lean 3-engine review (Codex + quality + security), profiles, P0 verify. | Review |
| `finish-work-day` | EOD commit + push backstop. | Wrap-up |
```
Update any prose referencing the old skills or the old companion list.

- [ ] **Step 2: Rewrite USING.md**

1. Lifecycle diagram → 4 skills: `analytical` → `developer` → `code-review-triad`, with `finish-work-day` as the daily backstop.
2. Workflows: rewrite the 4 example workflows to invoke the new skills and their menus; handoff via brief/spec artifact.
3. "Choosing a review skill" section → replace with a short "Code review" note (triad only; deep recall via built-in `/code-review`); keep the triad profiles subsection.
4. Update every skill count (10/9 → 4) and the parallelism table to reference the new skill names.
5. Update the "Adding your own skill" and pitfalls sections that name old skills.

- [ ] **Step 3: Self-check the docs**

Grep README.md + USING.md for any old skill name (same pattern as Task 5 Step 1). Expected: none remain except an intentional mention of the built-in `/code-review`. Fix stragglers.

- [ ] **Step 4: Commit**

```bash
git add skills/README.md skills/USING.md
git commit -m "Rewrite README + USING for the 4-skill lifecycle"
```

---

## Task 7: Sync to ~/.claude/skills and push

**Files:**
- Mirror: `C:\Users\vbr\.claude\skills\`

- [ ] **Step 1: Replace the mirror**

Delete the 10 old skill dirs from `~/.claude/skills/` and copy the 4 new dirs + updated `README.md` + `USING.md` from the repo:
```powershell
$src = "C:\Users\vbr\source\repos\claude-code-cli\skills"
$dst = "C:\Users\vbr\.claude\skills"
Remove-Item "$dst\read-jira-ticket","$dst\discovery-interview","$dst\create-branch","$dst\tdd-bugfix","$dst\parallel-refactor","$dst\triad-review","$dst\multi-review","$dst\review-codex","$dst\commit-and-raise-pr-test","$dst\end-of-day" -Recurse -Force
Copy-Item "$src\analytical","$src\developer","$src\code-review-triad","$src\finish-work-day" -Destination $dst -Recurse -Force
Copy-Item "$src\README.md","$src\USING.md" -Destination $dst -Force
```

- [ ] **Step 2: Verify Claude Code sees exactly the 4 skills**

Confirm the next skills list shows `analytical`, `developer`, `code-review-triad`, `finish-work-day` and none of the 10 old ones. (The list refreshes from `~/.claude/skills/`.)

- [ ] **Step 3: Push**

```bash
cd "C:/Users/vbr/source/repos/claude-code-cli"
git push origin feature/skills-for-developers
```
Expected: all task commits land on the remote branch.

---

## Notes for the executor

- **Per-skill test gate:** every build task ends with a subagent application/recognition test (the writing-skills methodology). Treat a non-CLEAN result as a failing test — fix before committing that task.
- **Trigger-union is load-bearing:** each new `description` must fire on every situation its merged children did, or auto-invocation silently degrades. The tests probe this explicitly.
- **Order:** Tasks 1–4 (build) are independent and can be done in any order or in parallel worktrees; Task 5 (delete) must come after all four build tasks pass; Tasks 6–7 after 5.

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

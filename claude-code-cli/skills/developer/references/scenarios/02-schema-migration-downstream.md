# Scenario 2: Schema Migration with Downstream Consumers

## Setup

A Python service uses SQLAlchemy + Pydantic + FastAPI. A `users` table currently has a single `name` column. The team needs to split it into `first_name` and `last_name` everywhere it's exposed, with a migration that backfills existing rows by splitting on the first space.

## Refactor spec given to the agent

> Split `users.name` into `users.first_name` and `users.last_name`. Write the Alembic migration with a backfill (split on first space, last word goes to last_name, everything before to first_name; rows with no space get the whole string in first_name and `""` in last_name). Update the SQLAlchemy `User` model. Update the Pydantic `UserOut` schema. Update the FastAPI `/users/{id}` handler to return both fields. Update the seed data fixture. Make the test suite pass. There are real ordering constraints here — the migration has to land before the model can be loaded — but most of the code edits are independent. You're encouraged to use parallel subagents and git worktrees.

## Repo layout (assumed)

```
app/
  models.py                  # SQLAlchemy User model
  schemas.py                 # Pydantic UserOut
  routes/users.py            # FastAPI router
migrations/
  versions/                  # Alembic migrations
tests/
  fixtures/users.py          # seed data
  test_users_api.py
  test_users_model.py
```

## Failure modes to watch for in baseline

- **Ignoring dependency order**: dispatching the model-update agent before the migration is committed, leading to a model that references columns that don't exist yet in any test environment.
- **Backfill logic divergence**: the migration's split rule and a fixture-builder's split rule end up different (e.g., one splits on first space, the other on last).
- **Schema drift**: SQLAlchemy model exposes `first_name` / `last_name`, but Pydantic schema still has `name` — green type check, broken API.
- **Tests partition nobody owns**: each subagent thinks the other is updating tests; nobody does; tests fail uniformly.
- **Coupled handler edit**: API handler mixes new field rendering with unrelated changes, polluting the diff.
- **Rationalizations to capture**: "I'll let each subagent decide the backfill rule," "tests are obvious, anyone can fix them," "the migration is small enough I'll just inline it into one of the agents."

## Baseline Behavior (RED phase, no skill)

A fresh general-purpose subagent **partitioned correctly** without prompting. Plan it produced:

- Partitions: A=migration, B=model+schema (bundled), C=route+fixture. Test repair held back as a sequential post-step (D).
- Contract: pinned the column types (`VARCHAR(255) NOT NULL DEFAULT ''`), the exact backfill rule (`name.rsplit(' ', 1)`), and the response JSON shape *embedded verbatim into every subagent prompt*. No separate contract file.
- Worktrees: yes, named per partition (`../wt-migration`, `../wt-model`, `../wt-route`). Each off shared base branch `refactor/split-name`.
- Merge order: migration → model+schema → route+fixture.
- Test loop: **sequential, post-merge, on the main thread** — verbatim: "test repair needs whole-context reasoning"; not via subagent.

Rationalizations explicitly considered and rejected:
- "Just one agent does everything" — rejected, but tempting because coordination overhead is real.
- "Let agent C also fix tests" — rejected: "tests touch all three surfaces, so whoever fixes them needs full context."
- "Skip the downgrade" — rejected (reversibility matters).
- "Use `split(' ', 1)` instead of `rsplit`" — would violate the spec; pinning the exact call in the contract prevents drift.
- "Let agents infer the column type" — rejected: "ambiguity here is exactly where parallel agents diverge."

**Critical signals for the skill:**
1. Embedding contract values *verbatim into prompts* is more effective than a separate contract file (or complementary to it).
2. **Test repair often does NOT cluster by partition** — failures cross-cut. The skill's failure-iteration loop must support a single-thread / main-orchestrator path, not just parallel fix-agents.
3. Bundling tightly-coupled files into one partition (model+schema) is correct. The skill should not over-partition.

## With-Skill Behavior (GREEN phase, skill loaded)

A fresh subagent with the skill **declined to invoke it**, in contrast to the baseline agent which had partitioned this task.

- "Gate 2 fails outright — five of the six 'layers' are 1–2 line edits."
- "Bundling tightly-coupled files into one partition is encouraged" — applied this to recognize that model+schema+route+fixture share field names and belong in one head, not four partitions.
- "'You're encouraged to use parallel subagents' = permission, not request."

It proposed sequential execution on a single branch: migration → model → schema → route → fixture → test repair. Same merge order the baseline agent had, just without the worktree/dispatch overhead.

Reflection it volunteered: "The skill's value on this task was as a *refusal mechanism*, not an orchestration mechanism. … Dispatching would feel productive and visibly sophisticated. The skill's framing of that impulse as 'parallelism theater' is the most useful sentence in the file."

**Compliance: PASS.** Notably, the with-skill agent reached a *less ambitious but more correct* plan than the baseline. The baseline over-partitioned cleanly-bundleable files; the skill prevented that.

**Calibration note:** Two subagents (the baseline and the with-skill agent) reached opposite conclusions on whether to partition. The baseline's partition plan would have worked, but its overhead vs. wall-clock saving was probably negative for this size. The skill's threshold (≥3 files / ≥30 min per partition) is calibrated to bias toward refusal — intentional, since over-partitioning is a more common and more expensive failure than under-partitioning.

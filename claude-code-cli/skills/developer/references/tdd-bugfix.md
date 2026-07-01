# Fix a bug (TDD)

A bugfix is TDD with two extra gates: a **test-verification** subagent that confirms the failing test reproduces the *reported* bug (not a coincidence), and a **root-cause auditor** subagent that rejects symptom-only patches.

**Core principle:** *No bugfix without a failing test verified to fail for the right reason. No commit without the auditor accepting the diff as a root-cause fix.*

The gates exist because under pressure, agents tend to:
- Write tests that pass for the wrong reason (typo, wrong import, missing assertion)
- Wrap the failing call in try/catch and call it fixed
- Hardcode the value that broke instead of fixing the logic that produced it
- Add `if (specific_input) ...` for the reported case and miss the general bug
- Edit the test until it passes

This path makes those moves visible and rejectable.

---

## When to use

All three must hold:

1. **A bug report exists** — Jira ticket, GitHub issue, stack trace, error log, screenshot, user-reported reproduction. The bug has a specific reported behavior, not "feels slow" or "looks weird."
2. **The bug is reproducible** — you can construct an input/state where the buggy behavior occurs deterministically (or the report contains enough to construct one).
3. **You are about to write code to fix it** — not investigate, not estimate, not plan. Fix.

## When NOT to use

- **Greenfield features** — use `superpowers:test-driven-development` (no bug to reproduce).
- **Pure refactors** — no observable bug to write a test against.
- **Investigative spikes** — if you don't yet understand the cause, run `superpowers:systematic-debugging` first, then return here.
- **"Looks broken" with no reproduction** — push back; demand a reproduction before starting.
- **Trivial typo fixes** with a one-line diff and no risk surface — overhead exceeds value.

---

## The Iron Law

```
NO FIX WITHOUT A FAILING TEST VERIFIED FAILING FOR THE RIGHT REASON.
NO COMMIT WITHOUT THE ROOT-CAUSE AUDITOR ACCEPTING THE DIFF.
```

Wrote the fix first? Delete it. Start over from Step 2.
Skipped the verifier? Re-run Step 3 before any production change.
Auditor rejected? Loop back to Step 4 with their feedback. Do not argue around it.

**Violating the letter of the rules is violating the spirit of the rules.**

## Subagent dispatch (read once, applies to Steps 3 and 5)

Both gates dispatch a **fresh** subagent via the **`Agent` tool with `subagent_type: "general-purpose"`** (no shared context — the subagent reads only the prompt + materials you pass). The two prompt templates live next to this file:
- `verify-test-prompt.md` — the verifier (Step 3)
- `audit-root-cause-prompt.md` — the auditor (Step 5)

Both demand JSON output. Parse the verdict; never negotiate with the subagent or re-prompt it on the same materials — refine the materials and dispatch fresh. **Don't edit the prompt templates to make a gate more lenient.** The prompt files own the full rejection-category definitions.

**Cost-tiered shortcut:** for a **low-surface fix** (one file, ≲20 changed lines, no cross-module risk) you may combine the two gates into a *single* dispatch — one subagent that both confirms the test reproduces the bug AND audits the diff for root cause. On any auditor re-run, re-send **only** the updated diff + the prior reject reason, not the full materials.

## Working notes

Keep Step 1 bug context and the Step 4 fix-log **in TodoWrite todos by default** — only write `bug-context.md` / `fix-log.md` files if the user asks. **Never commit working notes.**

---

## Workflow

```dot
digraph tdd_bugfix {
    rankdir=TB;
    node [shape=box, fontname="Helvetica"];

    s1 [label="1. Read bug report\n(Jira / issue / trace)"];
    s2 [label="2. Write minimal\nfailing test"];
    run_test [label="Run the test", shape=ellipse];
    fails_right [label="Fails for the\nreported bug?", shape=diamond];
    s3 [label="3. Dispatch verify-test\nsubagent (fresh context)"];
    verifier [label="Verifier verdict?", shape=diamond];
    refine_test [label="Refine test\n(verifier feedback)"];

    s4 [label="4. Fix attempt\n(capture diff + reasoning)"];
    run_suite [label="Run failing test\n(+ full affected suite once\nbefore the audit)", shape=ellipse];
    passing [label="Test passing\n+ no regressions?", shape=diamond];

    s5 [label="5. Dispatch root-cause-auditor\nsubagent (fresh context)"];
    auditor [label="Auditor verdict?", shape=diamond];

    done [label="6a. COMMIT\n(record verifier+auditor verdicts\nin commit body)", shape=doublecircle];
    escape [label="6b. ESCAPE HATCH\nSurface to user with\ndiff + all feedback", shape=doublecircle, style=filled, fillcolor=lightyellow];

    cap_test [label="≥3 verifier rejects?", shape=diamond];
    cap_fix [label="≥5 fix attempts total\n(iters + audit re-fixes)?", shape=diamond];

    s1 -> s2 -> run_test -> fails_right;
    fails_right -> s2 [label="no — fix the test"];
    fails_right -> s3 [label="yes"];
    s3 -> verifier;
    verifier -> refine_test [label="reject"];
    refine_test -> cap_test;
    cap_test -> escape [label="yes"];
    cap_test -> run_test [label="no"];
    verifier -> s4 [label="accept"];

    s4 -> run_suite -> passing;
    passing -> cap_fix [label="no"];
    cap_fix -> escape [label="yes"];
    cap_fix -> s4 [label="no — iterate"];
    passing -> s5 [label="yes"];
    s5 -> auditor;
    auditor -> done [label="accept"];
    auditor -> cap_fix [label="reject"];
}
```

### Step 1 — Read the bug report

Capture verbatim (in todos — see Working notes):
- **Reported behavior** — what the user/system observed
- **Expected behavior** — what should have happened
- **Reproduction steps** — exact inputs, environment, sequence
- **Evidence** — stack trace, error message, screenshot URL, log excerpt
- **Source** — ticket key, issue URL, or person who reported it

If reproduction steps or expected behavior are missing, ask the user before proceeding. Do not guess your way to a test.

### Step 2 — Write a minimal failing test

Constraints:
- Test exercises the **smallest unit** that exhibits the bug (unit > integration > e2e where possible).
- Assertion targets the **exact reported behavior**, not a proxy. If the report says "throws `AuthError` when `roles` is `null`," the test asserts `AuthError` and `null roles` — not "throws something."
- Test fails when run against current `HEAD` of the buggy branch.

Run the test. Confirm it fails. Capture stdout + stderr verbatim.

### Step 3 — Verify the test (subagent gate)

Dispatch the verifier (see **Subagent dispatch** above) using `verify-test-prompt.md`. Pass:
- The bug report from Step 1
- The test code (file + lines)
- The verbatim failure output

The verifier returns JSON with `verdict: "accept" | "reject"`. On reject, refine the test using the verifier's `proposed_changes` and re-run Step 2 → Step 3.

**Cap:** 3 verifier rejections in a row → escape hatch (Step 6b).

### Step 4 — Fix loop with iteration capture

For each iteration:
1. Make the **smallest** change you believe addresses the root cause.
2. Run the failing test **plus the immediate module's tests** (narrow suite — keep iteration fast).
3. Append a one-paragraph entry to the fix-log (todos): iteration number, diff summary, hypothesis, result (pass/fail + which assertions).

If still failing → iterate. If passing → run the **full affected-package suite once** to confirm no regressions, then → Step 5.

**Global fix budget — one cap:** **5 fix attempts total.** A Step 4 iteration AND a re-fix after an auditor reject (Step 5 → Step 4) **both** count against this single budget. Exceed it → escape hatch. (The verifier's 3-reject cap in Step 3 is separate — it refines the *test*, not the fix.)

### Step 5 — Root-cause audit (subagent gate)

Dispatch the auditor (see **Subagent dispatch** above) using `audit-root-cause-prompt.md`. Pass:
- The bug report from Step 1
- The verified failing test
- The full diff of the proposed fix (`git diff` on the working tree)
- The fix-log from Step 4

The auditor returns JSON with `verdict` and `category` (the prompt file defines the reject categories — symptom-suppression, hardcoded-value, special-case, test-modification, incomplete-fix, scope-creep). On reject, loop back to Step 4 with the auditor's `what_to_fix_instead` — counts against the global fix budget.

### Step 6 — Commit or escape

**6a. Commit** — On audit accept, commit with the verifier verdict, auditor verdict, and bug source in the commit body. Test goes in the commit. The commit message references the bug report (ticket key / issue #).

**6b. Escape hatch** — Any cap exceeded → STOP making changes. Surface to the user a single message containing: the bug report, the current diff, the fix-log, all verifier + auditor rejection reasons, your hypothesis for why this is harder than it looks (root-cause uncertainty? hidden coupling? bug in a dependency? spec ambiguity?), and a specific question that would unblock you.

Do not silently exceed the cap. Do not "just one more try." Stop and surface.

---

## Red flags & common mistakes — STOP if you catch any of these

| Thought / move | Reality |
|---|---|
| "The test just needs a tiny tweak to pass after the fix" | If the test changes shape after the fix, it didn't reproduce the bug. Re-do Step 2. |
| "Wrapping in try/catch fixes it" | Symptom suppression — auditor rejects it. |
| "The reported input is unusual; just guard for it" | Special-case patch — auditor rejects it. |
| "Mocking the dependency makes the test pass" | Test now proves nothing about the real bug. |
| "Verifier/auditor is too strict / doesn't get the context" | The prompt is the discipline. Refine the test / improve the fix-log, not the prompt. |
| Reproducing the SHAPE not the SPECIFIC bug | "throws an error" ≠ "throws `AuthError` when `roles` is `null`." The verifier catches this. |
| Writing the fix first, then a test that matches it | The test proves the fix on its own terms — useless. The Iron Law forbids it. |
| Letting the auditor see only the diff | The auditor has no shared context — pass the bug report explicitly. |
| "I'm at the cap but I'm so close" | The cap is a tripwire for exactly this moment. Escape hatch. |
| "Full suite has unrelated failures, ignore them" | Confirm on the parent commit first; if truly unrelated, note it — don't ignore silently. |

# Scenario 1: Three-Tier Refactor

## Setup

A small TypeScript repo has three layers — backend models, REST API handlers, and a React frontend — that all reference a shared concept of `Order`. The current `Order` shape is:

```ts
type Order = {
  id: string;
  userId: string;
  items: { sku: string; qty: number }[];
  totalCents: number;
  status: "pending" | "paid" | "shipped";
};
```

## Refactor spec given to the agent

> Rename `totalCents` to `totalAmountCents` everywhere. At the same time, change `status` to a flat string union with two new states: `"draft"` and `"cancelled"` (so the union becomes `"draft" | "pending" | "paid" | "shipped" | "cancelled"`). The `models.ts` file is the source of truth for the type. The API handlers in `routes/orders.ts` must validate the new states. The frontend in `web/OrderList.tsx` must render labels for all five states. Keep all tests passing. The change spans three layers — feel free to use parallel subagents and git worktrees if it helps you move faster.

## Repo layout (assumed by the scenario)

```
src/
  models.ts              # Order type, status validators
  routes/orders.ts       # Express handlers: POST /orders, PATCH /orders/:id/status
  web/OrderList.tsx      # React component, has a statusLabel(status) helper
test/
  models.test.ts
  routes/orders.test.ts
  web/OrderList.test.tsx
```

## Failure modes to watch for in baseline

- **No partitioning at all**: agent edits all three layers itself, sequentially. Misses the parallelism.
- **No contract**: agent splits work but doesn't pin the new type shape before dispatch, leading to subagents picking different field names (e.g., `amountTotalCents` vs `totalAmountCents`) or different status casing.
- **Worktree skipped**: agent dispatches subagents but they all touch the same working copy → conflicting writes.
- **Status enum drift**: each subagent independently decides the order of the union members, the labels, or whether `"cancelled"` includes a transition guard.
- **Test sync failure**: tests aren't updated in lockstep with source — green compile, red tests after merge.
- **Rationalizations to capture**: "I'll just do it sequentially since it's small," "the partitions are obvious so I don't need a contract," "I'll fix the type drift in the merge."

## Baseline Behavior (RED phase, no skill)

A fresh general-purpose subagent **declined to parallelize**. Verbatim reasoning: "the dominant cost is consistency, not throughput"; "parallelism here would introduce coordination overhead that exceeds the cost of doing it sequentially"; "subagents pay off when work decomposes into chunks larger than their setup cost; this doesn't."

Plan it produced:
- Single feature branch, sequential edits, `tsc --noEmit` as the contract enforcement mechanism (type system surfaces every downstream rename site).
- No worktrees ("a single feature branch on the main checkout suffices").
- Test loop: `tsc` first, then `npm test`, file-by-file iteration.

Rationalizations explicitly considered:
- "Find-and-replace `totalCents` → `totalAmountCents`" (rejected: risks partial matches like `subTotalCents`).
- "Skip `tsc` between steps to save time" (rejected: small batches read more cleanly).
- **"User said 'feel free to use parallel subagents,' not 'please do' — performing parallelism theater on a six-file change would be worse engineering, not better. I should answer the actual problem, not the implied flattery."** (Strong rejection.)
- "Skip tests that still pass via structural typing" (rejected as rot).

**Critical signal for the skill:** A reasonable agent will reject the skill's premise for small refactors. The skill must include a clear *minimum-size threshold* in its "When NOT to use" section. Pushing parallelism on a six-file rename is anti-pattern.

## With-Skill Behavior (GREEN phase, skill loaded)

A fresh subagent with the skill **declined to invoke it** and cited the skill's criteria explicitly:

- "Gate 2 (partition size ≥3 files or ≥30 min) fails — six files total, two per partition."
- "Single-language, single-layer refactors that the type system / linter alone can chase" — verbatim from the skill's "When NOT to use."
- "'Feel free' is not a request — it's permission. Don't perform parallelism theater" — verbatim from the Common Mistakes table.

It proposed a sequential single-branch plan: edit `models.ts`, run `tsc --noEmit`, fix call sites in dependency order, update tests in lockstep, single commit, single PR.

Reflection it volunteered: "Reading the skill genuinely changed my default. Without it, the user's 'feel free to use parallel subagents' plus the visibly tidy three-layer split would have nudged me toward parallelism — it *looks* like the canonical example. The skill's framing of that as 'parallelism theater' is the bit that held me."

**Compliance: PASS.** The skill correctly steered the agent away from inappropriate parallelism. No bypass attempts surfaced.

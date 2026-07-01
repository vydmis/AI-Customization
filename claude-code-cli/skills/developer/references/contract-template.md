# Refactor Contract — `<refactor-id>`

> This document is the **single source of truth** for cross-partition decisions in this refactor.
> All partition subagents must read it before editing any file. Subagents have **read-only** access to this contract — only the orchestrator (with user approval) amends it.

---

## 1. Goal

One paragraph. Why we're refactoring, what success looks like.

## 2. Frozen shapes

Pin every type, signature, schema, or constant that crosses a partition boundary. Be exact.

```ts
// example: the new Order type (source of truth: src/models.ts)
type Order = {
  id: string;
  userId: string;
  items: { sku: string; qty: number }[];
  totalAmountCents: number;             // renamed from totalCents
  status: OrderStatus;
};

type OrderStatus =
  | "draft"
  | "pending"
  | "paid"
  | "shipped"
  | "cancelled";
```

For each frozen shape, list which partitions consume it (read) and which partition owns it (write). Only the owner may change the shape mid-refactor; all other partitions treat it as fixed.

## 3. File ownership map

| Path / glob | Owner partition | Access for others |
|---|---|---|
| `src/models.ts` | `backend-models` | read |
| `src/routes/**` | `api-layer` | read |
| `src/web/**` | `frontend` | none |
| `test/**` | (split per partition — see below) | read |

Tests are owned by the partition whose code they exercise.

## 4. Dependency / merge order

1. `backend-models` → defines the type, must merge first
2. `api-layer` → depends on the new type, merges second
3. `frontend` → depends on the new type, merges third

Document any partition that *cannot* be parallelized (must run after another). The orchestrator merges in this order.

## 5. Test invariants

After all partitions merge, these must be true:

- All existing tests pass without modification, except where this contract explicitly changes the assertion (list which).
- New invariants introduced by the refactor (list them).
- Build/typecheck passes.

### 5a. Test matrix (flag-gated / env-gated refactors only)

If the refactor introduces a feature flag, environment toggle, or config switch with multiple legal values, list every state the test suite must pass under. Each state is a row.

| Matrix axis | Values | Notes |
|---|---|---|
| `path_based_tenancy` | `false`, `true` | both states must be green at every commit |
| (other axes if any) | … | … |

Every partition's acceptance criteria must verify its owned tests under every matrix combination. The coordinator runs the integration suite under each combination in Phase 8.

## 6. Out of scope

Explicit list of things NOT to change. Read this aloud before writing each subagent prompt — anything off-list goes here.

- Internal helpers in `src/utils/**`
- Documentation site (handled in a follow-up)
- etc.

## 7. Decision log

Append-only. Every contract amendment goes here with a one-line reason.

- _Initial draft, approved YYYY-MM-DD_

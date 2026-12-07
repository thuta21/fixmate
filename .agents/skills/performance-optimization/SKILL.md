---
name: performance-optimization
description: Optimizes application performance across frontend, backend, queries, and databases. Use when performance requirements exist, when you suspect performance regressions, when Core Web Vitals or load times need improvement, when N+1 query patterns need fixing, or when profiling reveals bottlenecks.
---

# Performance Optimization

Adapted from Addy Osmani's agent skills (MIT, see `LICENSE`).

**Measure before optimizing.** Profile, find the real bottleneck, fix it,
measure again. Without evidence of a problem, don't optimize.

## Workflow

1. **Measure** — baseline with representative data, hardware, network, and
   load. Frontend: Lighthouse / DevTools Performance (synthetic) plus real-user
   Web Vitals when available. Backend: APM, request timing, query logs.
2. **Identify** — find the limiting resource: CPU, rendering, network, DB,
   memory, or an external dependency.
3. **Fix** — one cause at a time.
4. **Verify** — re-measure the same way; keep or revert (below).
5. **Guard** — add a budget, test, or monitor against regression.

## Where to Look First

- **Slow first load** → bundle size, TTFB (DNS / TLS / server wait),
  render-blocking CSS/JS.
- **Sluggish interaction** → long main-thread tasks (>50ms), excess
  re-renders, layout thrashing.
- **Slow after navigation** → API waterfalls, N+1 fetches, client render time.
- **One slow endpoint** → query plan, missing index, N+1.
- **All endpoints slow** → connection pool, memory, CPU.
- **Intermittent** → lock contention, GC pauses, external dependencies.

Core Web Vitals "good": LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1.

## Common Fixes

| Problem | Fix |
| --- | --- |
| N+1 queries | Join/include or batch load |
| Unbounded list fetch | Paginate with a limit |
| Missing index | Index the demonstrated query predicate (check the plan) |
| Large images, layout shift | Set width/height, modern formats, `srcset`; `loading="lazy"` below the fold, `fetchpriority="high"` for the LCP image |
| Large bundle | Route-level and heavy-feature code splitting (`lazy()` + `Suspense`) |
| Unnecessary React re-renders | Stable references; `memo`/`useMemo` only where profiling shows cost |
| Repeated reads of stable data | Cache with TTL, size bound, and clear invalidation |
| Slow non-interactive work on the request path | Move to background jobs with bounded, idempotent retries |

Don't just raise a timeout — find the slow operation.

## Keep or Revert

Re-measure with the same command, conditions, and sample size. Compare the
change against run-to-run variance, not just the mean.

| Result | Action |
| --- | --- |
| Clear improvement beyond noise, tests green | Keep; report before/after numbers |
| Within noise | Revert |
| Worse | Revert |
| Faster but a test broke | Revert — it's a regression |

Neutral changes are reverts: you'd maintain the complexity for nothing. An
"optimization" that drops needed work (validation, freshness, an `await`) is a
bug.

Log every attempt, including reverted ones, in the report or PR description:

| Idea | Before → After | Verdict | Why |
| --- | --- | --- | --- |
| Memoize row | INP 240 → 235ms | reverted | Inside ±15ms noise |
| Virtualize list | INP 240 → 90ms | kept | Long tasks gone |

## Budgets (if the project has none)

Initial JS < 200KB gzipped, API p95 < 200ms, Lighthouse performance ≥ 90.
Project budgets win over these.

## Red Flags

- Optimizing without profiling data
- N+1 queries; list endpoints without pagination
- `memo`/`useMemo` everywhere
- Several optimizations measured as one
- Keeping a change that didn't beat the baseline

## Done When

- [ ] Specific before/after numbers, measured the same way
- [ ] Improvement exceeds variance; neutral changes reverted
- [ ] The identified bottleneck was addressed
- [ ] Attempts logged
- [ ] Existing tests still pass

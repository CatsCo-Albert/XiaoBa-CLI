---
name: "diagnose-cache-hit-regression"
description: "Explain and prioritize remediation when a user reports cache hit rate degraded after specific cache-related updates, treating the regression as a superposition of effects (cold start, stricter cache-key partitioning, unmerged changes) and checking for a pre-update log baseline."
user-invocable: true
x-xiaoba-capability-handle: "cap_d3c173089b2b4a7aa3c1f4618e9884e4"
x-xiaoba-transition-id: "transition-ea51782d-fabc-4fda-bf0c-a3557bae8e38"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-6:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:7:16f5c37f:settlement-2026-07-31T10:40:12.663Z"
---

# Diagnose Cache Hit-Rate Regression After Cache Updates

## When to use
Use when a user reports that cache hit rate (缓存命中) has degraded after specific cache-related updates or pull requests and asks why ("怎么回事"). This capability covers explaining the regression and prioritizing remediation; it does not cover implementing the fixes or making repo changes.

Do not reuse this pattern while the user is still correcting or iterating on the task. This guidance derives from a single episode and may not generalize to unrelated cache systems.

## Inputs to confirm
- The specific updates/PRs the user believes changed cache behavior (e.g., #283, #272).
- Any related pending changes touching the same cache path (e.g., an unmerged PR such as #280).
- Whether the logs contain a pre-update baseline for cache hit rate.

## Diagnostic approach
1. Treat the regression as a superposition (叠加效应) of multiple changes rather than attributing it to a single cause.
2. Check each update for a cache-miss mechanism:
   - A change that rewrites the persistent cache prefix (e.g., compression) can cause cold start (冷启动) by invalidating previously cached entries.
   - A change that forces explicit mode without a safe breakpoint and partitions cache keys more strictly can lower hit rate by narrowing reuse.
3. Check whether a related fix was merged: if it is still unmerged, results may keep drifting and the regression may persist.
4. Before proposing fixes, verify the logs actually contain a pre-update baseline; without one, the attribution is a hypothesis, not a confirmed cause.
5. Propose remediation in priority order: first fix the missing fallback path (e.g., the no-breakpoint fallback), then apply the first items of the pending change.

## Boundaries
- The causal explanation in the source episode is an assistant hypothesis; it was not independently confirmed against baseline logs, and the merge status of the pending change was not verified.
- Do not assert that specific PRs caused the drop or that a PR was unmerged without checking the current repository state and logs.
- Do not act on user accounts, repositories, or external systems without explicit current authorization.

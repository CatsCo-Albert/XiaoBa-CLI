---
name: "triage-cache-reuse-regression"
description: "Triage user reports that the cache 'got weaker' as a regression in the cache reuse capability and direct investigation toward candidate regression sources (prefix rewriting after compression, stricter breakpoint/cache-key partitioning, unmerged tool-result drift), with execution-time verification of cited issues."
user-invocable: true
x-xiaoba-capability-handle: "cap_b280837e116047fc90840efb5263edee"
x-xiaoba-transition-id: "transition-f5b2c507-0cfe-4845-87bb-ea0ac07d04c1"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-8:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-8:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:9:d2cff0de:settlement-2026-07-31T10:48:00.617Z"
---

# Triage weakened-cache reports as cache reuse regressions

## When to use
- The user reports that the cache has gotten weaker or performs worse — e.g., "缓存变弱了" ("the cache just got weaker"), lower hit rates, or degraded cache reuse — in the context of the cache reuse capability discussed in the source episode.
- Use this for the initial triage classification and investigation direction. It is not about implementing or merging fixes.

## What to do
1. Treat the report as a regression signal for the **cache reuse capability itself**, rather than as a benign configuration change or a transient condition.
2. Direct the investigation toward candidate regression sources (as identified in the evidenced episode; verify each against the actual code and repository history at execution time):
   - **Prefix rewriting after compression** — if a change rewrites prefixes post-compression, previously cached entries may no longer match and hits drop.
   - **Stricter breakpoint and cache-key partitioning** — explicit breakpoints and stricter cache-key partitioning can keep the system in explicit mode when no safe breakpoint exists, lowering hits relative to the previous implicit cache.
   - **Unmerged tool-result drift** — if a tool-result drift change was not merged, actual cache hits may remain below the prior implicit-cache baseline.
3. Conclude by classifying the issue as a cache regression and proceeding along a regression-handling path (e.g., root-cause against the candidate causes, then verify before proposing any change).

## Boundaries
- This skill is derived from a single completed turn. The specific issue numbers cited in the episode (#272, #283, #280) are **uncorroborated in this evidence bundle** — verify them against the actual repository state before relying on them; do not present them as established facts.
- Only apply when a new task matches this same user-facing capability. Do not reuse the pattern while the user is still correcting or iterating on the task.
- This is triage/analysis only: do not assume repository access, credentials, or permission to modify code, caches, or any external system.

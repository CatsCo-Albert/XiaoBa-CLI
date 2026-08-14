---
name: "diagnose-slow-additions"
description: "Diagnose why new additions/episodes are slow: first verify the fix has been restarted and the new code is loaded, then account for the bounded serial pipeline, and measure speedup only after restart."
user-invocable: true
x-xiaoba-capability-handle: "cap_2e917e4c49e947138691bb4034482d04"
x-xiaoba-transition-id: "transition-39278114-c54b-419a-9dc6-28ecccca77fb"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-5:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-5:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#episode-episode:5:61cd7027:settlement-2026-08-04T10:42:17.580Z"
---

# Diagnose Slow Additions

## When to use
Use when a user asks why new additions (新增/Episodes) are so slow — e.g., "为什么新增加这么慢呢". This is a diagnostic-explanation task, not a code-change task.

## Guidance
1. **Check restart state first.** The primary suspected cause is that a fix has been applied but not restarted, so the running process still executes the old logic. Before attributing slowness to the pipeline, confirm whether the new code has been restarted and is actually loaded. Treat "old logic still running" as a hypothesis to verify, not a confirmed fact.
2. **Explain the bounded serial pipeline as the secondary factor.** Each addition/Episode must pass through many sequential stages (multiple shards, dual Reader, Author, Verifier, commit, etc.), and model calls can take minutes; because the pipeline is bounded serial, throughput is inherently limited by these stages.
3. **Measure only after restart.** Do not treat a single successful addition produced while the old flow was still running as evidence of normal throughput. To observe a real speedup, first confirm the restart has loaded the new code, then compare before/after.

## Boundaries
- Apply only when the question matches this capability (why new additions are slow). Do not reuse this pattern while the user is correcting or iterating on the task.
- Do not restate the ambiguous count "新增的 1 个" as a metric; the evidence does not define what the "1" counts.
- The root-cause claim (unrestarted fix / old logic still running) is not independently verified in the evidence; present it as a check to perform, not as an established diagnosis.

---
name: "assess-skills-precipitation-blocking"
description: "Answer whether the skills precipitation pipeline still has blocking issues by measuring current queue state (active operational jobs, Reader status, pending quanta and nextDueAt, heartbeat per-round processing) via read-only checks, and state whether old recovery-queue zombie jobs remain unresolved."
user-invocable: true
x-xiaoba-capability-handle: "cap_fa79e198a0b147f7ac1ce899d2e9f87d"
x-xiaoba-transition-id: "transition-abc45676-0f7c-43c8-822f-ace29daf29ef"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:108109df:settlement-2026-08-06T04:44:59.016Z"
---

# Assess Skills Precipitation Blocking

## Trigger
Use this skill when a user asks whether the skills precipitation pipeline still has blocking issues — for example, "[发言人: pi-dal] 那现在skills沉淀还有阻塞问题吗" ("is there still a blocking problem with skills precipitation now?"). Respond in the user's language (Chinese in the observed episode).

## Procedure
1. Confirm the current pipeline state using read-only checks only; do not modify production state absent explicit lease or authorization (follow the boundary of manual-confirm-system-state).
2. Measure and report, at execution time (never hard-code values from a past episode):
   - How many operational jobs are currently active.
   - Whether the Reader has terminated/failed or is still running.
   - Whether subsequent quanta are pending and whether they carry a nextDueAt schedule.
   - Heartbeat behavior: whether it keeps waking and how many items it processes per round.
   - Whether new precipitation still produces output (i.e., the pipeline is not fully blocked).
3. Draw a bounded conclusion: if active jobs persist while the Reader has failed, pending quanta lack nextDueAt, and heartbeats process 0 per round, state that the old recovery queue still holds zombie jobs and the blocking is not fully resolved.

## Boundaries
- This is a status-reporting capability; it does not authorize restarting, fixing, or mutating the queue.
- Report the numbers you actually measure now; do not carry forward the episode's specific counts (e.g., the observed 36 active jobs) as fixed values.
- If the question is whether a previously reported issue is now fully resolved, apply assess-issue-resolution-status framing to separate code-layer fixes from unverified production outcomes.
- Do not extend this evidence to other pipelines or systems without matching observations.

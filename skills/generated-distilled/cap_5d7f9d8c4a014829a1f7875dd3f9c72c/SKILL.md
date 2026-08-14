---
name: "diagnose-scheduler-retry-degradation"
description: "Analyze why a task scheduler misclassifies consecutive operational-retry events as a failure hot loop and forces excessive degradation, and propose improvements such as distinguishing progressing continuations from repeated failures, adding a whole-batch time budget, and adding scheduler regression tests."
user-invocable: true
x-xiaoba-capability-handle: "cap_5d7f9d8c4a014829a1f7875dd3f9c72c"
x-xiaoba-transition-id: "transition-42a4e7e8-78b2-41de-81ca-0c6c767ce801"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:3:7fc1f15d:settlement-2026-08-03T11:22:53.224Z"
---

# Diagnose Scheduler Retry Degradation and Propose Improvements

## When to use
Use when a user asks you to analyze why a task scheduler's retry/degradation behavior occurs and how to improve it (e.g., a request phrased like "那你思考下为何，以及如何改进" about scheduler retry handling). The task must be about analyzing retry classification, degradation triggers, or time-budget allocation in a scheduler/queueing context. Do not apply to unrelated scheduling, delivery, or reporting tasks.

## Root-cause analysis dimensions (as evidenced)
1. **Retry classification.** Check whether the scheduler misreads a small run of consecutive `operational-retry` events as a failure hot loop. In the observed case, three consecutive operational-retry events were misjudged as a failure hot loop and forced a downgrade to a 6-hour interval.
2. **Time-budget structure.** Check whether individual work items each carry their own wait allowance while the batch as a whole has no deadline. In the observed case, four quanta could each wait 10 minutes with no whole-batch time budget.

## Recommended improvements (as evidenced)
1. Distinguish a progressing continuation ("有进展的续跑") from a repeated failure ("重复失败"): keep a short continuation interval (e.g., 30 seconds in the observed case) when progress exists; only escalate or back off on genuine repeated failure.
2. Add a whole-batch deadline; stop claiming new work once the remaining budget is insufficient to complete the batch.
3. Add scheduler regression tests covering these retry/degradation cases.

## Boundaries
- Apply only to tasks matching this same user-facing capability: root-cause analysis of scheduler retry/degradation behavior and its improvement. The pattern is derived from one observed episode and may not generalize.
- Do not reuse the pattern while the user is still correcting or iterating on the same task.
- The specific constants (3 consecutive retries, 6-hour downgrade, 10-minute per-quantum wait, 30-second continuation, 4 quanta) come from one episode; verify actual thresholds against the system in question rather than assuming these values.
- This is an analysis-and-recommendation pattern only; it does not grant or imply access to scheduler configuration, logs, or deployment infrastructure, and it does not perform the changes itself.

---
name: "check-review-queue-status"
description: "Respond to a short follow-up status inquiry (e.g., '那现在如何？') about a stuck review-task scheduler queue by reporting the current queue state at observation time and the observed next step (fix the review-task scheduler and run regression tests) instead of continuing to wait for the heartbeat."
user-invocable: true
x-xiaoba-capability-handle: "cap_7cd9e3c157034a43a3428a24d8c10380"
x-xiaoba-transition-id: "transition-142ef335-24e2-47fe-b3f3-4da31d182118"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:2dac2ba1:settlement-2026-08-03T05:10:20.890Z"
---

# Check Review Queue Status (审查队列状态检查)

## When to use
Use this skill when the user follows up on a previously reported stuck review-task scheduler pipeline with a short status inquiry — for example `[发言人: pi-dal] 那现在如何？` ("How is it now?") — and expects a current status report plus the next step.

## Input requirements
- A prior context exists in which a review-task scheduler queue was reported as not recovered.
- The user asks a short follow-up status question ("那现在如何？" or an equivalent status-check phrasing).
- Current access to the authoritative queue/registry state is available at execution time.

## What to do
1. Read the current state at the time of the inquiry from the authoritative source; do not reuse this episode's numbers as fixed facts:
   - number of pending items in the review queue;
   - number of submitted tasks that have not yet been executed;
   - whether any new Skill registrations have occurred recently.
   Include the observation time with the report.
2. If the queue still has not recovered (pending items remain and submitted tasks are still unexecuted), state plainly that recovery has not happened, and report the observed next step: fix the review-task scheduler and run regression tests rather than continuing to wait for the heartbeat.

## Boundaries
- Only apply when the task matches this status-check capability; do not reuse the pattern while the user is correcting or iterating on the task.
- This skill reports status and the observed recommendation only. The episode contains no evidence that the scheduler fix or regression tests were performed, approved, or authorized; do not inherit permission to modify the scheduler, deploy fixes, or run tests.
- Treat queue counts and "no new Skill registered" statements as observation-time snapshots, not stable facts; re-read the authoritative state at execution time.

## Risks
- Derived from a single completed turn and may not generalize to other pipelines or status-report formats.
- The operational assertions in the source response are uncorroborated by independent evidence and could be stale; verify against current state rather than repeating them verbatim.

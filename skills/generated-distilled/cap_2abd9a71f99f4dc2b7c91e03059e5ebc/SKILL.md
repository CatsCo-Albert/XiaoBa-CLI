---
name: "report-batch-execution-status"
description: "Report the current status of a batch execution run: progress counts (succeeded, pending, waiting retry, remaining), last update time, process/port health, next scheduled wake, and a bounded note on whether the run auto-continued."
user-invocable: true
x-xiaoba-capability-handle: "cap_2abd9a71f99f4dc2b7c91e03059e5ebc"
x-xiaoba-transition-id: "transition-d7007b32-2950-4f4a-af2e-b437fc2f1aa5"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:1:5899aa9d:settlement-2026-08-03T10:52:39.913Z"
---

# Report Batch Execution Status

## Purpose
Answer a user's request for the current status of a batch execution run (e.g., "[发言人: pi-dal] 现在情况如何呢" — "What is the current status?") with a structured status report and a bounded diagnostic note about whether the run is auto-continuing.

## When to use
- The user asks for the current status of a known batch execution task (e.g., "现在情况如何呢" / "what is the situation now").
- Do not use this pattern while the user is correcting or iterating on the task.

## Guidance
1. Read the live execution state at the time of the inquiry. Never reuse counts or timestamps from an earlier report or from this skill's originating episode.
2. Report progress as counts: succeeded (成功), pending (待执行), waiting for retry (等待重试), and total remaining (剩余).
3. Include the last update time of the run.
4. Report process and port health if that information is available.
5. Report the next scheduled wake/run time.
6. Draw the bounded diagnostic inference: if no progress has occurred since the last update and the next wake is scheduled much later, state that the batch execution did not automatically continue running (没有自动连续续跑).

## Boundaries
- Scope: batch execution status reporting only. Do not extend this to other tasks, tools, or domains.
- Do not hard-code this episode's snapshot numbers (54 succeeded, 690 pending, 8 waiting retry, 698 remaining; last update 14:48; next wake 20:48) — they are one observation, not current state.
- Do not embed local/agent log paths (e.g., /opt/xiaoba-cli/logs/...) as user-facing guidance; they are environment-specific.

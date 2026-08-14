---
name: "manual-confirm-system-state"
description: "Manually verify and report current system state (active tasks, pending quanta, submission status) when asked to confirm directly, using read-only checks and without modifying production state absent explicit lease or authorization."
user-invocable: true
x-xiaoba-capability-handle: "cap_d0c6ca3564114969900401f63f88a3d2"
x-xiaoba-transition-id: "transition-03e57a59-0d00-4e73-9500-550f9d2d2497"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:3:19df4330:settlement-2026-08-03T05:20:12.163Z"
---

# manual-confirm-system-state

## When to use
Use this skill when a user asks you to confirm or verify some system state yourself, directly, or manually — for example, prompting you to double-check instead of trusting automated signals (e.g., "你自己确认一下，要不手动确认一下？"). This is a read-only verification request, not a request to change state.

## Guidance
1. **Verify read-only.** Manually check the current state of the relevant system (for example: active tasks, pending quanta, submission status). Report what you actually observe, including the observation time; never reuse counts or status from a previous run — re-check at execution time.
2. **Report, don't mutate.** If the verification reveals a problem, report the finding and its likely cause rather than directly changing production state. In particular, do not modify state while a lease/lock is in play, because doing so can break the lease; recommend the corrective action instead.
3. **Diagnose cause from observed state.** When the symptom is "work is registered but nothing is happening," check whether the bottleneck is in the processing/advancement chain (e.g., a heartbeat that advances one unit per tick) before assuming registration, display, or configuration issues.
4. **Respect authorization.** Only access the systems you need to verify; require a current, available login/authorization state and do not inherit credentials or access from this episode.

## Boundaries
- Apply only to tasks that match this manual-confirmation capability; do not reuse the pattern while the user is correcting or iterating on the same task.
- Quantitative figures observed in any single run are self-reported and not independently corroborated; treat them as run-specific facts, not defaults.
- This skill does not authorize production changes. Any production mutation requires explicit lease or authorization evidence beyond this skill.

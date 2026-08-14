---
name: "assess-issue-resolution-status"
description: "Answer a user's question about whether a previously reported issue is now fully resolved by separating code-layer fixes from unverified production outcomes, stating what remains unmeasured, and giving the post-restart observation and data-threshold conditions required to confirm closure."
user-invocable: true
x-xiaoba-capability-handle: "cap_c594ebbecdd94810bffe45b42d7d1703"
x-xiaoba-transition-id: "transition-3984252b-9897-406a-9410-753e30290449"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#episode-episode:4:148330bb:settlement-2026-08-05T05:50:25.506Z"
---

# Assess Issue Resolution Status

## When to use
Use this guidance when the user asks whether a previously reported problem or fix is now **completely/fully resolved** (for example: "那你觉得现在完全解决这个问题了吗" — "Do you think this is now completely resolved?"). It applies to a status question about a specific fix under discussion. Do not extend it to generic status reporting, project management, unrelated diagnostics, or issues where the fix under discussion is not already established.

## Guidance
1. **Do not claim full resolution while production-level validation is pending.** A fix that works at the code layer is not the same as confirmed closure in production. State this distinction explicitly rather than giving a flat "yes" or "no".
2. **Separate code-layer fixes from unverified production outcomes.** Enumerate what was addressed at the code layer (in the source episode: high incidence of empty output, infinite retries, zombie jobs, and per-run throughput limit) and treat those as the fixed portion.
3. **Report sample recoveries as observations, not independent proof.** In the source episode, 4 historical failing samples reportedly recovered, but no separate test/verification artifact was present in the evidence to corroborate that claim, so present it as a reported result rather than verified fact.
4. **State what remains unmeasured or unknown.** In the source episode: backlog clearing speed, long-term success rate, and skill/job addition rate were all unknown pending production restart.
5. **State the condition that would confirm closure.** In the source episode: restart production, then continuously observe for several hours, and confirm the measured data meets the defined thresholds.
6. **Only declare the loop closed after that post-restart observation data exists and meets thresholds.** Absent that data, the honest answer is that the issue is not yet fully resolved.

## Boundaries
- Only apply when the user is asking about the resolution status of a specific fix under discussion; do not reuse this pattern while the user is correcting or iterating on the task.
- This guidance covers only how to report resolution status. It does not authorize access to production systems, metrics, credentials, or any external side effects.
- Never claim production closure unless the response's evidence for post-restart observation and threshold data is actually present.

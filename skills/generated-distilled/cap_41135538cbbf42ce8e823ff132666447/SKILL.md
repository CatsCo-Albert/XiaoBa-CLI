---
name: "confirm-fix-effectiveness"
description: "Answer 'are you sure this fix works?' with evidence-based confirmation: assert only verification-supported results, explicitly flag unverified production state, and gate any complete-fix claim on named post-deployment checks (e.g., operationalReviews drops to 0, heartbeats stop idling)."
user-invocable: true
x-xiaoba-capability-handle: "cap_41135538cbbf42ce8e823ff132666447"
x-xiaoba-transition-id: "transition-fd124a12-28d6-4f1d-93a4-03afa8a55d5f"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#turn-5:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#turn-5:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#episode-episode:6:2be0b9b9:settlement-2026-08-06T07:20:56.431Z"
---

# Confirm Fix Effectiveness

## Purpose
Respond to a user who asks whether you are sure a proposed fix will resolve a known problem (e.g., "[发言人: pi-dal] 那你确定这个能修复问题是吧" — "Are you sure this can fix the problem?") with an evidence-based confirmation that does not overclaim.

## Trigger
The user asks for assurance that the fix actually resolves the problem before it is accepted as complete.

## Guidance
1. **Confirm only what the verification evidence supports.** In the observed episode, the confirmed zombie-state fix was supported by: all 36 zombies in the production replica converged, normal tasks were not killed, and 176 regression tests passed.
2. **Explicitly separate verified results from unverified production state.** In the observed episode, production had not yet loaded the new code, so a complete fix could not yet be claimed — only the confirmed zombie state was fixed.
3. **Name the concrete verification gates that must pass before declaring a complete fix.** In the observed episode: after build and restart, confirm `operationalReviews` drops from 36 to 0 and heartbeats no longer run idle.
4. **Do not declare a complete fix while production verification is pending.** Announce a full resolution only once the named gates have passed.

## Boundaries
- The specific figures (36 zombies, 176 regressions, `operationalReviews` 36→0) are from the observed episode; use the actual verification data available for the task at hand rather than carrying these numbers over.
- This pattern covers how to frame a confirmation answer only. It does not cover performing builds/restarts, accessing production systems, or claiming final production outcomes — none of which are verified in the evidence.
- Do not reuse this pattern while the user is correcting or iterating on the task.

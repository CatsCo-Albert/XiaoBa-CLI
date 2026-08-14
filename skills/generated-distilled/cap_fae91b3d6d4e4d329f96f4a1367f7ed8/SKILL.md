---
name: "optimize-claim-processing-limits"
description: "Provides a conservative, rollback-friendly optimization recommendation for claim-processing concurrency limits (maxClaims / maxClaimsPerJob / maxCandidates) when the user asks an open optimization question."
user-invocable: true
x-xiaoba-capability-handle: "cap_fae91b3d6d4e4d329f96f4a1367f7ed8"
x-xiaoba-transition-id: "transition-1b14eef1-1f98-4079-a137-dd30f161c705"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:4:b5a3dfc4:settlement-2026-08-03T08:34:58.639Z"
---

## Optimize Claim-Processing Limits

### Purpose
Provide a conservative, rollback-friendly recommendation for optimizing claim-processing concurrency limits when the user asks an open-ended optimization question in the context of settings such as `maxClaims`, `maxClaimsPerJob`, and `maxCandidates`.

### Trigger
- The user asks an open optimization question about claim processing (evidenced utterance: "你觉得如何优化呢？" — "how do you think we should optimize?").
- The conversation involves claim/job limits such as `maxClaims`, `maxClaimsPerJob`, or `maxCandidates`.

### Recommended strategy (as recorded in one completed episode)
When asked to propose an optimization for claim-processing limits, the evidenced recommendation is:

1. Relax only the total cap: make `maxClaims` an independent configuration value and canary the increase gradually (e.g., 2 → 4).
2. Keep `maxClaimsPerJob` at 1 and continue processing jobs serially with `await` — do not raise per-job parallelism.
3. Add a whole-batch time budget and let remaining tasks resume immediately after the current batch.
4. Stop claiming on timeout, cancellation, or cost anomaly.
5. Provide one-click rollback of `maxClaims` to 1.
6. Do not reuse `maxCandidates` for this purpose, and do not set it to 100.

### Boundaries
- This guidance reflects a single completed turn in which the plan was proposed by the assistant in response to an open question; it was not confirmed by the user as accepted, and its correctness was not independently validated.
- Apply only when the new task matches the same user-facing capability (optimizing claim-processing limits). Do not reuse the pattern while the user is correcting or iterating on the task.
- The evidence does not define the semantics of `maxClaims`/`maxClaimsPerJob`, the system context, baseline values, or success criteria. Confirm the actual configuration and system context before acting, and do not infer parameters beyond the recorded plan.
- Treat this as an advisory recommendation only. It is not evidence of authorization to change settings; any actual change requires current access, validation, and explicit user confirmation.

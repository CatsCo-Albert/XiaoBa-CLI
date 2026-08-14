---
name: "review-pipeline-retry-plan"
description: "Carefully review whether a proposed plan that changes a pipeline's infinite-retry policy to a fixed failure count (e.g., fifth failure) is complete enough to go live, checking terminal-state propagation, zombie-job risk, empty-output root cause, diagnostics, and failure-path test coverage."
user-invocable: true
x-xiaoba-capability-handle: "cap_90e3d15596c54869a20eabbd7453c53a"
x-xiaoba-transition-id: "transition-5ca3ee57-04d1-4786-b978-0aaaffd93eb9"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#episode-episode:1:881a759f:settlement-2026-08-04T10:04:39.687Z"
---

# Reviewing a retry-limit change plan for a pipeline / Job

## When to use
Use when asked to carefully review whether a proposed plan can go live, where that plan changes a pipeline's infinite-retry policy to a fixed failure count (e.g., "fail on the fifth failure") for a Reader → downstream Job flow.

## What to review
Based on the observed episode, evaluate the plan against these gaps before approving it:

1. **Terminal-state propagation** — Check whether the plan propagates the terminal (failed) state downstream. If the Reader terminates after N failures but downstream steps remain pending and the Job stays active, the pipeline can become a zombie that is never runnable.
2. **Empty-output root cause** — Check whether the plan fixes the root cause of empty outputs, not just the retry limit.
3. **Failure-path test coverage** — Check that tests cover the N-th failure propagation path (e.g., fifth-failure propagation); in the observed episode, existing tests did not cover it.
4. **Diagnostics** — Check whether response `stopReason`/`usage` diagnostics are needed to diagnose the failure mode.

## Outcome
State clearly whether the plan can go live and enumerate the specific missing pieces. In the observed episode, the plan could not go live: it only changed the retry limit while leaving downstream pending and the Job active, the empty-output root cause was unresolved, and the failure-propagation path was untested.

## Boundaries
- This guidance derives from a single completed turn and the technical claims were not independently verified within the evidence; treat them as review checkpoints, not established facts about any specific codebase.
- Do not extend this to arbitrary plan reviews outside retry/failure-handling pipeline changes.
- Do not reuse the pattern while the user is actively correcting or iterating on the task.

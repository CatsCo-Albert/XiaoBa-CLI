---
name: "diagnose-low-settlement"
description: "Diagnose why little is settling in a review/approval pipeline: distinguish pipeline blockage from input shortage by checking stalled pre-approval items, active jobs, quanta execution breakdown (succeeded / not yet executed / retried), and reader empty-result retries, then prioritize scheduling-resume and reader-retry fixes."
user-invocable: true
x-xiaoba-capability-handle: "cap_0f1f43166e22494faa9bd3688373b2c9"
x-xiaoba-transition-id: "transition-95af2d1c-09da-461f-a750-fac0413144ed"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:a413426e:settlement-2026-08-04T05:53:22.199Z"
---

# diagnose-low-settlement

## Purpose
Diagnose and explain why little is settling in a review/approval pipeline when a user asks why precipitation (沉淀) is low.

## When to use
- The user asks why there is so little settlement/precipitation in the pipeline (e.g., "为什么没有多少沉淀？").
- The question is about overall pipeline throughput and backlog, not a single artifact.

## Inputs (obtain at execution time)
- Current pipeline status: number of items waiting at the pre-approval stage, number of active jobs, quanta execution breakdown (succeeded / not yet executed / retried), and the number of artifacts actually produced (e.g., created skills).
- The observation time of the metrics snapshot.

## Diagnosis steps
1. Check the review/approval pipeline first. Low settlement is usually caused by items blocked before approval, not by a lack of input; count how many items are stuck waiting.
2. Check scheduled jobs: whether they are still active and whether scheduling continuation (续跑) is stuck.
3. Break down quanta execution: succeeded, not yet executed, and retried — including retries caused by the reader returning empty results.
4. Compare pipeline progress with what was actually produced to quantify the gap (e.g., created skills vs. pending candidates).
5. Prioritize fixes that unblock the pipeline: resume stuck scheduling and fix reader empty-result retry; settlement volume will only rise meaningfully after those are addressed.

## Output
- A statement of the bottleneck: pipeline blockage ahead rather than missing input.
- The current snapshot metrics supporting the diagnosis.
- The priority fixes: scheduling resume and reader empty-result retry.

## Boundaries
- Do not hard-code episode-specific counts (e.g., 86, 84, 1052, 66, 886, 16) as canonical or reusable values. They are a point-in-time snapshot and were internally inconsistent in the source (66+886+16 does not equal 1052); re-read current metrics at execution time.
- Do not apply to throughput questions outside a pipeline where "precipitation" refers to settled artifacts.
- Based on one completed turn; generalization to other pipeline setups is not evidenced.

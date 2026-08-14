---
name: "rank-cache-regression-hypotheses"
description: "Assess and rank the likely causes of a reported cache or performance regression, separating persistent mechanisms from one-time cold-cache effects."
user-invocable: true
x-xiaoba-capability-handle: "cap_b03158e5954b4acd9d73d8172c73fb71"
x-xiaoba-transition-id: "transition-e5331f74-2ec8-47b8-bd55-527dba91dffa"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-9:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:10:6bfef14c:settlement-2026-07-31T10:48:46.112Z"
---

# Rank Cache Regression Hypotheses

## When to use
Use when the user asks you to judge which of several candidate causes most likely explains a reported cache or performance behavior change — for example a question phrased like "那你觉得可能性是啥" ("what do you think the most likely cause is") in the context of a cache hit-rate, latency, or throughput regression.

## What to do
1. Answer with a ranked hypothesis list, stating the leading candidate first together with the mechanism by which it would produce the observed behavior.
2. Separate persistent mechanisms from one-time effects. A candidate that only causes a single cold-cache event (for example, one triggered only when some occasional operation such as compression runs) is less likely to explain ongoing degradation than a mechanism that disrupts cache reuse on the steady-state path.
3. When ranking, favor candidates that affect every matching request — such as request-mode handling that disables an implicit cache, or a cache key that fragments entries across small variations in inputs — over candidates that fire only occasionally.
4. Keep the assessment tied to the specific behavior being explained. Do not treat episode-specific issue numbers or code paths (#283, #272 in the source episode) as established facts for the current task.
5. If the available information cannot distinguish the candidates, say so explicitly and identify what additional evidence would disambiguate them.

## Boundaries
- Apply only when the task matches this cache/performance likelihood-assessment capability. Do not extend to generic open-ended "possibility" questions outside a cache or performance diagnosis context.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- This guidance is derived from a single completed episode; keep its use narrow and do not overgeneralize beyond the supplied evidence.

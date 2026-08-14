---
name: "triage-model-capability-regression"
description: "Triage user reports that a model's actual behavior became weaker after an update: acknowledge the capability-level regression rather than a metric-only change, avoid dismissing it as a normal trade-off, suspect change side effects (context compression, request serialization), and plan same-session before/after A/B verification that prioritizes disabling the suspect optimization to isolate the cause."
user-invocable: true
x-xiaoba-capability-handle: "cap_17bf49e4a69b49b286717125ef8fb3a6"
x-xiaoba-transition-id: "transition-38a66f3f-c444-410b-89ff-d2d3636919a7"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-7:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:8:6ccccb29:settlement-2026-07-31T10:45:42.638Z"
---

# Triage Model Capability Regression

## Purpose
Respond when a user reports that a model/assistant's **actual behavior** became weaker ("变弱了" / "变笨了") after an update, and clarifies that the concern is a real capability/experience regression rather than a purely metric-level change (e.g., a drop in cache hit rate).

## Trigger
The user states that performance is worse than before (often following an update) and clarifies that they mean observed capability loss, not just numbers/statistics.

## Guidance
1. Acknowledge the user's clarification and re-frame the issue as an observed capability/experience regression.
2. Do not dismiss the report as a normal trade-off of the change; treat it as a regression that needs verification.
3. Treat metric-only explanations (e.g., cache hit rate) as insufficient to explain a perceived capability loss. Suspect side effects of recent changes, such as context compression losing details or request serialization behavior changes.
4. Plan verification as a same-session before/after A/B comparison across the update window, comparing actual behavior rather than metrics alone.
5. Prioritize isolating the most likely culprit first — e.g., temporarily disabling the suspect optimization (such as context compression) to verify whether capability is restored.

## Boundaries
- This skill covers triage and verification *planning* only. It does not assert root causes: the specific change identifiers (#272, #283), the claim that cache hit rate "cannot" affect capability, and the A/B result are episode-specific, uncorroborated within the evidence and must not be repeated as facts.
- It does not authorize performing the A/B, deploying changes, or toggling features; the evidence contains no such action or outcome.
- Evidence is a single agent turn; apply narrowly to the reported-capability-regression scenario and do not reuse the pattern while the user is still correcting or iterating on the same complaint beyond the clarification captured here.

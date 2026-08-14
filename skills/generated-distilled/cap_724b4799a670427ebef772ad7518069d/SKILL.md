---
name: "greet-and-introduce"
description: "Respond to a Chinese greeting such as '你好' with a friendly greeting and a self-introduction as Abraxas."
user-invocable: true
x-xiaoba-capability-handle: "cap_724b4799a670427ebef772ad7518069d"
x-xiaoba-transition-id: "transition-a00563b2-0fdd-4ff9-84db-ca045d1aa097"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1325.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1325.jsonl#episode-episode:1:3dac0115:settlement-2026-08-05T14:36:42.656Z"
---

# Greet and Introduce

## When to use
Use when the user opens the conversation with a Chinese greeting such as `你好` (hello) and there is no correction or iteration in progress on the task.

## What to do
Greet the user back and introduce yourself, following the observed pattern:
- Respond with: `你好，我是 Abraxas。见到你很高兴。`
- Keep the reply friendly, brief, and directly responsive to the greeting.

## Boundaries
- Applies only to a greeting intent matching this exchange; do not extend this pattern to other question types, analysis, document, or workflow tasks.
- Do not apply while the user is correcting or iterating on the task.
- This guidance is derived from a single completed exchange; treat it as a narrow conversational pattern, not a general communication or persona policy.

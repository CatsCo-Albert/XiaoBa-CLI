---
name: "report-current-skills-inventory"
description: "Answer questions about the current Skills inventory (how many Skills are available, which were recently added) by reading the authoritative Current Skill Registry at execution time, verifying active/enabled state, and reporting a point-in-time snapshot that includes the observation time."
user-invocable: true
x-xiaoba-capability-handle: "cap_a7df8a2f5cad4ee09490b35ec8ffcbe8"
x-xiaoba-transition-id: "transition-ad83e1e6-f200-4ff2-817f-b5d3b462b15a"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_cc_group_grp_1199.jsonl#episode-episode:4:2ce413eb:settlement-2026-08-04T10:40:25.042Z"
---

# Report Current Skills Inventory

## When to use
Use when the user asks how many Skills are currently available, what Skills exist right now, or which Skills were recently added (e.g., "那现在有多少skills了").

## How to answer
1. Query the single authoritative Current Skill Registry at execution time to enumerate the currently registered Skills. Do not rely on memory or on counts or names from an earlier session.
2. Verify the discovered Skill directories and their active/enabled state before reporting them.
3. Report the current total count, any maintenance-source breakdown (for example, manually maintained vs. distilled) only as shown by the registry, and any recently added Skills with their routing names.
4. Include the observation time in the answer so the count is understood as a point-in-time snapshot.
5. Never hard-code the count or Skill names from this or any prior episode — the inventory changes over time.

## Boundaries
- Only use this when the user asks about the current Skills inventory; do not repurpose it for creating, editing, retiring, or otherwise managing Skills.
- Do not apply this pattern while the user is correcting or iterating on the question.

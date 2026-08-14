---
name: "list-distilled-skills"
description: "Answers which distilled (generated-distilled) Skills currently exist by reading the authoritative Current Skill Registry and verifying discovered Skill directories and active/enabled state at execution time, applying a live heuristic to separate real Skill artifacts from heartbeat/cursor lifecycle files, and recording the observation time."
user-invocable: true
x-xiaoba-capability-handle: "cap_a00563d6800e41beb4e20488eb5921de"
x-xiaoba-transition-id: "transition-104687a2-deed-4c31-b1e5-620335f0fb34"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:65bd1b38:settlement-2026-08-03T03:39:11.356Z"
---

# List Distilled Skills

## When to Use
Use when the user asks which distilled (generated-distilled) Skills currently exist — for example, a question like "蒸馏的skills有哪些" (what distilled skills are there?). This does not cover general artifact reporting, non-distilled inventory, or reports of any other kind.

## What to Do
1. At execution time, read the single authoritative Current Skill Registry to identify currently registered Skills. Do not rely on memory or on results from a previous episode.
2. Verify the discovered Skill directories in the current workspace (including `skills/generated-distilled`) and check the active/enabled state of each discovered Skill.
3. Apply the execution-time heuristic that heartbeat records and processing cursors are lifecycle files, not Skill products — classify them that way only when such files are actually observed. Note that this classification is a heuristic from the source turn; the underlying filesystem state (empty directory, absent registry) was not independently verified in that episode.
4. Report the distilled Skills actually present and active, or state that none exist when none are found. Include the observation time. Never hard-code counts or names from the episode.

## Boundaries
- Covers only inventory/status reporting of distilled Skills in direct answer to the user's question. It does not create, modify, or delete distillation files or registries.
- Not for correcting or iterating on an in-progress distillation task.
- Findings are live at execution time only; do not carry forward the source episode's conclusion that no distilled Skills exist.

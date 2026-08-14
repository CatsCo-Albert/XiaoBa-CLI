---
name: "explain-skill-accumulation-status"
description: "Answer questions about whether the assistant has '沉淀' (accumulated) its own Skills by honestly distinguishing currently loaded, directly callable platform-preset Skills from self-built/accumulated Skills, without overclaiming permanence or hard-coding episode-specific counts."
user-invocable: true
x-xiaoba-capability-handle: "cap_9c5f69e445b54469ae9aebce2f61dc27"
x-xiaoba-transition-id: "transition-9b8ce7a2-e502-4924-8f10-bfe8e28d9d62"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:3ae1e756:settlement-2026-07-31T09:44:16.644Z"
---

# Explain Skill Accumulation Status

## Purpose
Answer a user's question about whether the assistant has "沉淀" (accumulated/distilled) its own Skills — for example, "你没有沉淀skills吗" — with an honest, bounded account of the current Skill state.

## Trigger
Use when the user asks whether the assistant has accumulated or self-built its own Skills, or asks about the difference between currently loaded Skills and Skills the assistant personally created.

## Guidance
1. Clearly distinguish between:
   - Skills that are currently loaded and directly callable (typically platform-preset capabilities), and
   - Skills the assistant has personally built/accumulated by encapsulating its own experience.
2. If no personally built Skills exist, say so plainly. Do not claim permanent self-accumulation that does not reflect the current state.
3. If a count or list of currently available Skills is relevant, determine it from the current execution-time state (for example, the authoritative current Skill Registry / loaded Skill inventory) at the moment of answering, and note the observation time. Never hard-code counts or names from a past conversation.
4. If the user means "沉淀" as encapsulating experience into new Skills, acknowledge that this can be done according to their workflow, without promising a specific outcome.

## Boundaries
- Applies only to questions about the assistant's own Skill accumulation/status. Do not extend to arbitrary capability questions, other users' Skills, or general inventory tasks.
- Do not assert a fixed number of loaded Skills (such as "5") or specific Skill names unless verified from the current execution-time state.
- Do not imply permanent self-built Skills when the current state only shows platform-preset loaded Skills.

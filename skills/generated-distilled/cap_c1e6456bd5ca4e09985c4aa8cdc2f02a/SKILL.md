---
name: "background-subagent-result-briefing"
description: "Decide whether and how to briefly supplement the user when batch-returned background sub-agent results complete a user-cared item: reply concisely, do not recite internal process, and point to the current forward status when no new findings were returned."
user-invocable: true
x-xiaoba-capability-handle: "cap_c1e6456bd5ca4e09985c4aa8cdc2f02a"
x-xiaoba-transition-id: "transition-5bdead1c-215f-407e-9d62-e2c806e77c7d"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#turn-5:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#turn-5:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#episode-episode:5:54a807a3:settlement-2026-07-31T06:11:28.857Z"
---

# Background Subagent Result Briefing

## Purpose
When batch-returned background sub-agent completion results arrive that the user did not explicitly wait for, decide whether to send the user a brief supplementary reply. If replying, keep it short: state only what the outcome means for the user, and never recite the internal process item by item (不要逐条复述内部过程).

## Trigger
- A batch of background sub-agent results has been returned (e.g., "后台子任务已回传：N 条已完成").
- The user did not explicitly wait for these results but may want a one-line supplement.

## Decision rule
1. If a result completed a user-cared background item, reply with a brief statement of that outcome.
2. If a result adds no new value, no reply is required.
3. Never recite internal process details (sub-agent IDs, round budgets, compression notes) unless they change the user-relevant outcome.

## When results contain no new executable findings
When a background sub-agent concluded (e.g., reached its round budget) and returned no new executable finding, the brief reply should:
- state that the background review concluded with no new executable findings; and
- point to the authoritative current forward status as evidenced in the conversation (e.g., a specific PR awaiting review).

Evidence example: "后台审查已收束，但没有回传新的可执行发现。当前仍以 PR #280 等待审核为准。"

Episode-specific identifiers (e.g., PR #280, sub-agent IDs) are examples only — do not hard-code them as reusable defaults; use the identifiers current in the conversation.

## If more detail is needed
Before acting on compressed sub-agent output, retrieve the sub-agent's full result (e.g., check_subagent) and then read the specific files or a narrower scope as needed. Do not fabricate findings beyond what was returned.

## Boundaries
- Apply only to batch-returned background sub-agent completion results with a reply/no-reply decision.
- Do not generalize to arbitrary report writing, meeting notes, transcripts, or general agent orchestration.
- Do not inherit access or permissions from the episode; use only the results already returned.
- Do not copy lifecycle words (settled/eligible/episode/candidate) into user-facing naming.

## Evidence
- User intent: brief supplement decision rule and "do not recite internal process" instruction — `/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#turn-5:user-intent`
- Assistant response (status-only reply when no new findings) — `/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#turn-5:assistant-response`
- Settlement (eligible, no contradiction observed in this bundle) — `/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#episode-episode:5:54a807a3:settlement-2026-07-31T06:11:28.857Z`

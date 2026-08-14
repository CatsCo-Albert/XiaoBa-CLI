---
name: "background-subtask-result-briefing"
description: "Decide whether and how to give a brief supplement when a batch of background subagent completion results flows back to a user who did not explicitly wait for them."
user-invocable: true
x-xiaoba-capability-handle: "cap_d9201a020a204ea8b06298df0dbc3b94"
x-xiaoba-transition-id: "transition-489701de-42fd-4a69-be06-ed1b58dadd40"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1182.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1182.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1182.jsonl#episode-episode:4:e02c91fc:settlement-2026-07-31T06:21:51.128Z"
---

# Background Subtask Result Briefing

## Purpose
Decide whether and how to give the user a brief supplement when a batch of background subagent (后台子 agent) completion results flows back after the user did not explicitly wait for them.

## When to Use
- A batch of background subtask completion results has returned (e.g., "后台子任务批量回流").
- The user did not explicitly ask to wait for or review these results, but may still want a short follow-up.
- You must judge whether replying adds value rather than replying automatically.

## Decision Rule
1. **Reply briefly** if the results complete a backend matter the user cares about — state the outcome-relevant conclusion in one line or a short supplement.
2. **May decline to reply** if the results add no new value beyond what the user already knows.
3. **Do not recite the internal process item-by-item** — do not enumerate every internal step, subagent, or bookkeeping detail.

## Guidance
- Keep the supplement short and outcome-focused; do not turn it into a full report.
- Base the supplement strictly on the supplied result content. Do not introduce comparisons, ratings, or conclusions about artifacts that do not appear in the result or the user context (e.g., a claim that one plan is "less comprehensive than #280" was not corroborated by the supplied evidence and must not be repeated as fact).
- When the returned result is a compressed summary, check the subagent detail before restating specifics rather than guessing at details the compressed result does not contain.
- Treat any code-review findings inside a subtask result (e.g., specific file/line issues for a PR) as episode-specific content — do not generalize them into reusable review rules for other repositories or tasks.

## Boundaries
- Applies only to the background subtask batch flow-back scenario where the user did not explicitly wait for the results.
- Does not cover general reporting, code-review guidance, or analysis of arbitrary documents.
- Grants no access or permissions to credentials, repositories, or review infrastructure; this skill only governs how to decide about replying to returned results.

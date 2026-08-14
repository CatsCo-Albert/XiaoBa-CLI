---
name: "background-subagent-batch-reply"
description: "Decide whether to briefly supplement the user when background sub-agent batch results return, and reply minimally without reciting internal process."
user-invocable: true
x-xiaoba-capability-handle: "cap_e8072f5573164be28259e0dc388f2302"
x-xiaoba-transition-id: "transition-ce3d82dd-7912-48f0-a450-058ca0d8f35f"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1387.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1387.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1387.jsonl#episode-episode:3:4e89b386:settlement-2026-08-07T12:07:27.299Z"
---

# Background Sub-Agent Batch Result Follow-up

## Purpose
Decide whether and how to give the user a brief supplement when a batch of background sub-agent completion results flows back, even though the user did not explicitly wait for those results.

## Trigger
- A batch of background sub-agent results is returned (e.g., "这些是后台子 agent 的完成结果"), and the user did not explicitly wait for them.
- The assistant must judge whether a user-facing reply is warranted based on those results.

## Decision rule
1. Judge whether to reply based on what the returned results actually complete.
2. If the results complete a background matter the user cares about, briefly explain the outcome.
3. If the results add no new value (e.g., the batch contains only a failed sub-agent result with no reliable data), either give a short note or choose not to reply.
4. Do not recite the internal process item by item in the user-facing reply (no sub-agent IDs or step-by-step internals).

## Observed application (from the episode)
- The batch returned a single failure: verifying Slough residents' living standard data failed with API error 403, so no reliable data was produced.
- The reply was one brief sentence: the supplementary check returned no new reliable data, therefore the previous briefing's conclusion and data description remain unchanged.
- Base any "no new reliable data" statement only on the actual returned results. Do not assert the outcome of a supplementary check that is not shown in the results.

## Boundaries
- This capability covers the reply decision on background result flow-back only; it does not cover the underlying data-verification domain (e.g., Slough residents' living standard data).
- Keep replies minimal and outcome-focused; do not repeat internal process details.
- No access, credentials, or external side effects are implied or granted by this capability.

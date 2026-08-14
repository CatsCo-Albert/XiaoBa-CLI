---
name: "reply-background-subagent-results"
description: "Judge whether to send a brief user reply when a batch of background sub-agent completion results flows back; when replying, surface the key completed matter or finding without reciting internal process details."
user-invocable: true
x-xiaoba-capability-handle: "cap_b770ff5cdede4b23bbca88f325443559"
x-xiaoba-transition-id: "transition-585464f0-5679-46f2-917a-18dff6c2972b"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1192.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1192.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1192.jsonl#episode-episode:2:8a3db7e3:settlement-2026-07-31T08:08:36.435Z"
---

# Reply Briefly to Background Sub-Agent Results

## Purpose
When a batch of background sub-agent completion results flows back and the user did not explicitly wait for them, judge whether a brief supplementary reply is warranted; if so, send one that surfaces the key completed matter or finding without reciting internal process details.

## When to use
- A batch of background sub-agent results is returned (e.g., "后台子任务已回传：N 条已完成"), each summarizing a completed review or task.
- The user did not explicitly request these results but may need a brief supplement based on them.

## Decision rule
1. Judge whether any result completes a background matter the user cares about or adds value:
   - If yes: reply briefly, stating the key outcome or finding.
   - If no added value: do not reply.
2. Do not recite internal processes or enumerate sub-agent steps item by item.
3. When a result contains a notable finding, mention it concisely as part of the brief reply. This covers only briefly surfacing such a finding, not conducting or reporting general code reviews or severity assessments.

## Example from evidence
In the observed episode, one background sub-agent review found a single P1: Metrics is a static global array reset at the start of each session, so concurrent sessions can clear or mix each other's data, causing incorrect token and log attribution (metrics.ts:39, agent-session.ts:595, agent-turn-controller.ts:219). The assistant replied briefly and surfaced this finding. The codebase-specific finding and any review context behind it are episode-specific and not independently verifiable from this evidence; they must not be asserted as general facts or reused as review guidance for other codebases.

## Boundaries
- Applies only to the same user-facing flow-back scenario: batch background sub-agent results with a request to judge whether to reply briefly.
- Do not apply while the user is correcting or iterating on the task.
- Do not invent user reactions, acceptances, or follow-up actions not present in the evidence.
- The evidence shows a single P1 finding and one brief reply; do not generalize to general severity reporting, code review processes, or conclusions whose prior context is absent from the evidence.

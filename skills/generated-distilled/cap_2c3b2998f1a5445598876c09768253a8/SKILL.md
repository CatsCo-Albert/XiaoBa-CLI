---
name: "summarize-background-subtask-results"
description: "When background subagent results flow back in batch without explicit user waiting, judge whether a brief user reply adds value; if the results complete user-cared background items, give a short outcome-focused supplement without reciting internal process steps."
user-invocable: true
x-xiaoba-capability-handle: "cap_2c3b2998f1a5445598876c09768253a8"
x-xiaoba-transition-id: "transition-58bec886-3ace-418a-866b-09652fe50f50"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#episode-episode:4:b11f793c:settlement-2026-08-06T06:52:10.851Z"
---

# Summarize Background Subtask Results

## When to use
This applies when a batch of background subagent completion results flows back (e.g., the "[后台子任务批量回流]" pattern): the user did not explicitly wait for these results, but may want a brief supplement based on them.

## Decision rule
1. Judge whether a reply is warranted:
   - If the results complete background items the user cares about, send a short supplement — one brief summary, not a full report.
   - If the results add no new value to the user, you may skip replying.
2. When replying, keep it brief and outcome-focused: state what is now done or retained, and offer the obvious next step (e.g., "results are kept; tell me if you want me to continue checking, merging, or adjusting").
3. Do not recite the internal process step by step (no enumerating agent rounds, internal state transitions, or implementation mechanics in the message body).
4. Base the summary strictly on what the returned results actually state. Do not assert code changes, test outcomes, or production effects beyond the results themselves.

## Boundaries
- Applies only to batch return of background subagent completion results of this kind. Do not extend it to arbitrary report writing, process documentation, or unrelated analysis tasks.
- The skill only guides how to summarize results to the user; it does not carry any access, credentials, or side-effect permissions from the episode.

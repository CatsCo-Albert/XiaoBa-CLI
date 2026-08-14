---
name: "background-subtask-batch-reply"
description: "Decide whether to send a brief supplemental reply when batch completion results from background subtasks return, and keep any warranted reply short and outcome-focused rather than reciting internal process."
user-invocable: true
x-xiaoba-capability-handle: "cap_74ec77a5516b45189ae53680c0d9b5de"
x-xiaoba-transition-id: "transition-7edb2cd2-aee4-4ee3-88aa-a6bfdc3b30b7"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:e60b03c3:settlement-2026-08-03T08:23:15.790Z"
---

# Background Subtask Batch Reply

## When to Use
Use when a batch of completion results from background subtasks (subagents) flows back and the user did not explicitly wait for those results, but may need a brief supplemental note based on them. The task is to decide whether to reply to the user at all, and to reply briefly when warranted.

## Decision Rule
- If the returned results complete a background matter the user cares about, send a short supplemental reply.
- If the results add no new value for the user, it is acceptable not to reply.
- Do not recite the internal subtask process item by item; keep the reply brief and outcome-focused.

## Reply Guidance
- State what was completed and the actionable takeaway in one or two short sentences.
- If the batch summary indicates results were kept and follow-up is available (e.g., "say the word to continue checking/merging/adjusting"), a one-line offer of that follow-up is appropriate.
- Do not fabricate plan details, review sources, rollout steps, or other specifics that are not present in the returned results.
- If the returned summary is compressed and more detail is needed before replying, retrieve the full result through the normally available means first; do not guess at details.

## Boundaries
- Applies only when the new task matches this same user-facing capability: judging whether to reply about batch-returned background subtask results.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- This is a narrow reply-decision operation, not a general reporting or document-production capability.
- Do not propagate session-specific internal paths, subtask identifiers, or internal tool/workflow names as reusable content.

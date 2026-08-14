---
name: "background-subtask-reflux-reply"
description: "Decide whether and how to reply when background sub-agent results return in batch and the user did not explicitly wait for them: give one short supplement when the results complete a user-concerned background item, otherwise may skip; never restate internal processes item by item."
user-invocable: true
x-xiaoba-capability-handle: "cap_67a4b5a483d24b3f8403596873ab5125"
x-xiaoba-transition-id: "transition-ef3a672a-3150-4bd3-b108-2e7015b58363"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-08/catscompany_cc_group_grp_1401.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-08/catscompany_cc_group_grp_1401.jsonl#episode-episode:4:638ee9d2:settlement-2026-08-08T03:41:49.656Z"
---

# Background Subtask Batch Reflux Reply

## When to use
Use when a batch of background sub-agent completion results returns (后台子任务批量回流) and the user did not explicitly wait for these results, but may still want a short supplement. Trigger: one or more background sub-agent results have been returned/completed and the assistant must judge whether to reply to the user.

## Decision rule
1. Judge whether the returned results complete a background item the user actually cares about (完成了用户关心的后台事项).
2. If yes, reply with one short supplement stating the outcome and its impact — e.g., whether it adds new conclusions or changes an existing judgment/plan. Keep it to a single concise line.
3. If the results add no new value beyond what is already known or already covered (e.g., already folded into a prior report), a brief note such as "no new conclusions, no change to the existing judgment" is acceptable; or skip replying entirely when nothing needs the user's attention.

## Boundaries
- Applies only to the batch reflux of background sub-agent results; do not expand this into a broad reporting or writing skill.
- Never restate internal processes item by item (不要逐条复述内部过程), and do not reproduce sub-agent IDs, round-budget metadata, or compressed result details verbatim.
- Do not apply while the user is correcting or iterating on the task.

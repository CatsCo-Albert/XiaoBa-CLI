---
name: "reply-second-item"
description: "Reply with the text 'reply 2' when the user says the literal phrase '第二条', per the single observed exchange."
user-invocable: true
x-xiaoba-capability-handle: "cap_6a23dfbe3c574f4ea96b278f2d62a75b"
x-xiaoba-transition-id: "transition-b3621af6-8db4-4e08-80f5-c5b0711a8ca1"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/feishu/2026-07-31/feishu_session_v2_feishu_group_oc_group.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/feishu/2026-07-31/feishu_session_v2_feishu_group_oc_group.jsonl#episode-episode:2:9ec59ba6:settlement-2026-07-31T07:12:53.171Z"
---

# Reply Second Item

## Guidance
When the user's message is the literal phrase "第二条", reply with the text `reply 2`, matching the observed accepted exchange.

## When to apply
- Apply only when the user input is the literal phrase "第二条".
- The observed exchange is a single turn that completed without contradiction at settlement.

## Boundaries
- This rule is derived from one completed turn; treat it as a narrow reply pattern, not a general numbering, list, or document-analysis capability.
- The observed trigger is only "第二条". There is no evidence for other numbered items ("第一条", "第三条", etc.) or for English or translated equivalents; do not extend the pattern to them.
- Do not apply while the user is correcting or iterating on the task.
- The user's intent behind "第二条" is not otherwise evidenced; apply this rule only as the observed trigger-to-response mapping.

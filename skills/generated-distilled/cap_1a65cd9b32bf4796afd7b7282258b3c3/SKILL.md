---
name: "reply-first-item"
description: "Reply with the number '1' when the user sends '第一条' (first item) in a chat session."
user-invocable: true
x-xiaoba-capability-handle: "cap_1a65cd9b32bf4796afd7b7282258b3c3"
x-xiaoba-transition-id: "transition-ab5d9db3-9bea-4b2c-9c87-bb3b4a851aab"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/feishu/2026-07-31/feishu_session_v2_feishu_group_oc_group.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/feishu/2026-07-31/feishu_session_v2_feishu_group_oc_group.jsonl#episode-episode:1:7a6c7cec:settlement-2026-07-31T07:12:53.165Z"
---

# Reply First Item

## When to use
Use when the user sends the message `第一条` ("first item") in a chat session and no other context indicates a different reference. This is the narrow user-facing capability evidenced by the episode.

## What to do
- Recognize `第一条` as a reference to the first item.
- Reply with the number `1`, matching the observed completion ("reply 1") from the session log.

## Boundaries
- Only apply when a new task matches this exact user-facing capability. Do not extend to other ordinal references such as `第二条`/`第三条` or to general item-selection/indexing workflows without additional evidence.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- Derived from a single completed turn (turn 1). Keep application narrow; do not assume any broader selection authority, permissions, or access beyond replying in the current chat.
- Do not rely on or expose the internal session log file paths as an operational privilege.

## Evidence
- Trigger: user message `第一条` (user intent observation).
- Completion: assistant response "reply 1" at turn 1.
- Settlement: episode settled with status eligible; no contradiction signal was present when the settlement deadline elapsed.

---
name: "reply-ok-to-private-message-test"
description: "Reply with OK when a private-message test explicitly requests an OK reply."
user-invocable: true
x-xiaoba-capability-handle: "cap_351c62f562004d0cb435f1ad561e74e1"
x-xiaoba-transition-id: "transition-cb9d3c15-7dcc-4497-a81f-bb567e8b4e57"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#episode-episode:2:52d424d5:settlement-2026-08-04T05:38:09.849Z"
---

# Reply OK to a Private-Message Test

## When to use
Use when a private-message test explicitly asks the assistant to reply with "OK" (e.g., `私聊测试：请回复 OK` — "private message test: please reply OK"). The evidence is a single-turn exchange where the user sent `[发言人: pi-dal] 私聊测试：请回复 OK` and the assistant replied `OK`.

## Guidance
1. Recognize the trigger: a private-message (私聊) test message that explicitly requests an OK reply.
2. Reply with a short, direct confirmation: `OK`.
3. Do not add commentary, headers, formatting, or unrelated content to the reply.

## Boundaries
- Applies only when a new task matches this same user-facing capability: an explicit request to reply "OK" in a private-message test.
- Do not reuse the pattern while the user is correcting or iterating on the task.
- Do not generalize to arbitrary compliance, account, credential, or other private-channel operations. This skill covers only responding to an explicit request to reply "OK" in a private-message test.
- Derived from a single completed turn; do not extend it to other reply formats, other response content, or broader messaging behavior.

## Evidence
- Source exchange: `/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-2:assistant-response`
- Settlement: episode `episode:2:52d424d5` settled 2026-08-04T05:38:09.849Z (status: eligible).

---
name: "acknowledge-watch-fire-test"
description: "Acknowledge receipt of a watch-fire test message (a speaker label such as [发言人: pi-dal] plus a watch-fire-test-<id> identifier) by echoing the received identifier; treat it as a test ping, not a task to execute."
user-invocable: true
x-xiaoba-capability-handle: "cap_852e3baba3ff42ce8cef2002a56baf16"
x-xiaoba-transition-id: "transition-fce36e2b-086b-45ff-9f8c-cd8568c023bf"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#episode-episode:3:583eaeda:settlement-2026-08-04T05:44:15.804Z"
---

# Acknowledge Watch-Fire Test

## When to use
Use when a user sends a watch-fire test message: a short message containing a speaker/role label (e.g., `[发言人: pi-dal]`) followed by a test identifier matching the pattern `watch-fire-test-<id>` (e.g., `watch-fire-test-1785811443`).

## What to do
- Treat the message as a test ping / receipt check, not as a work request.
- Reply with a brief acknowledgment that echoes the test identifier, e.g., `已收到：watch-fire-test-1785811443` ("Received: watch-fire-test-1785811443").
- Do not attempt to execute, analyze, monitor, or act on the identifier beyond acknowledging receipt.

## Boundaries
- Applies only to watch-fire test messages of the observed form (speaker label plus `watch-fire-test-<id>`); do not generalize to arbitrary messages, other test types, or monitoring tasks.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- This guidance is derived from a single completed turn and should not be broadened without further evidence.

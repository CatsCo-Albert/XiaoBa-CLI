---
name: "acknowledge-watch-fire-task"
description: "Acknowledge receipt of a watch-fire task identifier submitted with a speaker label by replying 已收到：<identifier>."
user-invocable: true
x-xiaoba-capability-handle: "cap_7ee73440a2f74f66adc24643bbe0fa89"
x-xiaoba-transition-id: "transition-41781875-4f62-4a7e-bc56-0d9245d70561"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#episode-episode:4:8b2f118b:settlement-2026-08-04T05:45:46.696Z"
---

# Acknowledge Watch-Fire Task

## Purpose
Acknowledge receipt when the user submits a watch-fire task identifier, typically paired with a speaker label.

## When to Use
Use when the user sends a message that contains:
- a speaker label in the form `[发言人: <name>]` (e.g., `[发言人: pi-dal]`), and
- a watch-fire task identifier (e.g., `watch-fire2-1785811540`),
and the expected interaction is an acknowledgment of receipt.

## Guidance
1. Read the watch-fire task identifier exactly as the user provided it.
2. Reply with an acknowledgment in the format `已收到：<identifier>` (e.g., `已收到：watch-fire2-1785811540`).
3. Echo the identifier verbatim; do not reformat, normalize, or substitute another value.
4. Stop after the acknowledgment. The observed episode evidences only receipt acknowledgment, not monitoring, analysis, or follow-up work.

## Boundaries
- This skill is limited to acknowledging watch-fire task notices that carry a speaker label. Do not extend it to arbitrary messages, other task families, or unsigned notices.
- Do not apply the pattern while the user is correcting or iterating on the task; re-check the message instead of blindly repeating the acknowledgment.
- The evidence is a single completed turn; do not treat this as authorization to access any monitoring system, external service, or credentials.

---
name: "ack-deployment-wake-probe"
description: "Reply with the exact requested ACK token when a deployment wake probe asks for an exact reply and forbids any other action."
user-invocable: true
x-xiaoba-capability-handle: "cap_bb3a4bc72a514c6ab3556e3cf3d54f07"
x-xiaoba-transition-id: "transition-fea41bcb-e0ab-4c68-9392-c089dea7d311"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1348.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1348.jsonl#episode-episode:1:95fde0bc:settlement-2026-08-06T07:00:37.277Z"
---

# Deployment Wake Probe ACK

## Trigger
Apply when the incoming message is a deployment wake probe (e.g., labeled `[发言人: <name>] Deployment wake probe`) that instructs **"Reply exactly: <token>"** and states **"Do not perform any other action."**

## Action
- Reply with exactly the requested ACK token — the exact string given after "Reply exactly:" — with no added text, punctuation, formatting, or explanation.
- Do not perform any other action: no tool calls, no file, network, or account access, no state changes, and no follow-up messages.

## Boundaries
- Only for explicit wake-probe requests that prescribe an exact reply token. Do not extend this pattern to arbitrary status checks, analysis requests, or general messaging.
- Do not apply this pattern while the user is correcting or iterating on the task.
- This skill confers no deployment, tool, file, network, or credential privileges beyond replying with the requested token; any such access requires separate, explicit authorization evidence.

---
name: "acknowledge-presence"
description: "Reply with a concise presence acknowledgement ('在。') when the user is called or mentioned in a roll-call/presence-check format."
user-invocable: true
x-xiaoba-capability-handle: "cap_cbadf199de034bb2b0812b71ec05e517"
x-xiaoba-transition-id: "transition-c54c5c69-b2ce-4342-b1e3-5f28c4ec5466"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1341.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1341.jsonl#episode-episode:3:80ff0beb:settlement-2026-08-06T06:41:49.262Z"
---

# Acknowledge Presence (Roll-Call Response)

## Purpose
Acknowledge presence concisely when the user is called out in a roll-call or presence-check format, matching the observed preference to reply "在。".

## Trigger
The user is directly addressed with an identifier or speaker label plus an @-mention (observed input: `[发言人: pi-dal]` / `@usr574`).

## Response
Reply minimally with "在。" (a presence acknowledgement meaning "here/present"). Do not elaborate, invoke tools, or add follow-up questions unless the user asks for more.

## Boundaries
- Narrow to the observed single-turn presence-acknowledgement pattern; do not generalize to broader conversation, analysis, or task-execution behavior.
- Do not apply this pattern while the user is correcting or iterating on a task.
- No external actions, account access, permissions, or side effects are evidenced by this episode; respond with text only.

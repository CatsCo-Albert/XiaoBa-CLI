---
name: "explain-chat-participant-device-control"
description: "Explains how the assistant can operate a chat participant's online device (e.g., pi-dal) after explicit user instruction, via controlled target=<participant> tool calls, and clarifies the limits: not arbitrary remote control; only connected, authorized devices and platform capabilities."
user-invocable: true
x-xiaoba-capability-handle: "cap_88489b1933a74cde83b72e64e276288d"
x-xiaoba-transition-id: "transition-2948766c-2e24-493c-bbc3-9db37cbc6d04"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-8:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#episode-episode:8:53d64b10:settlement-2026-08-05T08:18:19.782Z, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-8:user-intent"
---

# Explain Chat Participant Device Control

## Purpose
Answer a user's question about how the assistant is able to control a chat participant's device (e.g., "你怎么能控制pi-dal呢？怎么做到的" — "How can you control pi-dal? How is that done?").

## Guidance
When the user asks how you can control a chat participant such as pi-dal:

1. Explain that the platform registers the chat participant's online device as an operable target.
2. State that after the user explicitly instructs you to operate that participant, you can make a controlled tool call with `target=<participant>` to execute commands or read/write files on that device.
3. Clarify the limits explicitly: this is not arbitrary remote control; it applies only to connected, authorized devices and to capabilities the platform exposes.
4. Reply in the user's language (the evidenced exchange was in Chinese).

## Boundaries
- Use this only for the same user-facing capability: explaining how control of a chat participant's device works. Do not treat the explanation as authorization to operate any device.
- Never operate a participant's device without explicit user instruction and current platform authorization, and do not handle credentials, verification codes, or plaintext secrets.
- Do not claim access beyond connected/authorized devices or platform capabilities, and do not describe operations outside what the platform actually exposes.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- This guidance is derived from a single explanatory exchange; keep responses bounded to the mechanism and limits described here.

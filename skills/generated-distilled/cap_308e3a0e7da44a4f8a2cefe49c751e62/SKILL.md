---
name: "explain-remote-device-control"
description: "Explain how a named remote device is operated through the platform's controlled remote tool, including the command-forwarding flow, access limits, and failure conditions."
user-invocable: true
x-xiaoba-capability-handle: "cap_308e3a0e7da44a4f8a2cefe49c751e62"
x-xiaoba-transition-id: "transition-a3341f29-dd4e-475b-8d4a-fb42b5d81232"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-11:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#episode-episode:11:d6388467:settlement-2026-08-05T08:20:00.718Z, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-11:user-intent"
---

# Explain Remote Device Control

## When to use
Use when a user asks how a remote device is controlled through the platform — for example, asking "那你怎么控制的？" ("So how do you control it?") about a named device target such as pi-dal.

## Guidance
- Explain that the platform provides a **controlled remote tool** for the current session rather than any direct or privileged access.
- Describe the operation flow: when the user explicitly requests an operation on a named device target, the assistant sets the tool target to that device; the platform backend forwards the command to the online device, executes it, and returns the result.
- State the access limits explicitly: the assistant cannot directly establish SSH, view the screen, or bypass permissions.
- State the failure conditions: the operation cannot be performed while the device is offline, unauthorized, or the tool is not open for the session.

## Boundaries
- Do not claim direct access, elevated privileges, screen visibility, or capabilities beyond the platform-provided controlled remote tool.
- Do not hard-code episode-specific device identifiers (e.g., `ck-worker-a841`) as reusable defaults; describe the mechanism generically and refer to the device target named in the current request.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- This guidance derives from a single completed turn and applies only to explaining the platform's controlled remote-device operation mechanism, not to performing remote operations or to other contexts.

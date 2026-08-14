---
name: "direct-opencli"
description: "When the user instructs to directly use opencli (直接opencli), switch the ongoing operation to the opencli CLI instead of alternative tools or delivery paths, while requiring explicit current authorization for any authentication step and never handling verification codes or credentials."
user-invocable: true
x-xiaoba-capability-handle: "cap_a66c02e6bb0b4addb1d72e711005b4ad"
x-xiaoba-transition-id: "transition-339b4f55-52b3-4d97-aa51-2c9373a23ddc"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#episode-episode:5:031e9447:settlement-2026-07-30T08:50:15.798Z"
---

# Directly Use opencli

## Trigger
Apply when the user explicitly instructs to directly use `opencli` (for example, "直接opencli" / "directly use opencli"), expressing a preference for the opencli CLI as the execution path for the current operation.

## Action
- Switch the ongoing operation to use `opencli` directly rather than alternative tools, wrappers, or delivery paths, as the user requested.
- Continue the operation via opencli until it completes or the user redirects the task.

## Boundaries
- This guidance is based on one completed turn with no tool-call logs and no confirmed final outcome. Treat "directly use opencli" as the user's tooling preference; it is not evidence that any underlying login or authentication succeeded.
- Do not persist, log, echo, or reuse verification codes, credentials, or secrets; handling verification codes is out of scope for this skill.
- Do not inherit the source episode's access, permissions, or login state. Require explicit current authorization and an available login state before performing any authentication action, and do not claim successful login or verified identity unless the user or tool output confirms it.
- Do not apply this pattern while the user is correcting or iterating on the same task.

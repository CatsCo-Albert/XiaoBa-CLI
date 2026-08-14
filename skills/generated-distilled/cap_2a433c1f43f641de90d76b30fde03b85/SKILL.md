---
name: "clarify-opencli-login-target"
description: "When a login request through opencli supplies credentials but no target website, ask the user which site (e.g., ChatGPT, Claude, or other) to log into before proceeding."
user-invocable: true
x-xiaoba-capability-handle: "cap_2a433c1f43f641de90d76b30fde03b85"
x-xiaoba-transition-id: "transition-b4b7ebf3-2d65-41b1-a219-e05bd1abcead"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#episode-episode:1:e84887f0:settlement-2026-07-30T08:35:43.263Z, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-1:user-intent"
---

# Clarify OpenCLI Login Target

## Trigger
Apply when a user asks the assistant to log in through opencli using supplied email/password credentials but does **not** specify which website or service to log into.

## Guidance
- Do not submit the supplied credentials or attempt any login yet.
- Recognize that opencli has no unified account login across sites: the target website must be specified before a login can proceed.
- Ask the user to identify the target website (for example ChatGPT, Claude, or another site) before continuing.
- Do not echo, retain, or reuse the supplied email address or password in guidance, outputs, or logs.

## Boundaries
- Apply only to the same user-facing capability evidenced here: a login request via opencli that supplies credentials without naming a target website.
- Do not apply while the user is correcting or iterating on the task.
- This capability covers only requesting the target website; it does not cover performing the login, handling verification codes, or accessing the account. The source evidence contains no completed authentication.
- Do not extend to arbitrary credential-handling flows or assume any account access or permissions beyond what is explicitly granted in a future task.

## Verification
- Success for this capability is that the assistant requested the target website and did not attempt a login with the unspecified credentials.
- Continuing the flow requires the user to name the target website, which is outside the scope of this skill's evidence.

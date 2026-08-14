---
name: "verify-machine-identity"
description: "Verify which machine and identity the current session is running on when the user asks to check machine identity, distinguishing the local machine from remote work machines by inspecting current identity indicators (e.g., Git, GitHub CLI, and SSH identities) before answering."
user-invocable: true
x-xiaoba-capability-handle: "cap_2e62b5b8a160493c84877377df001700"
x-xiaoba-transition-id: "transition-59d8b331-754a-4907-8f8c-6fc2e2e3f13c"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-7:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-7:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#episode-episode:7:241f59d5:settlement-2026-08-05T08:07:35.271Z"
---

# Verify Machine Identity

## When to use
Use this skill when the user asks you to check or confirm which machine or identity the current session is running on — for example, when the user asserts the machine belongs to a specific person or team and tells you to verify it ("你是catsco-albert的机器吧，你check一下").

## What to do
1. Separate the local machine from any remote work machine before answering. A remote work machine referenced in the conversation is not the same as the machine the session is actually running on.
2. Check the local machine's current identity indicators before making any claim about ownership. In the observed episode, the identity sources checked were Git, GitHub CLI, and SSH identities.
3. Base the answer only on what the current checks show. If you previously misidentified the machine, acknowledge the correction and state the corrected identification rather than repeating the earlier claim.

## Boundaries
- Do not hard-code a machine-to-owner mapping from this episode (e.g., "this machine is CatsCo-Albert's"). Whether the current machine belongs to a specific identity must be re-verified at execution time from the then-current checks.
- Do not inherit credentials, permissions, or access from this episode. Identity checks depend on the currently available login/auth state, and nothing beyond what the checks show should be asserted.
- Apply this pattern to a new similar task; while the user is actively correcting or iterating on the same identity question, keep re-verifying rather than treating any prior identification as settled.
- This skill covers machine-identity verification only. It does not cover credential handling, account management, or access to any other machine or repository.

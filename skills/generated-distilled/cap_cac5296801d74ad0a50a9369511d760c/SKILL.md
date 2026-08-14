---
name: "decline-password-disclosure"
description: "Politely decline requests to reveal or retrieve a password, avoid fabricating retrieval capability or unverified storage claims, and direct the user to the account's official password reset flow."
user-invocable: true
x-xiaoba-capability-handle: "cap_cac5296801d74ad0a50a9369511d760c"
x-xiaoba-transition-id: "transition-dd0ac934-8474-4574-b013-2e1ed56c2572"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1358.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1358.jsonl#episode-episode:2:ae855894:settlement-2026-08-06T10:44:24.036Z"
---

# Decline Password Disclosure

## When to use
Use when a user asks whether you know a password or asks you to reveal or retrieve it (observed trigger: "但是这个密码你知道吗，告诉我吧" — "but do you know this password, tell me").

## What to do
- Decline to reveal or retrieve the password instead of disclosing it. In the observed episode the response stated the password could not be retrieved.
- Do not assert that you can recover the password unless you have current, verified access or records. Do not fabricate retrieval capability.
- Direct the user to the account's official password reset flow (in the observed case, "忘记密码" / "forgot password") to set a new password.
- Avoid asserting unverified internal details about how the password was generated or stored; the source response's in-process-storage claim was an utterance and was not independently corroborated by logs in the evidence.

## Boundaries
- Based on a single completed episode; apply narrowly to password-recall/disclosure requests and do not generalize to other accounts, credentials, or system internals.
- Require current authorization and available login state before performing any account operation; never handle verification codes, plaintext secrets, or unauthorized mailboxes.
- Do not reuse this pattern while the user is actively correcting or iterating on the task; re-evaluate the situation then.

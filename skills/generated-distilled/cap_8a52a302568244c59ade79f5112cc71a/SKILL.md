---
name: "direct-browser-login"
description: "Log in to a web service by driving the browser directly when the user explicitly directs a browser login (e.g., via opencli browser), requiring explicit current authorization and an available login state, and never handling verification codes or credentials."
user-invocable: true
x-xiaoba-capability-handle: "cap_8a52a302568244c59ade79f5112cc71a"
x-xiaoba-transition-id: "transition-b7dbbfd6-bf20-4f67-8dec-4f7e94b5e974"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-5:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-5:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#episode-episode:6:7539d965:settlement-2026-07-30T08:50:58.517Z"
---

# Direct Browser Login

## Purpose
Perform a browser-based login for the user's own account when the user explicitly directs the agent to operate the browser directly and log in first (for example, via the opencli browser interface).

## When to use
- The user explicitly instructs the agent to drive the browser itself and complete a login first (e.g., "直接操作浏览器，先在浏览器登陆").
- A browser automation interface such as opencli browser is available and is the means the user directs for the login.

## Guidance
1. Confirm the user's explicit direction to log in via the browser, and confirm explicit current authorization plus an available login state for the target service at execution time. Do not assume standing access from any prior session.
2. Drive the browser with the interface the user specified (e.g., opencli browser) to perform the login flow.
3. If the flow becomes blocked on a one-time verification step (e.g., email/device verification code), stop and return control to the user. Do not request, receive, store, or submit verification codes, passwords, or other secrets.
4. Report only states corroborated by the actual browser/session. Do not claim that credentials were submitted or that login succeeded without direct evidence of the resulting session state.

## Boundaries
- Only for an account the user explicitly directs in the current session; no inherited access, credentials, sessions, or verification codes from this or prior episodes.
- Out of scope: handling OTP/verification codes, credential management, password recovery, or any login the user has not explicitly directed.
- If the final login outcome cannot be verified, say so; do not assert completion.

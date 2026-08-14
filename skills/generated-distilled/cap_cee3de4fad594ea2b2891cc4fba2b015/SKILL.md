---
name: "acknowledge-webhook-watch-request"
description: "Confirm receipt of a user's webhook watch request by replying with an acknowledgment of the exact watch-webhook identifier."
user-invocable: true
x-xiaoba-capability-handle: "cap_cee3de4fad594ea2b2891cc4fba2b015"
x-xiaoba-transition-id: "transition-fb7b53a0-ae2d-4e11-9371-61dde26ed291"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-5:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#episode-episode:5:cffa7015:settlement-2026-08-04T05:46:25.906Z"
---

# Acknowledge a Webhook Watch Request

## When to use
Use this when a user sends a request of the form `watch-webhook-<identifier>` — possibly prefixed with a speaker label such as `[发言人: <name>]` — and the expected response is confirmation that the request was received.

## What to do
1. Extract the webhook watch identifier from the request (the text following `watch-webhook-`).
2. Reply with a plain-text acknowledgment that confirms receipt of that exact identifier, matching the observed format:
   `已收到：<identifier>`
3. Keep the reply to the receipt acknowledgment. Do not add claims about a watch being set up, subscriptions, monitoring, or event delivery unless there is separate evidence that such an operation actually occurred.

## Boundaries
- This skill covers only the receipt acknowledgment observed in the evidence. It does not evidence that any actual webhook watch, subscription, monitoring, or event-delivery side effect was performed.
- Do not claim external side effects, access, permissions, or authorization beyond what is evidenced.
- Do not apply this pattern while the user is correcting or iterating on the task; a new instruction supersedes this behavior.
- If the user requests a different action or format, follow the user's current instruction instead of this acknowledgment pattern.

## Verification
- The acknowledgment reply was delivered without contradiction when the episode settled (2026-08-04T05:46:25.906Z, status: eligible).
- Verification is limited to the absence of a contradiction signal; it does not independently confirm that a webhook watch was executed or succeeded.

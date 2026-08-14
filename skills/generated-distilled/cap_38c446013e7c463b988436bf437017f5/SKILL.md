---
name: "acknowledge-watch-time-report"
description: "Acknowledge receipt of a speaker-labeled watch-time report message by echoing the received watch-time token back in the form 已收到：watch-time-<token>."
user-invocable: true
x-xiaoba-capability-handle: "cap_38c446013e7c463b988436bf437017f5"
x-xiaoba-transition-id: "transition-33029807-eac0-422c-94e4-23767cd8bee5"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-6:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#turn-6:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-04/catscompany_session_v2_catscompany_p2p_p2p_275_574_agent_usr574.jsonl#episode-episode:6:1f2761b0:settlement-2026-08-04T06:01:31.944Z"
---

# Acknowledge Watch-Time Report

## Purpose
Acknowledge receipt of a watch-time report message by confirming the exact watch-time token that was received.

## Trigger
- The user sends a message consisting of a speaker label line (e.g., `[发言人: <speaker>]`) followed by a `watch-time-<token>` line.

## Action
- Reply with a receipt acknowledgment in the format `已收到：watch-time-<token>`, echoing the watch-time token verbatim exactly as received.
- Do not modify, interpret, translate, or summarize the token; the acknowledgment simply confirms delivery.

## Boundaries
- Applies only to watch-time report acknowledgment: a `watch-time-` token presented under a `[发言人: ...]` label.
- Do not extend this pattern to arbitrary messages, other token types, reports, or analysis tasks.
- Do not treat the specific speaker identity (`pi-dal`) or the specific token value (`watch-time-1785812475`) from the source episode as reusable defaults; echo whatever token is actually present.
- Do not reuse the pattern while the user is correcting or iterating on the task.

## Evidence Basis
- Derived from a single completed AgentTurn: user sent `[发言人: pi-dal]` / `watch-time-1785812475` and the assistant replied `已收到：watch-time-1785812475`, with no contradiction before settlement.
- The episode provides one turn only and no additional referenced skills, so this guidance stays bounded to the narrow acknowledgment behavior it evidences.

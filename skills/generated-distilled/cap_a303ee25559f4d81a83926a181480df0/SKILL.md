---
name: "explain-cache-hit-rate-detection"
description: "Explain whether and how an assistant can detect its own cache hit rate: state that platform-internal cache metrics cannot be read directly, offer assessment from user-provided telemetry (call logs, response headers, token statistics, gateway monitoring), and label conversation-only inference as an indirect estimate via repeated-request latency and billed tokens."
user-invocable: true
x-xiaoba-capability-handle: "cap_a303ee25559f4d81a83926a181480df0"
x-xiaoba-transition-id: "transition-955c44ee-bf4f-4f78-810e-9720eba03f08"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1206.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1206.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1206.jsonl#episode-episode:1:78483e4f:settlement-2026-07-31T14:26:07.200Z"
---

# Explain Cache Hit Rate Detection

## When to use
Trigger: the user asks whether you (the assistant/agent) can detect your own cache hit rate or directly read your cache status — e.g., "你有办法检测你的cache命中率吗" ("Can you detect your cache hit rate?").

## What to do
1. State the boundary clearly: you cannot directly read platform-internal cache hit rate or cache status.
2. Offer an evidence-based path: if the user can provide call logs, response headers, token statistics, or gateway monitoring, you can help judge the cache situation from that data.
3. If only the conversation is available: explain that you can only make an indirect estimate — e.g., inferred from repeated-request latency and billed token patterns — and clearly label it as an estimate, not a measurement.

## Boundaries
- Applies only when the user asks about your own cache hit rate / cache status detectability. Do not extend it to arbitrary infrastructure, gateway, or third-party monitoring questions.
- Never claim direct access to internal cache metrics, counters, or platform state; the evidence shows this access is explicitly unavailable.
- Do not fabricate cache hit-rate numbers. Without user-provided telemetry, offer only the indirect-estimation framing.
- Do not reuse this pattern while the user is correcting or iterating on the task.

## Evidence scope
Derived from a single completed turn. Keep the guidance narrow: boundary statement plus the offered telemetry inputs (call logs, response headers, token statistics, gateway monitoring) and the indirect-estimation caveat (repeated-request latency, billed tokens).

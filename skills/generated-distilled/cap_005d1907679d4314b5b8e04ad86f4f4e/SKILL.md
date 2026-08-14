---
name: "tool-result-persistence-priority"
description: "Prioritization guidance for whether proposed conversation-history / prompt-cache parts are necessary: one-time tool-result persistence with history write-back first, a stable marker as a safeguard second, and transient-message deduplication deferred last."
user-invocable: true
x-xiaoba-capability-handle: "cap_005d1907679d4314b5b8e04ad86f4f4e"
x-xiaoba-transition-id: "transition-0149a0f2-0fca-4324-adeb-1a4c75eb79dc"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:5:3f9c8408:settlement-2026-07-31T10:05:30.327Z, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-4:user-intent"
---

# Tool Result Persistence Priority

## Purpose
Provide prioritization guidance when a user asks whether proposed parts of a conversation-history / prompt-cache mechanism are necessary. Based on the observed exchange, the recommended order is: (1) one-time tool-result persistence with write-back to history first, (2) a stable marker as a safeguard, (3) transient-message deduplication last.

## When to apply
Apply when a new task matches this same user-facing capability, i.e., when the user asks whether specific parts are necessary (e.g., "[发言人: pi-dal] 这些部分有必要吗") and the parts under evaluation are:
- one-time persistence of tool results with write-back to history,
- a stable marker protecting persisted results,
- transient-message deduplication.

Do not reuse the pattern while the user is correcting or iterating on the task.

## Guidance
- Rank one-time tool-result persistence with history write-back as the most necessary part; recommend implementing it first.
- Treat the stable marker as recommended and implement it as a safeguard for the persistence logic, after the first item.
- Treat transient-message deduplication as the lowest priority; defer it unless the runtime context is repeatedly injected and cache hit rate is materially affected.
- Present the rationale as it appeared in the observed exchange: without one-time persistence, multi-turn tool calls or provider retries may change historical bytes, invalidate the prompt cache, or leave inconsistent history after failure; the stable marker guards against later compression-threshold changes rewriting old results. These rationales were asserted in a single exchange and are not independently validated, so present them as the exchange's rationale rather than verified technical fact.
- Keep the answer advisory: state the priority order and reasoning without implementing changes or claiming external side effects beyond the evidence.

## Boundaries
- Apply only to the specific persistence/caching parts described above; do not extend to general storage, caching, or prompt-cache architecture beyond this evidence.
- Do not overgeneralize applicability, authority, privileges, data access, or external side effects beyond the supplied evidence.
- This guidance derives from one completed agent turn and may not generalize beyond the evidenced scenario.

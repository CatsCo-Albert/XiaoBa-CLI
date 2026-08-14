---
name: "summarize-background-subagent-results"
description: "Decide whether and how to reply when a batch of background subagent completion results flows back: send one short supplemental note if the results complete a background matter the user cares about, skip if there is no added value, and do not recite internal processes item by item."
user-invocable: true
x-xiaoba-capability-handle: "cap_a36c447d52cb42578b9c9a2eac42d7f2"
x-xiaoba-transition-id: "transition-1c91ff2b-8605-432e-a9fd-4f5bb69af307"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#turn-9:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#episode-episode:10:c70d21c6:settlement-2026-07-31T08:25:49.395Z, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1187.jsonl#turn-9:user-intent"
---

# Summarize Background Subagent Results

## When to use
Use when a batch of background subagent completion results flows back to you (后台子任务批量回流) and the user did not explicitly wait for these results, but may want a short supplemental note based on them.

## What to do
1. Scan the returned batch summaries and judge whether any result completes a background matter the user cares about.
2. If yes, send one short supplemental reply that states the key new conclusion or verification result relevant to the user's concern. Keep it to a few sentences.
3. If the batch adds no new value, you may skip replying.

## Guidelines
- Reply briefly; a single concise note (one or two sentences) is the observed pattern.
- Base every claim in the reply on the actual returned results; do not invent counts, pass rates, or conclusions that are not present in the results.
- Do not recite the internal process of each subagent item by item (e.g., per-agent audit summaries) in the reply.
- Episode-specific numbers or technical findings (e.g., a test batch count or a cache-behavior conclusion) are facts from that episode, not reusable defaults; restate only what the current results contain.

## Boundaries
- Only applies when a batch of background subagent results flows back for a short supplemental reply.
- Do not apply while the user is correcting or iterating on the task.
- This is a decide-and-summarize pattern for background result batches, not a general reporting capability.

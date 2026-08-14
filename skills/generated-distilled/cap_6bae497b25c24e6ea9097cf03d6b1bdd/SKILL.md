---
name: "check-subagent-before-rereading"
description: "When a subagent returns a compressed result because it hit its round budget, first query the subagent with check_subagent for details, then re-read only the specific files or smaller scopes still needed instead of re-reading the full workspace."
user-invocable: true
x-xiaoba-capability-handle: "cap_6bae497b25c24e6ea9097cf03d6b1bdd"
x-xiaoba-transition-id: "transition-7a6f4589-e306-45ef-a7c4-d49c1ccd2178"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1173.jsonl#episode-episode:3:a8f9f2cc:settlement-2026-07-31T05:58:44.304Z"
---

# Check Subagent Before Re-reading

## When to use
- A background subagent (子agent) reports back with a **compressed result summary** because it reached its round budget (e.g., 12 rounds) and was closed based on already-completed information.
- The compressed result may lack details, and the user notes that more detail can be retrieved on demand.

## What to do
1. Acknowledge the subagent's wrap-up and only restate status you can actually verify from the current exchange.
2. When more details are needed, **first query the subagent with `check_subagent`** using the reported subagent ID, before reading any files.
3. Only after checking the subagent, **re-read the specific files or smaller scopes** still needed for the current step — do not re-read the full workspace or prior context wholesale.
4. Treat the compressed result as **possibly partial**: the subagent was closed at its round budget, so verify completeness before relying on it as final.

## Boundaries
- The pattern applies only to receiving and following up on compressed, budget-limited subagent results; it does not evidence the underlying implementation task itself (e.g., locating context compression / dynamic context injection).
- Do not assert external outcomes (PR submitted, build/tests passing, upstream review pending) as facts — in the source episode these appeared only in the assistant reply with no PR reference, build logs, or review evidence.
- Do not reuse the pattern while the user is correcting or iterating on the same task.

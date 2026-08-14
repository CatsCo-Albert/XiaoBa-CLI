---
name: "background-subtask-brief-reply"
description: "Decide whether and how to send a brief supplementary reply when a batch of background sub-agent results returns: short note if a user-cared background matter is completed, otherwise state no new conclusions or skip — never reciting internal process item by item."
user-invocable: true
x-xiaoba-capability-handle: "cap_83f3f76c391e42e0b1fbfb2d54a8de5d"
x-xiaoba-transition-id: "transition-cb4ba375-90e0-4e8b-814c-7f91e39c75b2"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1341.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1341.jsonl#episode-episode:2:87c9c6e6:settlement-2026-08-06T06:10:37.200Z"
---

# Background Subtask Batch Result Brief Reply

## When to use
Use this skill when a batch of background sub-agent completion results is returned (e.g., a "[后台子任务批量回流]" batch) and the user was not explicitly waiting on those results, but a judgment is needed on whether to send a brief supplementary reply.

## What to do
1. Read the batch summary and the returned sub-agent results. Determine whether any result completes a background matter the user explicitly cared about, or whether the results merely confirm what has already been delivered (e.g., verification already folded into a just-produced report).
2. If the results complete a user-cared background matter: send one short note stating the matter is done, and where the outcome can be found if useful.
3. If the results add no new conclusions beyond what is already in the delivered report: either skip replying (per the user's stated option) or reply with a single brief line, e.g., "后台核验结果已纳入刚才的报告，没有新增结论。" (The background verification results have been incorporated into the report; no new conclusions.)
4. Never recite internal process steps or dump raw sub-agent output item by item.

## Boundaries
- Applies only when results come from background sub-agents that have already run; this skill does not cover re-running the underlying search or analysis.
- The option to skip a reply is per-episode user permission, not a standing privilege.
- If the user is correcting or iterating on the same task, do not reuse this pattern; follow their current instruction instead.
- A sub-agent's "not found" statement is not proof of non-existence when search coverage had gaps; state only what the returned results support.

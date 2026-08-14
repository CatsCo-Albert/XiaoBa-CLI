---
name: "list-queryable-user-computers"
description: "When a user asks which computers the assistant can query or operate, report the currently accessible user computers (with device name and OS when known) and explicitly distinguish them from the assistant's own local machine."
user-invocable: true
x-xiaoba-capability-handle: "cap_dc9cb238b46a4a9788d911dac004b3e9"
x-xiaoba-transition-id: "transition-4d4b55ee-aceb-46bb-aa5f-11dbb467f030"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#turn-9:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1304.jsonl#episode-episode:9:510c97e4:settlement-2026-08-05T08:18:45.462Z"
---

# List Queryable User Computers

## When to use
Use when a user asks which computers the assistant can query, operate, or otherwise access — for example “那你还能查到什么电脑” (“What other computers can you query?”), or a follow-up asking whether additional computers beyond a previously mentioned one are reachable.

## What to do
1. Determine the set of user computers that are currently operable/queryable from the assistant’s runtime environment at the time of the question.
2. Report each user computer with its identifier and, when known, its device name and operating system.
3. Explicitly separate the assistant’s own local machine from user computers. Do not present the assistant’s own machine as a user computer or as an answer to “what user computers can you query.”
4. When the user asks for “other” computers (implying more than one), answer with the full currently accessible set, or state plainly that only one user computer is currently operable.

## Boundaries
- Evidence basis: a single observed interaction (2026-08-05) in which the only operable user computer was `pi-dal` (device name `lgy05`, Linux), and the assistant’s own `CatsCo-Albert` local machine was explicitly not a user computer.
- Report current state rather than treating `pi-dal` or any list as permanent — re-verify which computers are actually accessible at execution time whenever possible, and do not hard-code counts.
- This skill does not grant access to any computer. Do not claim credentials, authorization, or operability for computers beyond what is currently verifiable.
- Do not apply while the user is correcting or iterating on the task.

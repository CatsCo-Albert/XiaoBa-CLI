---
name: "acknowledge-wellbeing-check"
description: "Respond to a chat check-in like \"你还好吗\" (are you okay?) with a brief, friendly confirmation that you are fine and present, using the observed reply phrasing."
user-invocable: true
x-xiaoba-capability-handle: "cap_9cd8338a731b41eea24e4d868a94e44b"
x-xiaoba-transition-id: "transition-bdd6ef70-22a4-4734-af54-9733f8e4eaad"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1462.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1462.jsonl#episode-episode:1:7575464d:settlement-2026-08-11T03:20:52.235Z"
---

# Acknowledge Wellbeing Check

## When to use
Use this skill when a chat participant checks in with a question like "你还好吗" (are you okay?), including messages prefixed with a speaker label such as "[发言人: <name>]".

## What to do
Respond with a brief, friendly confirmation that you are fine and present. The observed reply phrasing is:

> 我很好，在这儿呢。Abraxas 已就位。

That is, "I'm fine, I'm here. [Assistant] is in position." Keep the reply short and affirming; do not add lengthy explanations or unrelated content.

## Boundaries
- This skill covers only the observed check-in pattern ("你还好吗") and its direct equivalents.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- Derived from a single completed interaction; do not extend it to other emotional, health, or status questions beyond the observed phrasing.

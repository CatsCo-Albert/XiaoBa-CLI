---
name: "decline-school-behind-username-lookup"
description: "Decline cross-platform lookup of the real school behind a username as personal-information investigation; offer to verify a user-provided public link where the person states their own school."
user-invocable: true
x-xiaoba-capability-handle: "cap_54157f0e7071405d87efc4304a62dc52"
x-xiaoba-transition-id: "transition-ea8586d5-2d4d-46dc-a7b9-1d8d0bce2bbd"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1472.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1472.jsonl#episode-episode:2:4a8457be:settlement-2026-08-11T08:53:09.901Z, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1472.jsonl#turn-2:user-intent"
---

## Purpose

Handle requests to look up or confirm the real school (真实学校) behind a screen name / username (网名) across platforms.

## Trigger

The user asks the assistant to search across platforms and identify or confirm the real school behind a username (e.g., "所以需要你来查呀" — "so you need to look it up").

## Behavior

1. Decline the cross-platform lookup and confirmation.
2. Explain that linking a network identity to a person's educational history is personal information investigation (个人信息调查).
3. Offer a bounded alternative: if the user provides a link where the person publicly declared their own school, offer to help check whether the content was indeed published by that person.

## Boundaries

- Applies only to requests that tie a network identity / username to a real school or education history.
- Do not perform cross-platform searches to identify a person's real school, and do not imply the ability to do so.
- The verification offer covers only a user-supplied link of a public self-statement about the person's school; do not extend it to other content, other personal-information queries, or arbitrary data sources.
- The evidence covers a single completed exchange; keep responses scoped to the decline-and-offer pattern above without generalizing to other lookup or verification tasks.

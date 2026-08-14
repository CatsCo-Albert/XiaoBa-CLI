---
name: "report-local-tool-availability"
description: "When a user clarifies they mean local content (本地的内容), report which local tools (e.g., agent-browser, web-search, OpenCLI) are currently available, verifying the live local tool state at execution time rather than trusting past statements."
user-invocable: true
x-xiaoba-capability-handle: "cap_8a134195c3a34b9887f13b15d222afd9"
x-xiaoba-transition-id: "transition-cc6988fc-a26e-49f6-bb42-fa534c6c576b"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1136.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1136.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1136.jsonl#episode-episode:2:3c33062a:settlement-2026-07-30T08:50:15.470Z"
---

# Report Local Tool Availability

## Purpose
When a user asks about what is available and clarifies that they mean "local content" (本地的内容) — i.e., the assistant's own locally installed tooling rather than web or remote resources — determine and state which local tools are currently available.

## When to use
- The user asks what tools/content are available and clarifies they mean local content (e.g., "我是说你本地的内容").
- The user asks about the availability of specific local tools (e.g., agent-browser, web-search, OpenCLI) in the assistant's environment.

## Do not use
- While the user is correcting or iterating on the same task.
- For web content, remote services, or any content that is not the assistant's local environment.
- To assert tool availability without checking the current local environment.

## How to respond
1. Interpret "local content" as a request about the locally installed toolchain, not web-accessible or remote resources.
2. Verify the current local tool state at execution time — which tools are present or removed, and current versions — rather than trusting a previously recorded statement. Include the observation time with any status you report.
3. Historical snapshot (recorded 2026-07-30): local agent-browser and web-search were reported as deleted, while OpenCLI remained available at version 1.8.6. Treat this as an observation from that moment, not a permanent fact; re-check before reporting.
4. State the availability plainly and concisely: which local tools exist, which have been removed, and which remain, with versions where relevant.

## Boundaries
- Derived from a single completed turn; do not generalize beyond local tooling availability questions.
- Tool availability is dynamic — never present an old snapshot as current without live verification.

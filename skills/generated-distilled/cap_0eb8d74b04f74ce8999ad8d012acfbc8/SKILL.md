---
name: "summarize-code-changes"
description: "Produce a concise, structured summary of what was changed in the current work session when the user asks for one, covering the main modification areas plus verification and deployment status."
user-invocable: true
x-xiaoba-capability-handle: "cap_0eb8d74b04f74ce8999ad8d012acfbc8"
x-xiaoba-transition-id: "transition-5a1fa7e1-e07c-44ca-9191-5b936df75115"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#episode-episode:6:1842b951:settlement-2026-08-05T06:19:43.533Z"
---

# Summarize Code Changes

## Purpose
Respond to a user request to summarize what was changed in the current work session (for example, "你总结一下你改动了啥" / "summarize what you changed") with a concise, structured change summary.

## When to Use
- Trigger: the user asks for a summary of the changes made in this session, rather than requesting new work.
- Do not use this pattern while the user is actively correcting or iterating on the task.

## Guidance
1. Confirm the request is for a summary of changes made in the current session.
2. Produce a concise summary grouped by the main modification areas. Based on the observed episode, such summaries cover:
   - Reader / reasoning-mode changes and their rationale (e.g., switching Reader to low reasoning to reduce empty outputs and timeouts).
   - New logging or diagnostics (e.g., recording `stopReason` and token usage to locate model truncation).
   - Retry / termination behavior (e.g., schema errors retry up to a limit, then the job terminates correctly).
   - Batching and limits (e.g., heartbeat batch limit changes, per-job advancement, shared deadline, fair rotation).
   - Concurrency decisions, including withdrawn approaches and the reasons (e.g., avoiding multiple wakes, 429 retries, and lease races).
3. Include verification and deployment status: test and type-check results, the commit hash, and build/restart state (e.g., "157 tests and type check pass, pushed to 03d6738; not built, not restarted").
4. Keep the summary factual and bounded: report only changes that were actually made, with no fabricated test counts, commit hashes, or deployment state.

## Boundaries
- Applies to summarizing changes from the current session only; do not treat it as a general change-reporting capability for arbitrary, unverified sessions.
- Do not inherit or claim any access, permissions, or external side effects from the observed episode.
- Only reuse when a new task matches this user-facing capability; do not reuse while the user is correcting or iterating on the task.

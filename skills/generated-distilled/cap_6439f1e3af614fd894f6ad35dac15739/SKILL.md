---
name: "diagnose-subagent-provider-403"
description: "Classify a failed sub-agent result reporting `provider API error (status 403)` as an upstream Provider authorization/access failure rather than a code conclusion, do not present the failed output as analysis, and inspect compressed sub-agent results before re-reading. Verify execution prerequisites per task without inheriting account or worker state from prior episodes."
user-invocable: true
x-xiaoba-capability-handle: "cap_6439f1e3af614fd894f6ad35dac15739"
x-xiaoba-transition-id: "transition-67bd08d6-8fd3-4071-9423-f7ac40629c71"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1358.jsonl#turn-5:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1358.jsonl#episode-episode:5:649127a4:settlement-2026-08-06T11:04:51.531Z"
---

# Diagnose Sub-Agent Provider 403 Failure

## When to apply
Apply when a new task receives a compressed sub-agent result that reports a failed provider-related analysis/implementation task with an API error, specifically `API错误 (403): provider API error (status 403)`.

## Guidance

1. **Classify the cause, do not inherit the failed output.** A `403` from the upstream Provider is an authorization/access failure at the provider level. Treat it as such — it is **not** a substantive conclusion about the code or about the task's subject matter. Do not present the failed sub-agent output as analysis results or findings.

2. **Inspect before re-reading.** The sub-agent result may be compressed. When more detail is needed, first check the sub-agent result (e.g., via `check_subagent`) before re-reading specific files or narrower scopes. Do not re-run or re-read at full breadth on speculation.

3. **Verify prerequisites per task before implementation.** Whether implementation can start depends on the current task's execution prerequisites (e.g., available execution slots, authorization). Confirm them at task time; do not inherit account, worker, or infrastructure state from a prior episode.

## Boundaries

- Applies only when the incoming result matches the evidenced trigger: a failed sub-agent task reporting `provider API error (status 403)`.
- The evidence covers a single turn; the pattern is bounded to this trigger and is not generalized to other failure modes or to arbitrary sub-agent results.
- Does **not** provide an analysis of XiaoBa-CLI's provider architecture or abstraction refactoring boundary — the underlying task failed in the evidence and produced no analysis content.
- Does not grant or assume access to the account, the provider, or execution infrastructure; current authorization must be verified per task.

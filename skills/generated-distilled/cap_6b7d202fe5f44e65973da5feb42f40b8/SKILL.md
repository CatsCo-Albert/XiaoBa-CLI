---
name: "scheduler-wake-limit-speedup"
description: "Perform a safety-constrained speed-up of a wake-based job scheduler: raise the per-wake job limit (observed 4 to 8) while keeping serial execution, max 1 quantum per Job, the shared deadline protection, and an environment-variable rollback to the previous limit."
user-invocable: true
x-xiaoba-capability-handle: "cap_6b7d202fe5f44e65973da5feb42f40b8"
x-xiaoba-transition-id: "transition-5bbe2bfc-8f9c-491f-9b45-7a99dab0f15f"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-05/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:8505d3dc:settlement-2026-08-05T05:31:20.997Z"
---

# Scheduler Wake-Limit Speed-up (safety-constrained)

## When to use
Use when continuing or performing a safety-constrained speed-up of a wake-based job scheduler — specifically, raising the per-wake job limit while preserving serial execution and per-job quantum caps. The observed trigger is a request to continue such a task ("继续啊" / "continue") after a speed-up has been prepared.

## Required context / inputs
- Current per-wake job limit and the target limit (observed: 4 raised to 8).
- Execution mode (observed: serial; do not parallelize wakes).
- Per-Job quantum cap (observed: max 1 quantum per Job).
- Shared deadline protection (observed: 10-minute shared deadline, kept in place).
- Rollback mechanism (observed: environment variable that reverts the limit back to 4).

## Decision rules
1. Keep execution serial; do not enable parallel wake processing.
2. Keep each Job capped at max 1 quantum per wake.
3. Raise the per-wake job limit conservatively (observed pattern: 4 → 8) while leaving the shared deadline protection unchanged.
4. Provide an environment-variable rollback to the previous limit so the change can be reverted without code edits.
5. Do not claim the change is live: until the system is built and restarted, production is not affected. If the build/restart has not happened, state explicitly that the change is not yet active in production.

## Boundaries
- Apply only to the same wake-scheduler speed-up context evidenced here; do not generalize to unrelated schedulers, workloads, or arbitrary "speed up" requests.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- Do not assert specific regression or test counts: the source episode's "157 项回归及类型检查通过" claim is uncorroborated by the evidence and must not be repeated as fact.

## Verification
- Confirm the resulting configuration is internally consistent: serial execution, 1 quantum per Job, raised per-wake limit, intact shared deadline, and an env-var rollback present.
- Confirm whether the change has been built/restarted; if not, clearly report that production is not yet affected.

---
name: "plan-zombie-job-repair"
description: "Produce a three-layer repair plan for stuck/zombie Jobs in a job scheduling system: a state machine terminal-state fix, a scheduling fallback that converges orphaned active Jobs with an alert, and an idempotent data migration with regression tests before restart."
user-invocable: true
x-xiaoba-capability-handle: "cap_6fcc0078cace4f02b6970ec0667e3f8c"
x-xiaoba-transition-id: "transition-2cb54ecd-ebe6-41a2-9167-4ea7a3ce5e6d"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:7dbfa140:settlement-2026-08-06T06:23:41.644Z"
---

# Plan Zombie Job Repair

## When to use
Use this guidance when a user asks how a stuck/zombie job problem in a job scheduling system will be fixed (e.g., the user intent "那你打算怎么修" / "how do you plan to fix it"). The system models jobs with states such as `active`, `runnable`, `retry`, `terminal_failed`, a `nextDueAt` field, leases, and a Reader/quantum processing model. This is a **repair-planning** capability: produce the plan; do not claim the fix was applied or validated.

## Repair plan structure
Propose a three-layer repair:

1. **State machine fix** — When the Reader reaches a termination condition for a Job, immediately mark the whole Job as `terminal_failed` and clear its `nextDueAt`, so subsequent quanta no longer wait on it.
2. **Scheduling fallback** — For any `active` Job that has no `runnable` work, no `retry`, and no valid lease, automatically converge it to a terminal state and raise an alert, so a stuck Job cannot remain active indefinitely.
3. **Data migration** — Lock the database and take a backup, then idempotently repair existing zombie Jobs (the episode involved 36 zombie Jobs); for Jobs that need retry, create a successor Job. Add regression tests before restarting the service, then restart and verify that heartbeats no longer run empty.

## Boundaries
- This guidance is based on a single planning exchange. There is no evidence that the repair was executed, tested, or accepted; do not state that the fixes were applied or that the system was verified after restart.
- Do not hard-code episode-specific counts or job identifiers as universal defaults; treat the number of existing zombie Jobs as data to discover at execution time.
- Do not apply while the user is correcting or iterating on the task.
- Apply only to this type of job-scheduler stuck-job issue; do not extend to arbitrary systems, general outage postmortems, or unrelated infrastructure.
- The plan assumes the team operates the job scheduler and has database access; do not inherit any access, credentials, or permissions from the episode.

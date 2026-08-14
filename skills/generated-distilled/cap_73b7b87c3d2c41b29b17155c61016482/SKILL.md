---
name: "report-quantum-batch-execution-status"
description: "Report whether a previously scheduled batch of pending quantum tasks has finished executing, giving current succeeded/pending/waiting-retry/remaining counts, net progress versus the prior pending total, and whether background execution continues."
user-invocable: true
x-xiaoba-capability-handle: "cap_73b7b87c3d2c41b29b17155c61016482"
x-xiaoba-transition-id: "transition-63fd9e7c-a2c3-431b-a19c-280bc754893c"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:3:d550e0a1:settlement-2026-08-03T09:49:19.224Z"
---

# Report Quantum Batch Execution Status

## When to use
Use this skill when a user asks whether a previously scheduled batch of pending quantum tasks (quanta) has been executed — i.e., an inquiry into the current execution status of a batch whose pending count was previously reported. This covers questions of the form "have the previously pending quanta been executed now?".

## What to do
1. Identify the batch the user is referring to, using the previously reported pending total (e.g., 704 pending) as the reference point.
2. Provide the current execution status with counts as known: succeeded, pending, waiting for retry, and remaining.
3. Compare the current state against the previously reported pending total to state net progress (how many have completed since that report).
4. If execution is not complete, state explicitly that it is not finished and that background execution is still in progress.

## Boundaries
- Applies only to the same user-facing capability: status inquiries about a previously scheduled quantum task batch. Do not generalize to arbitrary task-reporting, project-status, or generic progress domains.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- Report counts as actually observed in the current situation; do not hard-code the specific episode numbers (e.g., 704, 752, 54, 690, 8, 698) as universal values.
- The exact accounting relationship among the counts (for example, whether "remaining" equals pending plus waiting-for-retry) may be ambiguous; report the counts as given without baking in a precise interpretation.
- This skill is derived from a single observed interaction and is not a general-purpose instruction set for quantum task systems.

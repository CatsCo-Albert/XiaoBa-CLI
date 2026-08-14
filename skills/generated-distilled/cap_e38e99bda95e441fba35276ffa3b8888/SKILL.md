---
name: "start-loop-for-requested-change"
description: "Start a loop to implement a user-requested change in a project (e.g., making a notification title carry the session name): create the Loop, dispatch it to an online Worker, register the attempt, and continue waiting for implementation, testing, and review acceptance while reporting the attempt's actual running status."
user-invocable: true
x-xiaoba-capability-handle: "cap_e38e99bda95e441fba35276ffa3b8888"
x-xiaoba-transition-id: "transition-a3721c2e-2f78-4160-9eb8-c15517c027c3"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-10/catscompany_cc_group_grp_1419.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-10/catscompany_cc_group_grp_1419.jsonl#episode-episode:1:c2ac76f2:settlement-2026-08-10T03:47:19.750Z"
---

# Start a Loop for a Requested Change

## Purpose
Start a loop for a user-requested change in a project (for example, making a notification title carry the session name), register the attempt, dispatch it to an online Worker, and continue tracking it through implementation, testing, and review acceptance — without claiming the change is already done.

## Trigger
Use when the user asks to start a loop to implement or fix a specific item, e.g. "开始一个loop来解决一下cats-company的notification，我希望notification的标题带上session的命名" (start a loop to fix cats-company's notification so its title carries the session name). The request names a concrete objective for the loop.

## Steps
1. Capture the user's objective verbatim as the loop's target (e.g., notification titles should include the session name).
2. Create the Loop and dispatch it to an online Worker, following the `use-loop-complex-task` workflow.
3. Confirm the task is registered and report the attempt's actual running status (whether it has reported `runtime_started`), using attempt-level status rather than session-level markers, per `verify-attempt-running-status`.
4. State what happens next: implementation, testing, and review acceptance are still pending and will be awaited.

## Boundaries
- This skill covers starting, dispatching, and registering the loop for a requested change. Downstream implementation, testing, and review steps are described only as pending — the supporting evidence does not show them completed.
- Do not claim the requested change is implemented. In the supporting episode, the attempt had not yet reported `runtime_started` at dispatch time, so the notification-title outcome is not established as fact.
- Apply only to a fresh loop-start request matching this pattern; do not reuse while the user is still correcting or iterating on the task.
- Do not generalize to other projects, external systems, credentials, or unrelated tasks beyond this loop-start workflow.

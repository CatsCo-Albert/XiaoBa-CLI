---
name: "confirm-rebuild-restart-effective"
description: "Confirm whether a rebuild and restart have taken effect by checking the build artifact update time and the running process start time, then report with observed timestamps."
user-invocable: true
x-xiaoba-capability-handle: "cap_1ec1814126c44d56b4cec50965fd87ce"
x-xiaoba-transition-id: "transition-a5f8beee-20c8-4b6a-89f0-ba8b533a013e"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:1:00528176:settlement-2026-08-03T09:27:37.816Z"
---

# Confirm Rebuild and Restart Took Effect

## When to use

Use when a user asks you to check whether a rebuild and/or restart has taken effect after a deployment — for example: "现在应该已经rebuild了，你看看是否如此" ("It should have been rebuilt by now, check whether that's the case").

## What to do

1. Confirm whether the rebuild was completed and took effect, rather than assuming it did.
2. Verify the key build artifact (e.g., the `dist` output) was updated at the expected time and reflects the newly built configuration and logic.
3. Check that the running process was restarted, i.e., its start time aligns with the artifact update time.
4. Report the confirmation with the observed timestamps for both the artifact update and the process start.

## Boundaries

- Confirm only what you can actually observe in the current system state (artifact timestamps, process start time). Do not assert that a rebuild or restart succeeded based on assumption alone.
- Report timestamps explicitly, noting local time vs. timezone and the observation time, when they could be ambiguous.
- Apply only when the task matches this capability. Do not reuse the pattern while the user is correcting or iterating on the task.
- Do not inherit access or permissions from the originating episode; work only with currently authorized access and available system state.
- Keep scope to confirming rebuild/restart effect. Do not extend this to unrelated deployment, configuration, or claims-logic operations not evidenced here.

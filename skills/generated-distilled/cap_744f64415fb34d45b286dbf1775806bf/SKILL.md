---
name: "update-opencli-plugin-catsco"
description: "Update the opencli-plugin-catsco plugin to the target commit and verify it via the standard build, tests, and command validation, then report the outcome."
user-invocable: true
x-xiaoba-capability-handle: "cap_744f64415fb34d45b286dbf1775806bf"
x-xiaoba-transition-id: "transition-23818226-58c6-4763-9f62-1b32d8b93c65"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1342.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1342.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1342.jsonl#episode-episode:1:7aa55ad9:settlement-2026-08-06T06:11:37.539Z"
---

# Update opencli-plugin-catsco

## Purpose
Update the `opencli-plugin-catsco` plugin when the user asks for an update, verify it with the standard build and checks, and report the outcome.

## When to use
- Trigger: the user asks to update `opencli-plugin-catsco` (observed example: "现在更新一下你的opencli-plugin-catsco" / "now update your opencli-plugin-catsco").
- Scope: only this plugin. Do not apply to other plugins, repositories, or general update tasks.

## Steps
1. Identify the target commit for the update. If the user does not specify one, resolve to the appropriate target (in the observed episode the update landed on commit `0100fb7`).
2. Update the plugin to the target commit.
3. Run the standard build for the plugin.
4. Run the test suite and record the results.
5. Run command validation (命令校验) for the plugin's commands and record any errors.
6. Check the repository state (e.g., working tree cleanliness).
7. Report to the user: the commit reached, build status, test results, command-validation errors, repository state, and any newly available commands (in the observed episode, new friend- and group-related commands).

## Reporting guidance
- Report the actual observed results of each check; do not assume or hard-code the episode's specific numbers (67 tests, 21 command validations) as expected values, since only the assistant's summary is available in this evidence.

## Boundaries
- Applies only when a new request matches this same user-facing capability (updating `opencli-plugin-catsco`).
- Do not reuse while the user is correcting or iterating on the task.
- Requires a current, authorized checkout of the target repository and a working build environment; do not inherit access or permissions from the observed episode.
- Derived from a single completed turn; treat as narrow guidance, not a general plugin-update procedure.

---
name: "verify-agent-task-running-status"
description: "Verify whether agent tasks are actually running by checking their authoritative status rather than inferring startup from local path presence, since the worktree lives in the Worker environment, then continue waiting for and reviewing the returning output."
user-invocable: true
x-xiaoba-capability-handle: "cap_a33be5c89b724fd0a70845337ff199dd"
x-xiaoba-transition-id: "transition-d6aafd77-3cf2-47a5-b669-34a97678e795"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1372.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1372.jsonl#turn-4:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1372.jsonl#episode-episode:4:88b1a6de:settlement-2026-08-07T05:23:09.881Z"
---

# Verify Agent Task Running Status

## When to use
Use when checking whether agent tasks (`agent_task`) are actually running in a multi-agent worktree session hosted in the Worker environment — for example, when a local worktree path appears missing, or when a status detail was previously overlooked and needs to be confirmed.

## Guidance
- Do not conclude that an agent task failed to start because its worktree path is missing on your local machine. The worktree lives in the Worker environment, so a missing local path is not evidence that the task did not start.
- Check the authoritative task status (e.g., `agent_task` entries showing `running`) instead of inferring startup from local filesystem state.
- When the tasks are confirmed running, continue waiting for their output to return (referred to in the session as "Candidate") and review it, rather than re-judging startup or restarting the tasks.
- If the user briefly acknowledges that they overlooked a detail, respond briefly (as in the episode, "没事") and restate the correct status without re-litigating it.

## Boundaries
- Applies only to verifying the running/started status of agent tasks in a Worker-environment worktree context. It does not cover restarting tasks, debugging failures, accessing the Worker environment, or other environments.
- Do not reuse this pattern while the user is actively correcting or iterating on the task itself; the episode covers only a settled acknowledgment of an overlooked status detail, where the assistant restates the status and continues waiting.
- This skill derives from a single completed turn; do not generalize it to unrelated monitoring or status-checking workflows.

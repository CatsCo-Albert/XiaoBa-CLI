---
name: "runtime-repo-pull-defer-restart"
description: "Pull changes into the assistant's own runtime repository per explicit request, defer any build or restart until the user confirms, and flag untracked local files (including .env backups) for archive or ignore rather than committing or sharing them."
user-invocable: true
x-xiaoba-capability-handle: "cap_178319760a7144d09781dcb5b9cfe6aa"
x-xiaoba-transition-id: "transition-9a864072-b986-4731-b156-b7847178f232"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1133.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1133.jsonl#episode-episode:3:4f49e6cf:settlement-2026-07-30T06:51:29.713Z"
---

# Runtime Repo Pull with Deferred Restart

## When to use
Use this pattern when the user indicates that a change targets **your own runtime repository** — the assistant's own running environment (e.g., the XiaoBa runtime / XiaoBa-CLI repo) — rather than a project on the user's computer.

## Trigger
- The user states that the change is to your runtime (observed intent: "[发言人: pi-dal] 改动的是你的runtime"), or otherwise clarifies that the change belongs to your runtime repo rather than the user's project.

## Guidance
1. **Confirm the distinction.** Acknowledge that the change is to your own runtime/environment, not to a project on the user's machine, before acting.
2. **Do only what was explicitly requested.** If the user asked only for a pull, perform only the pull (e.g., align local `main` with `origin/main`) and do not rebuild or restart the runtime on your own initiative.
3. **State the load condition.** Explain that the new code takes effect only after a runtime restart or module reload, and note clearly that this turn performed no restart and no build.
4. **Ask before loading new code.** Do not execute a build or restart without explicit user confirmation; present it as a question and wait for the user's decision.
5. **Flag untracked local content.** If the working tree contains untracked local additions (e.g., `prompt-overrides`, skills directories, an `.env` backup), report them and ask whether to archive or ignore them, rather than silently leaving them or committing them.
6. **Protect secrets.** Never commit, copy, or share an `.env` backup or any file containing environment-variable secrets.

## Boundaries
- Applies only when the change targets your own runtime repo, as evidenced in the episode.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- Do not assume the specific commit hash or alignment state from the episode; verify the actual repository state at execution time.
- Requires a current explicit request and available repository access/authorization for the runtime repo; do not inherit access or credentials from the episode.

## Risks / limitations
- The episode is derived from a single completed turn and may not generalize.
- Specific git state (HEAD, "main aligned with origin/main", the untracked-directory listing) was not independently corroborated in the evidence; confirm against the live repository before reporting it.
- A build or restart was never performed in the episode; the guidance covers deferring those actions pending user confirmation, not executing them.

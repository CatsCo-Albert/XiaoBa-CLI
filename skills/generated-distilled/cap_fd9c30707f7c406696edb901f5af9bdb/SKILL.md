---
name: "pull-repo-to-runtime"
description: "Pull/merge the latest code of a specified repository into an existing runtime checkout while honoring an explicit \"don't rebuild\" instruction, preserving untracked files and backup branches."
user-invocable: true
x-xiaoba-capability-handle: "cap_fd9c30707f7c406696edb901f5af9bdb"
x-xiaoba-transition-id: "transition-d4b82f57-089f-46d4-a543-a87d4e092d17"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1237.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1237.jsonl#episode-episode:1:c0429726:settlement-2026-08-03T07:47:06.886Z"
---

# Pull a Repository into the Runtime Without Rebuilding

## Trigger

A user asks you to pull/update a specific repository into your runtime and explicitly defers any rebuild, for example:

- "现在pull一下 https://github.com/pi-dal/XiaoBa-CLI 到你的runtime，先不要rebuild"
- "Pull <repo-url> to your runtime, don't rebuild yet"

The key signals are (a) a named repository, (b) an update/pull intent into the runtime, and (c) an explicit instruction to hold off on rebuilding.

## Guidance

1. Identify the target repository and confirm the working checkout already exists in the runtime with a configured remote. This skill covers updating an existing checkout, not first-time cloning.
2. Update the local working branch (`main`) by merging in the remote's latest code. Report the resulting merge commit so the user can see what was pulled.
3. Preserve local state that is not part of the pull:
   - Leave untracked files unchanged.
   - Keep existing backup branches intact.
4. Honor the explicit deferral: do **not** rebuild, run tests, or restart the service unless the user separately asks for it.
5. Report completion concisely: `main` now includes the remote's latest code, the merge commit reference, untracked files and backups left untouched, and confirmation that no rebuild/test/restart was performed.

## Boundaries

- Applies only to an already-present runtime checkout with a configured remote; first-time cloning or remote setup is not evidenced.
- Applies when the user defers rebuild. If the user instead requests a rebuild, test, or restart, that request is outside this skill's scope.
- Episode-specific numbers (e.g., a specific merge commit hash or "ahead by N commits" counts) are one-time report facts from a single run and must not be asserted as reusable truths in other contexts.
- Do not perform destructive git operations (force push, reset --hard, branch deletion, or dropping backups) — none of that is supported by the evidence.
- No credentials, private-repository access, or authorization handling is covered. Only operate on repositories already accessible to the runtime, and do not assume access beyond what is currently granted.

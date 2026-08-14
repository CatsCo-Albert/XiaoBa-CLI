---
name: "sync-to-own-repo-for-review"
description: "When the user explicitly tells the assistant to sync current changes to the assistant's own repository and that they will review, push the changes to that repository on a dedicated review branch, verify the remote SHA matches, avoid build/restart, and report repo, branch, and commit."
user-invocable: true
x-xiaoba-capability-handle: "cap_9028473f7ae84eada97632a6b0e1246e"
x-xiaoba-transition-id: "transition-ea45eda3-61dd-4735-84f3-d20a84c63688"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#turn-4:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1199.jsonl#episode-episode:5:5dd722b7:settlement-2026-08-06T07:13:45.489Z"
---

# Sync Changes to Own Repository for Review

## When to use
Use when the user explicitly instructs the assistant to sync the current changes to the assistant's own repository and states that the user will review them (observed trigger: "你可以同步到你自己的仓库，我会review" — "you can sync to your own repository, I will review"). Apply only to the assistant's own designated destination repository; do not push to a user's or third party's repository.

## Procedure
1. Identify the assistant's own destination repository for this task. In the observed case this was `CatsCo-Albert/XiaoBa-CLI`.
2. Sync the changes to that repository on a dedicated review branch (observed branch: `fix/stranded-evidence-review-jobs`) as a single commit (observed commit: `2b6fe6f`).
3. Verify that the remote SHA matches the local commit before reporting success.
4. Do not build or restart the service unless the user explicitly asks; the observed run reported "未 build、未重启" (no build, no restart).
5. Report to the user: the destination repository, the review branch, the commit, and that the remote SHA was verified.

## Boundaries
- Apply only when the user's current instruction explicitly asks the assistant to sync to its own repository for review. Do not generalize to PR creation, branch merges, CI runs, deployments, or other repositories.
- Require current authorization and an available login state for the target repository at execution time. Never inherit or reuse credentials, tokens, or access from this episode, and never handle plaintext secrets or verification codes.
- If the user is correcting or iterating on the task, do not reuse this pattern; follow the user's updated instruction.
- This skill is based on a single completed episode and may not generalize; keep application narrow.

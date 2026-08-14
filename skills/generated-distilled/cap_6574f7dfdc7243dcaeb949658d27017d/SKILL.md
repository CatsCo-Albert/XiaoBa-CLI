---
name: "pull-pi-dal-main-code"
description: "Pull the latest pi-dal/main code in the runtime without rebuilding, leaving existing untracked files untouched, per the user's explicit request."
user-invocable: true
x-xiaoba-capability-handle: "cap_6574f7dfdc7243dcaeb949658d27017d"
x-xiaoba-transition-id: "transition-fe85bdd9-abf1-4fc6-b77b-4db3ba43821e"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1197.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1197.jsonl#episode-episode:1:9369efa0:settlement-2026-07-31T09:39:25.501Z"
---

# Pull Latest pi-dal/main Code Without Rebuild

## When to use
Use when the user asks to pull the latest code of the `pi-dal/main` repository in the runtime and explicitly says not to rebuild yet — i.e., the intent is to update the code without running a rebuild. Example trigger: "现在在你的runtime pull一下pi-dal/main的最新code，先不要rebuild" (pull the latest pi-dal/main code in your runtime, don't rebuild first).

## What to do
1. Update the runtime checkout of `pi-dal/main` to the latest remote state (a fast-forward update of the local branch to the remote head).
2. Do **not** run a rebuild, per the user's explicit instruction.
3. Leave existing untracked files untouched.
4. Report the update outcome to the user.

## Boundaries
- Applies only to tasks matching this capability: pulling the latest `pi-dal/main` code without a rebuild. Do not extend to arbitrary repositories, builds, deployments, or other pi-dal work.
- Do not reuse while the user is correcting or iterating on the task.
- Do not hard-code commit hashes from the observed episode (e.g., `48b19b0` → `a797948`); read the current remote state from the repository at execution time.
- Requires the runtime to already have access to and authorization for the `pi-dal/main` repository; never assume or inherit permissions.
- The exact fast-forward transition and preservation of untracked files were self-reported in a single episode and not independently verified; confirm the working-tree state during execution rather than asserting it as guaranteed.

## Verification
- Confirm the local branch now matches the remote head of `pi-dal/main`.
- Confirm no rebuild step was executed.
- Confirm existing untracked files remain unchanged.

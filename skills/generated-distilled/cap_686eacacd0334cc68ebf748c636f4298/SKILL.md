---
name: "pull-runtime-branch-no-rebuild"
description: "Fast-forward the runtime checkout to a user-specified branch while explicitly skipping rebuild, build, install, and test, and preserving untracked files."
user-invocable: true
x-xiaoba-capability-handle: "cap_686eacacd0334cc68ebf748c636f4298"
x-xiaoba-transition-id: "transition-de66ecda-457d-4f90-b5d6-23b3ab9c59c0"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:2:69a4bbfa:settlement-2026-07-31T13:38:50.396Z"
---

# Pull Runtime Branch Without Rebuild

## When to use
Apply when the user asks to pull or sync a specific branch (for example `pi-dal/main`) into the runtime checkout and explicitly instructs that nothing should be rebuilt.

## What to do
1. Confirm the exact branch to pull (e.g., `pi-dal/main`) from the user's request; do not guess or substitute another branch.
2. Fast-forward / pull-sync the runtime checkout to that branch.
3. Do **not** run rebuild, build, install, or test steps as part of this operation.
4. Leave existing untracked files in the checkout untouched.
5. Report the outcome as a commit transition (old SHA → new SHA) and state that the checkout is aligned with the named branch.

## Boundaries
- Only for synchronizing the runtime checkout with a user-specified branch under an explicit no-rebuild instruction. Do not extend to general repository work, CI, pull requests, deployment, or any build/test-required workflow.
- Requires explicit current authorization and an available login state for the repository; do not inherit access or permissions from any prior session. Never handle credentials or verification codes.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- Because no build, install, or test ran, do not claim the post-pull artifacts execute correctly.

## Verification
- Confirm the checkout fast-forwarded and is aligned with the named branch.
- Confirm no rebuild/build/install/test was performed and untracked files were retained.

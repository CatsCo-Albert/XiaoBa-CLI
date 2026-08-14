---
name: "explain-branch-remote-relationship"
description: "Answer whether a remote-tracking branch (e.g., origin/main) points to a given commit, and explain the local branch's relationship to it: merge-commit parents and ahead/behind counts versus the remote."
user-invocable: true
x-xiaoba-capability-handle: "cap_51d20b69ce024a6ba2d464c8af0d2a07"
x-xiaoba-transition-id: "transition-54248d68-a62b-4014-ab31-424998f5c29a"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1237.jsonl#turn-3:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1237.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1237.jsonl#episode-episode:3:3b831fc1:settlement-2026-08-03T07:49:20.866Z"
---

# Explain Branch-to-Remote Relationship (verify remote commit and ahead/behind)

## When to use
Use when the user asks whether a remote-tracking branch (e.g., `origin/main`) points to a specific commit, or asks how the local branch relates to the remote — whether remote content has been merged in and how far local is ahead of / behind the remote.

Recognizable trigger (observed in the evidence, Chinese): "远端不是\<commit-sha\>？" — "Isn't the remote \<commit-sha\>?" The underlying intent is verification of the remote branch tip plus a local/remote relationship explanation.

## Input requirements
- Identify the commit SHA the user is asking about and which branch/remote they mean (default: the current local branch and its `origin/<branch>` counterpart).
- Requires read-only access to the current repository's refs. No credentials, pushes, force-updates, or history rewrites are implied or authorized by this skill.

## Procedure
1. Resolve the remote-tracking ref for the branch in question (e.g., `git rev-parse origin/main` or `git show-ref`) and compare it with the SHA the user named.
2. Confirm directly: if the remote-tracking ref equals the named SHA, state that the remote branch is that commit. Answer the confirmation first, before explaining details.
3. If the local branch tip is a merge commit, identify its parents (e.g., `git show -s --format=%P <local-branch>`): typically the previous local tip and the remote tip. Two parents including the remote tip is the signal that the remote content has been merged into local.
4. Report the ahead/behind relationship versus the remote (e.g., via `git rev-list --left-right --count <remote>...<local>`): ahead = commits local has that the remote does not; behind = commits the remote has that local does not.
5. Structure the answer as observed in the evidence: first confirm whether the remote equals the SHA, then explain the merge/relationship (parents), then state the ahead/behind numbers.

## Boundaries
- Read-only explanation only. Never push, reset, force-update, delete, or otherwise mutate refs based on this skill.
- Do not hard-code commit SHAs, branch names, or ahead/behind counts from any past session — always re-derive from the live repository state at execution time.
- Do not apply this skill while the user is actively correcting or iterating on the task; re-verify against the current repository instead of assuming an earlier answer still holds.
- The factual claims in the source episode (specific SHAs, merge parents, ahead/behind 13/0) were asserted in a single assistant answer; only the general verification-and-explanation pattern is transferable.

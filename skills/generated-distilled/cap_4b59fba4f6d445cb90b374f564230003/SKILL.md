---
name: "report-git-local-remote-divergence"
description: "Answers git local-vs-remote divergence questions: reports ahead/behind commit counts versus the upstream tracking branch, summarizes what the ahead commits contain, and states whether they are pushed."
user-invocable: true
x-xiaoba-capability-handle: "cap_4b59fba4f6d445cb90b374f564230003"
x-xiaoba-transition-id: "transition-008952b1-261c-4ec7-97ab-a6a87f0550ab"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1237.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1237.jsonl#episode-episode:2:09e30abf:settlement-2026-08-03T07:47:58.973Z"
---

# Report Git Local vs Remote Divergence

## When to use
Trigger: the user asks what the local branch is ahead of or behind relative to the remote/upstream in a git repository — for example "本地领先的是啥，落后的是啥" ("what is locally ahead, what is behind"). This is a read-only status report for the specific repository the user is asking about; do not extend it to other repositories or arbitrary analysis tasks.

## What to do
1. Confirm you are in a git working copy whose current branch has an upstream tracking branch (the observed context tracked `origin/main`). If there is no upstream or no remote, state that instead of guessing.
2. Compute the divergence from the live repository state at execution time: local-ahead commit count and remote-ahead (behind) commit count against the tracking branch. Never reuse counts from this episode (13 ahead / 0 behind, etc.); those numbers were specific to that repository state and are not corroborated by any included raw git output.
3. Report, in the user's terms:
   - **Local ahead**: N commits on the local branch not on the remote-tracking branch.
   - **Behind**: the remote-ahead count; if it is 0, say explicitly that there is nothing "behind".
   - **What the ahead commits contain**: summarize by type from the actual commit subjects/diffs (in the observed case: caches, tool results, a checkpoint fix, plus merge commits).
   - **Push status**: whether the ahead commits exist only on the local branch and are not yet pushed to the remote.
4. Keep it a read-only status report; do not push, fetch, rebase, or modify anything unless the user explicitly asks.

## Boundaries
- This capability reports current status only. It grants no credentials, remote access, or write privileges beyond what the session already has, and it must not expose internal log paths, session identifiers, or speaker labels.
- Base every number on the repository's current state. Past answers are not proof of future state, and absence of correction is not proof that earlier claims were correct.
- If the user corrects or iterates on the answer, treat their feedback as authoritative and re-derive from the live state instead of repeating the prior response.
- This skill derives from a single completed turn and does not generalize to arbitrary git analyses, other repositories, or non-git "ahead/behind" comparisons.

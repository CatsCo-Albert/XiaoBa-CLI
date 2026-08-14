---
name: "review-commit-against-issue"
description: "Verify whether a specific or latest commit in a named repository resolves a reported issue, and return a structured verdict (fully / partially / not resolved) that separates what the commit fixed from the remaining gaps."
user-invocable: true
x-xiaoba-capability-handle: "cap_05dad18b366a48b8a226b39f458921d6"
x-xiaoba-transition-id: "transition-9395f44f-7528-4662-8a96-df186d6af1d8"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-10:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:11:86754a4b:settlement-2026-07-31T11:31:11.320Z"
---

# Review Commit Against Issue

## Purpose
Verify whether a specific commit (or the latest commit) in a named repository resolves a reported issue, and report a clear, structured verdict that separates what the commit fixed from what remains unaddressed.

## When to use
Use when the user asks to review the latest commit (or a named commit) of a specific repository and judge whether it solves a stated problem or issue. The triggering intent in the recorded episode was a request to review the latest commit of `pi-dal/xiaoba-cli` to see whether it resolved a stated issue.

## Guidance
1. **Pin the inputs before judging.** Identify the exact repository, the commit under review (hash or ref), and the issue(s)/problem being checked. If the problem is only referenced indirectly (e.g., a regression, issue numbers, or prior dialogue not available in the current context), retrieve or ask for the issue text before producing a verdict.
2. **Verify against current state, not memory.** Inspect the commit's actual diff and the relevant issue at execution time. Do not treat previously recorded verdicts, short commit hashes, or issue numbers as timeless facts — re-check the repository state at the moment of review, since a verdict tied to an old commit can become stale.
3. **Structure the verdict in four parts:**
   - Overall conclusion: fully resolved / partially resolved / not resolved.
   - What the commit changed that is relevant to the issue (the covered part).
   - Which related issues or behaviors remain unaddressed (the uncovered part).
   - The condition under which the original problem would still occur (e.g., a failure path not covered by the fix, such as an uncompressed session in the recorded episode).
4. **Prefer a partial-resolution label over a binary yes/no** when the fix covers only a subset of the reported symptoms; state the remaining gap explicitly.
5. Keep the review read-only. Do not modify the repository, open PRs, or change state based on this pattern.

## Boundaries
- Applies only when a new task matches this capability: verifying whether a specific commit resolves a reported issue in a repository.
- Do not reuse this pattern while the user is correcting or iterating on the same task.
- The recorded episode's specific claims (commit `70bae5a` fixing one regression, cache core tests passing 48/48, two other issues remaining unaddressed) were asserted in a single assistant response without accompanying diff, test log, or issue text in the evidence; treat them as an example output, not as verified facts to carry forward.
- This pattern is derived from one completed turn and may not generalize beyond commit-vs-issue review; do not extend it to broader code-review or quality-gate workflows without further evidence.

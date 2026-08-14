---
name: "compare-changeset-completeness"
description: "Answers whether one related change/PR is more complete than another by separating overall scope coverage from targeted completeness for a confirmed defect, then judging which change is more suitable to merge for that defect."
user-invocable: true
x-xiaoba-capability-handle: "cap_01210b97a09a427897c633e90f8d177f"
x-xiaoba-transition-id: "transition-b34271e9-f70e-417e-9887-c1fb0f60d8d2"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1182.jsonl#turn-3:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1182.jsonl#episode-episode:3:73b19cda:settlement-2026-07-31T06:21:09.635Z"
---

# Compare Changeset Completeness

## When to use
Use when a user asks whether one related change/PR (#X) is "more complete" (更完整) than another (#Y) that addresses the same or overlapping problem — for example: "相比你的那个 #280 他的改动比你完整吗" (compared to your #280, is their change more complete?).

## What to do
1. Separate the dimensions of completeness instead of giving a single yes/no:
   - **Scope coverage** — which change handles more edge cases (e.g., freezing historical results, folding duplicates, deduplicating transient state).
   - **Targeted completeness** — for the specific confirmed defect, which change carries the implementation, regression tests, and full CI closure for that defect.
2. Answer both dimensions explicitly. A broader change covers more ground, but for the confirmed defect the narrower change can still be the more complete and more mergeable option. State this plainly (e.g., "not 'overall more complete'") rather than defaulting to the wider-scope change.
3. End with a clear judgment: which change is more suitable to merge, and why, tied to the defect's scope rather than overall breadth.

## Boundaries
- Applies only to comparing the completeness of related changesets/PRs; do not generalize to other code-review or merge decisions.
- Do not reuse while the user is still correcting or iterating on the task.
- Do not assert facts about a specific PR's implementation, tests, or CI status from memory or from the conversation alone. Check the actual diff, test artifacts, and CI state at execution time before claiming completeness or merge suitability.
- The observed exchange is a single conversation; treat any concrete claims about the two changes as that conversation's content, not as verified external facts.

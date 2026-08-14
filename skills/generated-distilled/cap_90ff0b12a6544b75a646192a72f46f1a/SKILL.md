---
name: "review-branch-improvements"
description: "Follow-up review of a repository branch against previously flagged issues to determine whether they were improved, separating code-level verification from runtime confirmation that still requires deployment."
user-invocable: true
x-xiaoba-capability-handle: "cap_90ff0b12a6544b75a646192a72f46f1a"
x-xiaoba-transition-id: "transition-aca75a6f-12e0-4307-9b22-6fe95f32b8b7"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1199.jsonl#episode-episode:1:aa5a4afc:settlement-2026-07-31T13:28:59.767Z"
---

# Review a Branch for Improvements Over Prior Findings

## When to use
Use when the user asks to re-review a specific repository branch to determine whether previously flagged issues have been improved (e.g., "review `<branch>` again, see if it improved"). Applies to follow-up review requests where a prior review with specific findings exists to compare against.

Do not use while the user is still correcting or iterating on the same task, or for a first-time review with no prior findings to check.

## Inputs
- The repository and branch to review (e.g., `pi-dal/main`).
- The previously identified issues from the earlier review.
- Current authorization and a working checkout of the branch at review time; do not assume access from any earlier session still holds.

## Steps
1. Confirm current read access to the repository, then identify the latest commit of the target branch at the time of review.
2. Retrieve the previously flagged issues and check each one against the current code and diff — not merely against the latest commit message or a summary.
3. Verify each claimed fix against the actual implementation. In the episode this meant confirming that, absent a safe breakpoint, `prompt_cache_options` is omitted so the server falls back to implicit caching, and that tool results are folded once into stable persistent history with rewrite protection and stable artifact references — but for any new task, verify the specific claims in the actual diff rather than trusting descriptions.
4. Run or inspect the relevant tests yourself and record only results you directly observe; do not repeat test counts or pass/fail claims that are not evidenced.
5. Separate conclusions explicitly: state what is verified at code level versus what still requires runtime confirmation (in the episode, the real cache hit rate required post-deployment comparison in the same session).
6. Record the reviewed commit and the observation time in the report.

## Boundaries
- Do not inherit repository access, credentials, login state, or permissions from any prior session; require current authorization and a valid checkout.
- Do not hard-code the episode's commit hash, test counts, or cache-behavior details as reusable defaults.
- Do not claim runtime or production behavior (e.g., cache hit rate) as verified when only code-level review was performed.
- Keep conclusions scoped to the specific branch and previously identified issues actually reviewed.

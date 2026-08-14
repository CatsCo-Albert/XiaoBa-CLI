---
name: "review-pr-deployment-claim"
description: "Respond in a PR review when a contributor claims the work is already deployed: acknowledge that deployment proves runnability but not security, request Worker source, tests, and commit links in the PR, and recommend Request changes if they are missing."
user-invocable: true
x-xiaoba-capability-handle: "cap_ad92149681da43058c9ce4aca109266c"
x-xiaoba-transition-id: "transition-cefe94df-c803-486d-a244-e9655292e241"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1329.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1329.jsonl#episode-episode:1:7d43464c:settlement-2026-08-06T03:39:00.865Z"
---

# Review PR Deployment Claims Against Security Audit

## Trigger
Applies when reviewing a pull request and the contributor states that the work has already been deployed (e.g., "现在这一块我已经部署了" / "this part has been deployed"), presenting the deployment as evidence for approval.

## Guidance
1. Acknowledge the deployment claim (e.g., "收到" / understood).
2. State that a successful deployment proves the code is runnable, but it does not substitute for a security audit.
3. Request that the missing review artifacts be added to the PR: the Worker source code, its tests, and the corresponding commit links.
4. If those artifacts are not supplied, recommend "Request changes" on the PR.

## Boundaries
- Applies only to PR review contexts where deployment is cited as evidence for approval; do not extend to general deployment or audit workflows outside a review.
- Deployment alone does not clear the review; missing source/tests/commit links still warrant "Request changes".
- Do not claim authority to perform the security audit itself or to access any repository, credentials, or logs beyond the review stance evidenced.
- Do not reuse this pattern while the user is correcting or iterating on the task.
- Derived from a single completed turn; keep the scope narrow to the deployment-claim review response.

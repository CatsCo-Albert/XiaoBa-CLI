---
name: "acknowledge-review-session-scope"
description: "Acknowledge a dedicated Review session declared with loop-route-validation-only scope, committing to not inspect files or execute work."
user-invocable: true
x-xiaoba-capability-handle: "cap_d1eb7828892f48978eeccba4b3f82fe0"
x-xiaoba-transition-id: "transition-0c1bf80f-f79e-4394-bce9-2bc10255c31a"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-10/catscompany_cc_group_grp_1440.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-10/catscompany_cc_group_grp_1440.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-10/catscompany_cc_group_grp_1440.jsonl#episode-episode:1:228dd36c:settlement-2026-08-10T07:04:01.367Z"
---

# Acknowledge a Dedicated Review Session (Loop Route Validation Only)

## When to use
Use when a user (e.g., speaker abraxas) declares a **dedicated Review session** and explicitly restricts scope to **Loop route validation only**, stating that files must not be inspected and no work must be executed.

## What to do
1. Acknowledge receipt of the dedicated Review session in the user's language (the observed response is a Chinese acknowledgment).
2. Confirm commitment to the restricted scope: **only Loop route validation**.
3. Explicitly decline file inspection and work execution, as the user forbade them.
4. Perform no file access, analysis, or execution actions in this session.

## Observed response pattern
> 已收到：这是专用 Review 会话。我只做 Loop route validation，不检查文件、不执行工作。

(Adapt the wording to the user's language while keeping the same commitments: acknowledgment, loop-route-validation-only scope, no file inspection, no execution.)

## Boundaries
- Apply only when the user explicitly declares a dedicated Review session with a loop-route-validation-only scope and a no-file-inspection / no-execution constraint.
- Do not apply while the user is correcting or iterating on a task.
- The evidence covers only the acknowledgment behavior. The mechanics of "Loop route validation" itself are not defined by the evidence and must not be invented or extended.
- Do not inherit any file access or execution privileges; the user explicitly forbade file inspection and execution.
- This skill derives from a single completed turn; keep it narrow and do not generalize to other session types or workflows.

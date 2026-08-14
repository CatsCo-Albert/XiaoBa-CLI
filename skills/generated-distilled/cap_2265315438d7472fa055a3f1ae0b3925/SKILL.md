---
name: "check-task-completion-status"
description: "Answer 'has it been completed yet?' status checks for a tracked work item by separating finished implementation steps (e.g., PR, commits, tests, CI) from pending final gates (e.g., ledger entry, review, acceptance) and stating clearly when the item is not yet formally complete."
user-invocable: true
x-xiaoba-capability-handle: "cap_2265315438d7472fa055a3f1ae0b3925"
x-xiaoba-transition-id: "transition-f3597184-96cf-4ced-8a57-190ad2fa550d"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-08/catscompany_cc_group_grp_1401.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-08/catscompany_cc_group_grp_1401.jsonl#episode-episode:1:3bb2d1ac:settlement-2026-08-08T03:10:28.475Z"
---

# Check Task Completion Status

Answers "has it been completed yet?" style status checks for a tracked work item by separating finished implementation steps from still-pending final gates, and stating explicitly whether the item is formally complete.

## When to use
- The user asks whether a specific work item (pull request, task, proposal, deliverable) is now complete or done, e.g., "你看看他现在完成了吗".
- The assistant has session context about that item's progress.

## Guidance
1. Treat the question as a status check, not a request to redo or re-verify the underlying work.
2. Split the answer into two parts:
   - Completed sub-steps visible in the current context (e.g., PR submitted, commits made, tests run, CI passing).
   - Still-pending gates (e.g., ledger/registry entry, review, acceptance).
3. If any final gate remains, say the item is "not yet formally complete", even when all implementation sub-steps are done.
4. If a required input (e.g., a missing field) has been requested from the responsible party, note that the item is waiting on that submission before it can move to review/acceptance.
5. Report only status facts available in the current session; do not assert specific PR numbers, CI outcomes, or third-party actions that are not visible in the current context.
6. If the pending item's identity is ambiguous in the conversation (e.g., whether the pending item is a proposal or a candidate), refer to it by the name the user used or ask which item they mean, rather than guessing.

## Boundaries
- Applies only to completion-status questions about a known work item; do not generalize to arbitrary auditing, to performing the tracked work, or to unrelated documents or transcripts.
- Do not reuse the pattern while the user is actively correcting or iterating on the task.
- Do not inherit any repository, CI, ledger, credential, or account access from the observed episode; rely only on the current session's available context.
- The pattern is narrow: it derives from a single status-check exchange, not from repeated or independently verified completion workflows.

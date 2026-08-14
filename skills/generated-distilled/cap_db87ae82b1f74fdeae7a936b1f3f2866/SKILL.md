---
name: "answer-completion-inquiry"
description: "Answer a user's completion inquiry about an in-progress document-generation task with a concise status update that names the current stage and the remaining step, without prematurely claiming completion."
user-invocable: true
x-xiaoba-capability-handle: "cap_db87ae82b1f74fdeae7a936b1f3f2866"
x-xiaoba-transition-id: "transition-26f1c35b-9dcd-470a-9bb8-8ca85fa41812"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1448.jsonl#turn-2:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1448.jsonl#turn-2:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-11/catscompany_cc_group_grp_1448.jsonl#episode-episode:2:c559ad08:settlement-2026-08-11T09:07:01.142Z"
---

# Answer a Completion Inquiry for an In-Progress Document-Generation Task

## When to use
Use this guidance when a user asks whether an in-progress document-generation task is finished (for example, "搞定了不" / "is it done?"), and the task is still running. The observed exchange is a status check, not a request to start or modify the task.

## What to do
- Report the actual current stage of the task instead of claiming it is complete.
- Name what has already been completed and the remaining step(s), as in the observed reply: "还差最后一步：正在生成 PDF。资料已全部抓完，现在开始排版渲染。" (One step left: generating the PDF. All materials have been gathered; layout rendering is now starting.)
- Keep the reply concise: current stage plus the remaining step.
- Only claim the deliverable is finished, delivered, or verified when that is actually the case; a status update must not overstate progress.

## Boundaries
- Applies only to progress-status inquiries about an in-progress document-generation task. It does not cover the underlying data-gathering, rendering, layout, or delivery workflows, and it does not confirm task completion.
- Do not reuse this pattern while the user is correcting or iterating on the task; apply it only to a fresh inquiry matching this capability.
- This guidance derives from a single status update and must not be generalized to other task types or to any claim that the PDF was delivered or completed.

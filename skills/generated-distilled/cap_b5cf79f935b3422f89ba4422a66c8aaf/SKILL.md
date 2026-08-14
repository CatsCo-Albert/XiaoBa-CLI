---
name: "use-loop-complex-task"
description: "Run the user-requested loop workflow to start or resume a complex project task, honoring a parallel-execution preference by parallelizing analysis while keeping implementation single-task when only one worker is available, and continuing review, correction, and integration acceptance after flowback."
user-invocable: true
x-xiaoba-capability-handle: "cap_b5cf79f935b3422f89ba4422a66c8aaf"
x-xiaoba-transition-id: "transition-64394495-099d-48f3-b227-b46e601a095c"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1364.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1364.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-06/catscompany_cc_group_grp_1364.jsonl#episode-episode:1:6fc5b1d1:settlement-2026-08-06T13:53:45.220Z"
---

# Use Loop Workflow for Complex Tasks with Parallel Preference

## When to use
Apply when the user explicitly asks to start or resume a task using the "loop" workflow, signals that the project is complex, and expresses a preference for parallel execution (e.g., "现在使用loop开始完成… 这是复杂项目，最好并行"). The explicit loop-workflow request plus the complexity/parallelism signals are the trigger for this capability.

## What to do
1. Treat the request as an instruction to run the loop workflow for the named task: resume the loop if one is already running, otherwise start it.
2. Honor the parallel-execution preference by parallelizing analysis across the task.
3. If only one Worker is currently available, keep implementation single-task rather than forcing parallel implementation.
4. After Worker flowback, continue reviewing, correcting, and integrating acceptance before considering the work finished.
5. When the loop is still mid-flight and no proposal has been produced yet, report status accurately: loop resumed/running, analysis completed in parallel, base work item in progress, no proposal yet, and state the remaining steps (review, correction, integration acceptance). Do not present an in-progress loop as a completed deliverable.

## Boundaries
- Apply only when the user explicitly requests the loop workflow for the task; do not apply to ordinary single-shot requests.
- Do not reuse this pattern while the user is correcting or iterating on the same task.
- This skill does not grant repository access, credentials, or permissions. For work on external repositories (e.g., GitHub), require current, explicit authorization and a validated access state before acting.
- Do not assume the meaning of any referenced implementation not defined in the request (e.g., the "参考pi" reference in the originating task); ask for clarification before grounding work on it.
- Only claim completion after an actual delivered and accepted outcome; a mid-flight status ("no proposal/candidate yet") is not completion.
- Derived from a single AgentTurn; keep application narrow and do not generalize to other workflows or project types beyond the evidence.

## Notes
- The originating task (provider abstraction for the XiaoBa-CLI repository) was started but not completed in the observed turn; its specifics, the "pi" reference, and repository authorization are not part of this evidence and must not be assumed.

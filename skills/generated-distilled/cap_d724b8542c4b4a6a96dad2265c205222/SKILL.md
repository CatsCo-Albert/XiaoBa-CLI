---
name: "review-github-pull-request"
description: "Review a GitHub pull request: inspect the diff and surrounding code, verify with targeted tests/build and CI status, and deliver a structured code review report with a conclusion, blocking (P1) findings, non-blocking observations, and suggested review comments."
user-invocable: true
x-xiaoba-capability-handle: "cap_d724b8542c4b4a6a96dad2265c205222"
x-xiaoba-transition-id: "transition-f07f8a59-0ca9-4374-80ef-987f3c75c61c"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1192.jsonl#turn-1:delivery:write_file:call-id-3df931cd3459-1, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1192.jsonl#turn-1:delivery:write_file:call-id-c22584b6fae4-2, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1192.jsonl#turn-1:delivery:send_file, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-31/catscompany_cc_group_grp_1192.jsonl#episode-episode:1:c7e35945:settlement-2026-07-31T08:08:00.770Z"
---

# Review a GitHub Pull Request (代码审查)

## When to use
- Trigger: the user asks to review a GitHub pull request, e.g. `[发言人: pi-dal] review一下https://github.com/.../pull/283` or `review <PR URL>`. The request may carry a speaker prefix; the capability is the PR review itself.
- Applies to the code-review capability evidenced in this episode: inspect the PR, verify with targeted tests/build and CI status, and deliver a structured review report.
- Do not reuse while the user is correcting or iterating on the same task, and do not extend this guidance to arbitrary document, transcript, or general analysis tasks.

## Input and access requirements
- Require a GitHub PR URL. The repository must be publicly readable, or you must have current authorization to access it. Do not assume or reuse credentials, tokens, or login state from this episode; if access is missing, stop and ask instead of fabricating findings.
- No GitHub write permissions are implied: this capability reviews and reports. Do not post comments, merge, open/close issues, or otherwise change repository state unless explicitly requested and authorized.

## Review procedure
1. Fetch and inspect the PR diff and the surrounding source (e.g., the changed provider files and their callers).
2. For each changed behavior, check whether provider- or endpoint-specific request fields are gated by endpoint capability. Ungated proprietary fields can break compatible endpoints: the evidenced P1 finding was that `openai-provider.ts:375-388` sent GPT-5.6 prompt-cache extension fields to every Responses endpoint based only on the model name, so a custom OpenAI-compatible Responses endpoint could reject them with HTTP 400. The suggested fix reused an existing official-endpoint check (`isOfficialOpenAI` at `openai-provider.ts:394-400`) and added a custom-endpoint regression test.
3. Verify locally: run the targeted tests for the changed modules and the build; record pass/fail counts. Report GitHub CI status separately from local runs.
4. Attribute pre-existing failures carefully: in this episode the full local suite had 1255 tests (1241 passed, 7 skipped, 7 failed), with failures in files the PR did not touch and GitHub CI fully green; those failures were noted but not attributed to the PR.

## Report structure (evidenced)
- Conclusion first with one-line reasoning (e.g., Request changes, Approve).
- Blocking items: numbered P1 entries with file:line location, why they block, and a concrete suggested fix.
- Non-blocking observations: baseline or pre-existing issues explicitly flagged as not introduced by the PR, with a recommendation to track them separately (e.g., open a new issue for the process-level Metrics aggregator session-isolation problem).
- Suggested review comment: concise, actionable, and referencing the exact code region.

## Delivery
- Deliver the completed report to the user. The evidenced delivery was a polished Chinese PDF code-review report sent to the chat: write the report content (a JSON document with `delivery_type: report`, meta title/subtitle/author/date, page size A4 portrait, and content sections), write an author-mode request JSON (template `tabler-report`, input = report content), then send the generated PDF.
- Write report files into a dedicated working directory for the PR under review; do not hard-code this episode's paths (`/opt/xiaoba-cli/work/pdf-author-editor-runs/pr-283-review/`, `/tmp/xiaoba-pr283-5nihYG`, or the `Abraxas local computer` target).
- If the PDF authoring pipeline is unavailable, deliver an equivalent readable report rather than failing silently.

## Boundaries
- This guidance derives from one completed, settled AgentTurn; keep it bounded to GitHub PR code review. Ground every finding in the actual PR diff and verification runs.
- Never fabricate findings, test results, build status, or CI status; report only what you observed or verified.
- Do not inherit any access, credentials, or permissions from this episode.

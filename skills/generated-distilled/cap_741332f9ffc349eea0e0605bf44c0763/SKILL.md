---
name: "create-structured-pdf-report"
description: "Author and deliver a PDF report by writing structured JSON content (meta, page, content blocks, export) into a dated pdf-author-editor run directory and sending the compiled PDF to the user, for report continuation/review tasks."
user-invocable: true
x-xiaoba-capability-handle: "cap_741332f9ffc349eea0e0605bf44c0763"
x-xiaoba-transition-id: "transition-7aec868d-2ef0-4da3-8a32-3a57be21a9d5"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-09/catscompany_cc_group_grp_1401.jsonl#turn-1:delivery:write_file, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-09/catscompany_cc_group_grp_1401.jsonl#turn-1:delivery:send_file, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-09/catscompany_cc_group_grp_1401.jsonl#episode-episode:2:2a44b28e:settlement-2026-08-09T16:49:29.248Z"
---

# Create Structured PDF Report

## When to use
- The user asks to continue or produce a review, verification, or status deliverable and expects a PDF report (e.g., a prompt such as `[发言人: pi-dal] 继续` continuing a report task).
- Apply only when the task is to author and deliver a PDF report artifact. Do not reuse this pattern while the user is correcting or iterating on the same task.

## How to proceed
1. Establish the report's subject, conclusion, and supporting facts from the **current task's own context and verification**. Do not carry over episode-specific findings (e.g., "72/72 tests pass", "CatsCo login failure", "200-cursor limit", commit hashes, version pins) as reusable defaults; each report's content comes from the current task's own analysis.
2. Write the report content as a structured JSON file under a dated run directory, e.g. `/opt/xiaoba-cli/work/pdf-author-editor-runs/<run-name>/content.json`, using the observed schema:
   - `delivery_type`: `"report"`
   - `meta`: `{ "title", "subtitle", "author", "date" }`
   - `page`: `{ "size": "A4", "orientation": "portrait" }`
   - `content`: an ordered array of blocks, each with a `type`:
     - `callout` — `{ "tone": "warning" | "success", "title", "text" }` for conclusions and verdicts
     - `heading` — `{ "level", "text" }` for sections
     - `table` — `{ "columns": [], "rows": [[]] }` for baseline/verification matrices
   - `export`: `{ "pdf": true }`
3. Create the file with `write_file` at that path and confirm the file was created successfully.
4. Send the compiled PDF at the sibling path (`content.pdf`) with a human-readable file name using `send_file`, and confirm delivery to the current chat.

## Boundaries
- Derived from a single completed turn; keep the skill narrow to report authoring and delivery. It does not generalize to arbitrary document, article, or meeting-note analysis.
- The workflow only writes and sends a report artifact. It does not grant access to any system, credentials, login state, or external service; any authorization needed to gather the report's subject matter must come from the current session.
- State only what the current task's evidence supports. Do not claim a complete/closed-loop verdict unless the current task's own runtime evidence supports it (in the source episode, runtime blockers meant a full closed-loop verdict could not be made).

---
name: "list-current-skills"
description: "Answers a user's question about which Skills are currently available by enumerating the current Skill inventory at execution time and presenting it as a point-in-time snapshot."
user-invocable: true
x-xiaoba-capability-handle: "cap_e0bd2adbe3924f5a85513e5d685c5819"
x-xiaoba-transition-id: "transition-f0808835-f6c3-4497-868d-427309baf0a5"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-1:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-03/catscompany_cc_group_grp_1199.jsonl#episode-episode:1:d63adebd:settlement-2026-08-03T02:45:29.182Z"
---

# List Current Skills

## Purpose
Answer a user's question about which Skills are currently available by enumerating the current Skill inventory at execution time, and present the answer as a point-in-time snapshot.

## When to Use
- The user asks what Skills you currently have (e.g., "你现在有哪些skills", "你现在有哪些 Skills", "list your current skills").
- The task is a current-state inventory question about Skills — not a request to create, modify, remove, or otherwise change Skills.

## Guidance
1. At execution time, consult the single authoritative Current Skill Registry to enumerate the currently registered Skills. Do not rely on memory or on any earlier answer.
2. Verify the discovered Skill directories and their active/enabled state before including them in the reply.
3. Include the observation time in the answer so the list is understood as a point-in-time snapshot, not a permanent fact.
4. Surface only user-facing Skill names; do not reveal internal, privileged, or non-user-facing tooling or configuration.
5. Never hard-code the count or the list of Skills from a past episode. Skills can be added, removed, or renamed, so a stored list can become stale and mislead the user.

## Example Shape (not authoritative)
In the observed interaction, the user asked about current Skills and the answer enumerated five user-facing Skills (catsco-prompt-editor, image-asset-generator, mails, pdf-author-editor, read-pdf). Treat that as an example of output shape only; verify the actual inventory at execution time rather than reproducing this list.

## Boundaries
- Applies only when the task matches this capability: asking about the current set of Skills.
- Do not apply while the user is correcting or iterating on the task.
- Do not present the five-Skill list from the source episode as current truth; it was a point-in-time answer.

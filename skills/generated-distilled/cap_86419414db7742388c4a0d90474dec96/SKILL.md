---
name: "generate-agent-avatar"
description: "Generate an avatar for a named agent identity (e.g., Albert) from a user-supplied reference image, preserving the reference style while giving the identity a distinct color palette, then deliver the image to the current chat."
user-invocable: true
x-xiaoba-capability-handle: "cap_86419414db7742388c4a0d90474dec96"
x-xiaoba-transition-id: "transition-b85a6270-1e84-4d96-8614-48547b4c4686"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-8:user-intent, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-8:delivery:send_file, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#episode-episode:9:d2adc24f:settlement-2026-07-30T08:59:27.209Z"
---

# Generate Agent Avatar from Reference Image

## When to use
Use this skill when a user asks the agent to generate an avatar for itself (a named agent identity, e.g., "Albert") and supplies a reference image (e.g., an existing avatar such as CatsCo-Gauz.png) to guide the style. It covers the read-reference → generate → deliver flow. Do not use it while the user is correcting or iterating on the avatar task; address that iteration directly instead.

## Required inputs
- A user-supplied reference image, including its local cache path and read instructions.
- The agent identity/name the avatar is for.

## Steps
1. Read the reference attachment with `read_file` using the provided local cache path so the generated avatar can follow its style.
2. Generate the avatar for the named identity, keeping the reference image's visual style (e.g., the mechanical-cat style) while giving the new identity its own distinct color palette (e.g., emerald green, ivory, and antique-bronze) so it reads as a separate character.
3. Deliver the generated image to the current chat with `send_file`, using a descriptive file name (e.g., `CatsCo-Albert.png`) and the generated image's file path.

## Boundaries
- Paths reported in tool results belong only to the target they were reported for; re-resolve common directories after switching targets.
- In the observed evidence, delivery targeted the agent's own local computer (`agent_self`). Do not assume access or permissions to other targets, mailboxes, repositories, or external systems.
- This skill derives from one completed example; the style and palette are one observed approach, not a universal rule for every avatar request.
- The evidence records delivery and a textual description, not independent visual verification that the image matched the reference or user intent. Confirm acceptance with the user when fidelity matters.
- Do not extend this pattern to arbitrary document, article, or meeting-note analysis; it covers only avatar generation from a supplied reference image.

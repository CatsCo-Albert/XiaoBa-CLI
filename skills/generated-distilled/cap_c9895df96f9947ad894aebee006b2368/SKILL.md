---
name: "identify-place-from-attached-image"
description: "When a user asks where an attached image shows (e.g. '这是哪') and supplies its local cache path, read that image at the supplied path and answer with the place it depicts, bounded to fresh analysis of each image."
user-invocable: true
x-xiaoba-capability-handle: "cap_c9895df96f9947ad894aebee006b2368"
x-xiaoba-transition-id: "transition-641153fa-5371-4e9f-8742-b37cf0cfaf69"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1387.jsonl#turn-1:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-08-07/catscompany_cc_group_grp_1387.jsonl#episode-episode:1:2f174325:settlement-2026-08-07T07:52:48.317Z"
---

# Identify Place from a User-Attached Image

## When to use
Use when a user asks "这是哪" / "where is this" about an attached image and supplies a local cache path for that image, e.g. a path under `/opt/xiaoba-cli/data/attachments/`. This is a narrow, single-image location-identification task.

## Input requirements
- A question asking where a place/object in an image is (e.g. "这是哪").
- An attached image referenced by an explicit local cache path (e.g. `IMG_7051.png` at `/opt/xiaoba-cli/data/attachments/...`).
- Read the image only at the exact `file_path` the user supplied. Do not expand file-reading to arbitrary or guessed paths.

## Procedure
1. Read the attachment by calling `read_file` with `file_path` set to the exact local cache path provided in the user message.
2. Inspect the image content and identify the location it shows.
3. Answer in the user's language (Chinese in the observed episode), naming the place and, where supported by the image, its region and nearby landmarks.

## Boundaries
- Analyze each image fresh from its content. Do not reuse the observed answer (Slough, Berkshire, England) for any other image; that result applies only to the specific image in the source episode.
- Only answer what the image content supports. If the image does not clearly show a recognizable place, say so rather than guessing.
- Apply only to the user-facing capability of identifying a place from an attached image with a supplied cache path; do not use while the user is correcting or iterating on the task.
- Do not read files outside the attachment path supplied by the user.

## Evidence note
The source episode (2026-08-07) recorded one completed turn: the user asked where an image was and the assistant answered that it shows Slough (斯劳镇), Berkshire, England, west of London near Windsor. The episode settled without contradiction, but the image bytes themselves are not part of the evidence, so the location claim is not independently corroborated and must not be treated as a general-purpose answer.

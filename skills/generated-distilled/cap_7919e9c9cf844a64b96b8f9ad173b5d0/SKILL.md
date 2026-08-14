---
name: "create-catsco-albert-einstein-avatar"
description: "Generate or redo a CatsCo mechanical-cat avatar that must clearly resemble Albert Einstein, using identity-locked prompt guidance and PNG delivery."
user-invocable: true
x-xiaoba-capability-handle: "cap_7919e9c9cf844a64b96b8f9ad173b5d0"
x-xiaoba-transition-id: "transition-deea12e7-c094-4246-9050-3c15f6e48035"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-9:delivery:write_file:call-id-6be1ab98a2e0-1, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-9:delivery:write_file:call-id-b07e23ab6efc-2, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-9:delivery:send_file, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#episode-episode:10:3b43f7d2:settlement-2026-07-30T09:08:01.697Z"
---

# Create CatsCo Albert Einstein Avatar

## When to use
Use when the user requests a CatsCo-style mechanical-cat avatar that must clearly resemble **Albert Einstein** — whether as a fresh generation request or as an explicit redo request (for example, the user says a produced avatar "doesn't look like Albert" and expects a new, unmistakably Einstein deliverable).

## What to do
1. Persist the user's raw request verbatim as `raw-request.txt` in a fresh run directory under `image-asset-generator-runs`.
2. Write `prompt.txt` with a generation prompt (in the evidenced episode this prompt was written in Chinese) that locks Einstein's identity features into the CatsCo mechanical-cat style:
   - **Identity (must be recognizable as Einstein):** elderly face; signature fluffy, disheveled white hair spreading outward; thick white mustache; gentle, playful, thoughtful gaze with a slight warm smile; 20th-century theoretical physicist demeanor.
   - **CatsCo fusion:** clear cat ears; ivory white fur interleaved with silver mechanical panels; thin bronze seams; amber eyes.
   - **Clothing:** plain dark gray wool jacket, white shirt, old-fashioned bow tie.
   - **Composition:** head-and-shoulders close-up, front three-quarter angle, face dominant (suited to small avatars).
   - **Background:** warm study chalkboard with shallow depth of field; blurred chalk formulas allowed, but no legible text.
   - **Reference restrictions:** use Einstein portraits only for identity, hair, beard, and demeanor; use the Gauz-style reference only for CatsCo mechanical-cat materials, portrait composition, fabric texture, and soft indoor light. Do not copy Gauz's blue-white palette, hairstyle, or facial structure. No text, logos, watermarks, or signatures.
3. Send the generated PNG (e.g., `CatsCo-Albert-Einstein.png`) to the current chat.

## Boundaries
- Applies only to the CatsCo Albert Einstein avatar capability evidenced here. Do not generalize to arbitrary celebrity likenesses, other brands, or generic image-generation tasks.
- Apply only when the user has issued a concrete deliverable request — a fresh generation or an explicit redo expecting a new PNG. Do not apply while the user is still correcting or iterating on the same task without such a new deliverable request.
- Re-resolve run-directory paths at execution time; do not carry over the episode's specific paths or workspace privileges as reusable defaults.
- The episode settled only by absence of contradiction; there is no user confirmation that the delivered image actually resembled Einstein, so do not claim verified resemblance or image quality.

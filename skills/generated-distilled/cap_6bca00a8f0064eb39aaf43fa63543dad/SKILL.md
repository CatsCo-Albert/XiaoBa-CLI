---
name: "change-github-avatar"
description: "Change the avatar on your own GitHub account using a user-provided image, requiring explicit current authorization and an available login state, and verifying the public avatar matches the uploaded image before reporting success."
user-invocable: true
x-xiaoba-capability-handle: "cap_6bca00a8f0064eb39aaf43fa63543dad"
x-xiaoba-transition-id: "transition-33bc671c-0bc4-47a0-b43c-baccfbc941f6"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-10:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#episode-episode:11:8629d54a:settlement-2026-07-30T09:21:14.597Z"
---

# Change GitHub Account Avatar

## When to Use

Use when the user asks you to set or replace the avatar (profile picture) on **your own GitHub account** using an image they provide (e.g., "现在你给自己的GitHub账号换上这个头像吧" / "change your GitHub account avatar to this image").

Do **not** use this when the user is correcting or iterating on the same task, when another account is involved, or when the request is about creating/editing an image rather than applying it as an avatar.

## Required Inputs

At execution time, all of the following must be present in the current session:

1. **Explicit current authorization** from the user to change the avatar on the specific GitHub account in question.
2. **An available, working GitHub login state.** Do not inherit access or permissions from this or any past session; if a login state is not already available, stop and report what is needed instead of attempting to obtain credentials.
3. **The provided image** the user wants to use as the avatar.

## Boundaries

- This capability covers changing the avatar on your own GitHub account only. It does not extend to other accounts, organizations, teams, or other users' accounts.
- Never ask for or handle passwords, verification codes, tokens, or other secrets.
- The account handle seen in the source episode (CatsCo-Albert) is episode-specific context, **not** a reusable default. Confirm the actual target account from the current context before changing anything.
- Do not claim success without verification. The source episode's success report was self-reported and was not independently corroborated by a screenshot or external API confirmation.

## Steps

1. Confirm the target account is your own GitHub account and that the user has explicitly authorized this change in the current session.
2. Obtain the image the user wants as the avatar and confirm it is available before starting.
3. Apply the image as the account avatar using the already-available login state. Do not request or store credentials.
4. Verify the result: check that the publicly visible avatar now matches the uploaded image and that the setting has taken effect.
5. Report success with the account handle and the confirmation that the public avatar matches the uploaded image **only if** the verification in step 4 succeeds. If verification cannot be performed, report the unresolved state instead of asserting success.

## Evidence Basis

Based on a single completed episode (turn 10) in which a user asked the assistant to change the GitHub avatar on the assistant's account, and the assistant reported success with the public avatar matching the uploaded image. The completion settled without contradiction, but the success claim is self-reported; no screenshot, upload artifact, or external API confirmation was present in the episode evidence, which is why verification at execution time is required.

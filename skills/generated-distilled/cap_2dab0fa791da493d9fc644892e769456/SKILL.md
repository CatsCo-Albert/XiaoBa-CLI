---
name: "install-mails-cli-and-skill"
description: "Install the mails CLI, its prerequisites (e.g., Bun), and the official mails Skill by following the official website documentation when the user asks to set up the CLI and skills per the site instructions."
user-invocable: true
x-xiaoba-capability-handle: "cap_2dab0fa791da493d9fc644892e769456"
x-xiaoba-transition-id: "transition-693c1849-c377-4537-bee7-57fe33732656"
x-xiaoba-evidence-refs: "/opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-13:assistant-response, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#episode-episode:15:704b38d7:settlement-2026-07-30T10:08:31.580Z, /opt/xiaoba-cli/logs/sessions/catscompany/2026-07-30/catscompany_cc_group_grp_1135.jsonl#turn-13:user-intent"
---

# Install mails CLI and official mails Skill per website documentation

## When to use
Use when the user asks you to install the mails CLI and/or the corresponding official skills by following the instructions on a website (e.g., "现在你可以按照网站说明去安装对应的CLI和skills" — "now you can install the corresponding CLI and skills per the website instructions"). This is a toolchain installation/setup task, not a general mail-sending or reporting task.

## What to do
1. Identify the official website/documentation the user is referring to and follow its installation steps exactly; do not improvise versions or steps from memory.
2. Install required prerequisites stated in the documentation (e.g., the Bun runtime) before installing the mails CLI.
3. Install the mails CLI and the official mails Skill according to that documentation.
4. After installation, verify the result using the documented checks (e.g., CLI version, Skill availability), and report only what you actually observed.
5. If the documentation requires binding a default mailbox, do so only with explicit current authorization and an available login state, following the documented handling for credentials.

## Boundaries
- Do not claim installation success, specific versions (e.g., "1.5.6"), credential permissions (e.g., "600"), or remote inbox verification unless you independently verified them. In the source episode these were asserted in a single assistant response without command logs, so they are not established facts.
- Never expose credential values, mailbox identifiers, or verification codes in responses or artifacts.
- Never handle verification codes, plaintext secrets, or unauthorized mailboxes.
- Do not reuse this guidance while the user is correcting or iterating on the task.
- This guidance is based on a single completed turn; keep scope limited to installing the mails CLI, its prerequisites, and the official mails Skill per the official documentation.

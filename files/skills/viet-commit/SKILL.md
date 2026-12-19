---
name: viet-commit
description: "Summarize uncommitted changes and write a commit message following the repo's conventions, marking AI-assisted work. Use when the user asks for a commit message, a change summary or a merge request description. Vietnamese: viết commit message, tóm tắt thay đổi, mô tả merge request."
metadata:
  model: haiku
  version: "0.3"
---

# Write a commit message

## Steps
1. Read the changes with `git diff --staged` (if empty, `git diff`). Shell commands ask the user before running.
2. Read the last 10 commits (`git log --oneline -10`) and the branch name to follow the repo's convention (e.g. Conventional Commits, ticket key prefix).
3. Check the change is one logical unit. If it mixes unrelated work, propose how to split it instead of writing one message.
4. Write the message:
   - subject ≤ 72 characters, imperative mood, no trailing period, with the ticket key if the convention uses one;
   - blank line, then a body wrapped at 72 characters saying what changed and why, and any behaviour change or migration the reviewer must know;
   - in the language the repo's recent commits use.
5. Never include secrets, personal data, internal hostnames or customer details in the message.
6. Add a final line `AI-Assisted: Kiro` if Kiro wrote part of the change (until the team defines its own convention).
7. Do not run `git commit` or `git push`; give the message for the user to commit.

## Output
The commit message in one code block, ready to copy, or a proposed split.

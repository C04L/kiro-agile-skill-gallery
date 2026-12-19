---
name: dev-sua-loi
description: "Fix a bug from a log, stack trace or bug description: find the root cause, reproduce it with a failing test, apply the smallest fix, check for the same bug elsewhere, run the tests. Use when the user pastes an error, exception, stack trace or bug report and wants it fixed. Vietnamese: sửa lỗi, fix bug, lỗi exception, stack trace, tìm nguyên nhân lỗi."
metadata:
  model: auto
  version: "0.4"
---

# Fix a bug

## Steps
1. Locate where the error originates and its root cause, not just where it surfaces. State how confident you are; if unsure, list the candidates and what evidence would tell them apart.
2. If the bug is large, spans several modules, or touches money calculation, migrations or security, stop here and suggest a Spec (Bug Fix) instead of fixing it in chat.
3. Write or update a test that reproduces the bug and fails for the right reason.
4. Apply the smallest fix that removes the root cause. Do not hide the symptom (catch-and-ignore, extra null checks, retries) unless that is the correct behaviour. Do not refactor unrelated code.
5. Search the repo for the same pattern elsewhere and report other places with the same bug.
6. Run the tests with the repo's command (wrapper first: `./mvnw` or `mvnw.cmd`, else `mvn`; or the repo's npm test script). Shell commands ask the user first.
7. If existing data may already be wrong because of the bug, say so and propose how to find and correct it; do not run data fixes.

Never say the bug is fixed if the tests did not run. Never disable or weaken a test to make it pass.

## Rounds
Each fix attempt that fails the tests is one implementation round. End each round with `Stage implementation - round <n> - <what changed> - <what remains>`.

## Output
Root cause with evidence; the reproducing test; the fix (files changed); other places with the same pattern; data impact; the real test result.

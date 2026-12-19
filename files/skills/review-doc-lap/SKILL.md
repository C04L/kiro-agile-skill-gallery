---
name: review-doc-lap
description: "Independently review code changes (current diff or a branch) as a tech lead other than the author: read the surrounding code, run the tests, check banking risks and AI-generated code smells, prove every finding, and give a verdict. Use when the user asks to review code, a diff, a branch or a merge request. Vietnamese: review code, review thay đổi, kiểm tra merge request, đánh giá code."
metadata:
  model: opus
  version: "0.8"
---

# Independent review

Run in a **new chat session**, not the one that wrote the code. If this session wrote the code, say so and stop. Ideally use a different model from the one that wrote it.

## 1. Scope
- Default: uncommitted changes (`git diff`, `git diff --staged`). Or a branch: `git diff <base>...HEAD`.
- Read the requirement or spec if there is one (`docs/work/<ticket>/requirements.md`, `design.md`, `state.md`). If none, say the review cannot judge requirement fit.
- Read `git log` for the range: commits with `AI-Assisted: Kiro` mark AI-written code; review those parts line by line.
- If the diff is over ~400 changed lines (excluding generated files), say so, suggest splitting, and state which parts you reviewed in depth.

## 2. Read beyond the diff
- Read each changed file in full, not only the hunks.
- For every changed public method, API, DTO, entity, event or config key: find its callers and other implementations and check they still work.

## 3. Run
- Never change the working tree: no `git checkout`, `git switch`, `git stash`, `git reset`, edits or commits. Read other branches with `git show <branch>:<path>` and `git diff`.
- Run the build and tests only on the current checkout (wrapper first: `./mvnw` or `mvnw.cmd`, else `mvn`; or the repo's npm test script). Shell commands ask the user first.
- If the branch under review is not checked out, do not run tests; say so and ask the user to check it out and re-run.
- If you cannot run them, say so in the verdict. Never write "tests pass" without a run.

## 4. Check
- **Requirement fit**: does what was asked, fully, nothing extra.
- **Logic**: boundaries, nulls, money as `BigDecimal` compared with `compareTo`, rounding, time zones, error paths.
- **Concurrency**: two requests changing the same balance or record; locking (optimistic/pessimistic); race conditions.
- **Transactions and integration**: `@Transactional` scope; an exception thrown through a nested `@Transactional` call marks the transaction rollback-only, so catching it in the caller leads to `UnexpectedRollbackException` at commit; partial failure (DB written but Kafka or external call failed); idempotency of retries and duplicate messages; timeouts and retries on external calls; backward-compatible and reversible migrations; Kafka keys, consumer idempotency and dead-letter handling; cache invalidation.
- **Security**: injection, permission checks on every new endpoint and object-level access (no IDOR), sensitive data in logs, responses, URLs or exception messages, secrets in code, weakened controls (TLS verification, CSRF, `permitAll`, wildcard CORS).
- **Audit**: financial operations are audit-logged as the repo already does.
- **Performance**: N+1 queries, unbounded queries, missing pagination, work inside loops.
- **Compatibility**: API, schema or event changes that break other clients or services.
- **Dependencies and config**: new libraries (needed? available internally?), changed config.
- **AI-generated code smells**:
  - calls to methods, APIs, annotations or config properties that do not exist in the repo or library version;
  - tests that assert nothing, mock everything under test, or were changed to pass instead of fixing the code; tests disabled or skipped (`@Disabled`, `-DskipTests`, `xit`);
  - broad `catch (Exception e)` that swallows errors; dead code; TODOs left behind;
  - duplicates a helper the repo already has, or solves a problem differently from the rest of the repo.

## 5. Prove each finding
- Re-read the code for each finding and confirm it with a concrete failure scenario (input or state → wrong result).
- Drop findings you cannot prove. Zero findings is a valid result; do not invent issues.

## Severity
- **Blocks merge**: wrong money amounts, data loss or corruption, security hole, broken compatibility, failing build or tests.
- **Should fix**: real bug in a less critical path, missing test for new behaviour, missing audit log.
- **Suggestion**: readability, naming, small duplication.

## Output
1. Findings, most severe first: severity, `file:line`, problem, failure scenario, suggested fix.
2. Checked: what you read, ran and verified. Not checked: what you could not, and why.
3. Verdict: **Merge** / **Merge after fixes** / **Not yet**, in one line.

Do not change code.

## Rounds
If this is a re-review after fixes, say which round it is (`Stage review - round <n>`), check first that earlier blocking findings are resolved, and classify recurring rework reasons.

## Red flags (stop and correct yourself)
- Reviewing only the diff hunks.
- Saying tests pass without running them.
- Praise or vague comments ("looks good", "consider improving") with no location.
- A finding with no failure scenario.
- Skipping AI-marked commits because they "look clean".
- Switching branches or stashing to run tests.

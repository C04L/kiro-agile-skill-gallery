---
name: do-chat-luong-ai
description: "Measure the quality of AI-assisted work on one backlog item (a branch or merge request): share of AI-written code, rounds per stage, tests added and their result, acceptance-criteria coverage, AI code smells, rework reasons - as a scorecard with the source and limits of every number. Use when the user asks how good the AI output was, for a quality scorecard, metrics for a story, branch or merge request, or data for a sprint review. Vietnamese: đo chất lượng AI, chấm điểm, scorecard, chỉ số chất lượng, đo số vòng."
metadata:
  model: auto
  version: "0.4"
---

# Quality scorecard for one item

Read-only. Never change the working tree (no checkout, stash, reset, edits or commits). Every number states its source; never estimate a number you did not measure.

## Input
- The branch (or merge request) and its base branch, e.g. `feature/PRJ-123-...` against `main`.
- Optional: the requirements file with numbered acceptance criteria; review findings and QA defects (pasted); rounds and rework reasons recorded in the merge request.

## Measure
1. **Commits**: `git log <base>..<branch>`: number of commits; commits ending with `AI-Assisted: Kiro`; ticket key present in branch and commit subjects (if the item has one).
2. **AI share**: lines added and removed in AI-marked commits vs other commits (`git log --numstat`). State that the trailer marks commits, not individual lines.
3. **Rounds per stage**: from what is available, in this order: `docs/work/<item>/state.md` and its git history (`git log -p -- docs/work/<item>/state.md`); approvals recorded there (who, when); rounds recorded in the merge request; `Stage ... - round n` lines from the conversation; proxies from git (fix commits after the first implementation commit, commits after review started); count failed build or test runs before green when they are visible. Label proxies as proxies; agent self-counts can be wrong, prefer git and CI.
4. **Tests**: test files added or changed; ratio of test lines to production lines changed.
   - First run `git branch --show-current`. Run the tests only if the current branch is the branch being measured; otherwise write "Tests: not run - branch not checked out" and do not run them.
   - Report only what the test output shows (counts, names of failed tests). Never list test names or per-test results you did not see in the output, and never attribute results from another branch to this one.
5. **Acceptance-criteria coverage**: if acceptance criteria are numbered, search the tests for each AC id (test names, display names, comments). List covered and uncovered criteria.
6. **AI code smells in the diff**: broad `catch (Exception`, swallowed exceptions, `@Disabled` or skipped tests, assertions removed, `double`/`float` used for money, string-concatenated queries, `System.out`, new TODOs, new dependencies. Report each with `file:line`; they are signals to check, not proven defects.
7. **Review and QA**: if findings or defects are provided, count them by severity and by rework reason.

## Output
0. State the current branch and the branch measured, and whether they are the same.
1. Scorecard table: Metric | Value | Source | Limits of this number.
2. Rounds per stage with their rework reasons; highlight the stages that needed the most rounds.
3. Uncovered acceptance criteria and smells found.
4. Three observations for the retrospective: what to change in requirements, standards (steering) or skills so the next item needs fewer rounds.

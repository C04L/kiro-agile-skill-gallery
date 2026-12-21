---
name: lead-chia-viec
description: "Split a requirement or spec into tasks for the team: each task at most one day with a verifiable output and done criteria, dependencies, risks, parallel work, and which tasks suit Kiro. Use when the user asks to break down, plan or estimate work. Vietnamese: chia việc, chia task, lập kế hoạch, phân rã yêu cầu."
metadata:
  model: sonnet
  version: "0.4"
---

# Split work into tasks

## Steps
1. Read the requirement or spec (pasted, or a spec's requirements.md / design.md). If key decisions are missing, list them as blocking questions first.
2. Split the work into tasks of at most one day. Prefer thin vertical slices that deliver working behaviour end to end over horizontal layers.
3. For each task give:
   - a verifiable output (a passing test, a working API, a screen);
   - at most 3 acceptance criteria, linked to the requirement's AC ids (AC-1, AC-2, ...) where they exist;
   - verification: the repo's test command or the manual check that proves it;
   - files likely touched;
   - size: XS (1 file), S (1–2), M (3–5), L (5–8). Split L and larger, and any task whose title joins two outcomes with "and";
   - done criteria: tests written and passing, code reviewed, migration and rollback checked where relevant.
4. Mark dependencies, what can run in parallel, and the order that removes the biggest risks first (unknown integrations, migrations, performance). Each task leaves the system working.
5. Add a checkpoint after every 2–3 tasks: full test suite green, the application builds, the main flow works end to end, short team review before continuing.
6. Review focus: list up to 5 inputs or conditions the requirement implies but no task's tests cover yet (e.g. two requests at the same time, the midnight cut-off, a duplicate message), each with the behaviour a reasonable user would expect and the task that should add its test.
7. For each task, say whether Kiro can do most of it or a person should lead, and why (e.g. unclear business rule, production change, security, cross-team contract).

## Where to write
If the work belongs to an item (it has a ticket key or a record in `docs/work/`), read `docs/work/<item>/requirements.md` (and `design.md` if present) and write the plan to `docs/work/<item>/tasks.md`. Then present the planning approval gate and stop.

## Output
A table: Task | Size | Files likely touched | Acceptance criteria (AC ids) | Verification | Depends on | Parallel with | Risk | Kiro or person, and why.
Then the checkpoints, the review focus, the blocking questions and the assumptions.

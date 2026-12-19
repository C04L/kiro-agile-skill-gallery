---
name: lead-chia-viec
description: "Split a requirement or spec into tasks for the team: each task at most one day with a verifiable output and done criteria, dependencies, risks, parallel work, and which tasks suit Kiro. Use when the user asks to break down, plan or estimate work. Vietnamese: chia việc, chia task, lập kế hoạch, phân rã yêu cầu."
metadata:
  model: sonnet
  version: "0.3"
---

# Split work into tasks

## Steps
1. Read the requirement or spec (pasted, or a spec's requirements.md / design.md). If key decisions are missing, list them as blocking questions first.
2. Split the work into tasks of at most one day. Prefer thin vertical slices that deliver working behaviour end to end over horizontal layers.
3. Give each task a verifiable output (a passing test, a working API, a screen) and done criteria: tests written and passing, code reviewed, migration and rollback checked where relevant.
4. Mark dependencies, what can run in parallel, and the order that removes the biggest risks first (unknown integrations, migrations, performance).
5. For each task, say whether Kiro can do most of it or a person should lead, and why (e.g. unclear business rule, production change, security, cross-team contract).

## Where to write
If the item has a ticket key, read `docs/work/<ticket>/requirements.md` (and `design.md` if present) and write the plan to `docs/work/<ticket>/tasks.md`. Then present the planning approval gate and stop.

## Output
A table: Task | Output that proves it is done | Done criteria | Depends on | Parallel with | Risk | Kiro or person, and why.
Then the blocking questions and assumptions.

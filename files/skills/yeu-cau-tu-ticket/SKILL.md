---
name: yeu-cau-tu-ticket
description: "Turn a ticket or business request into a structured requirements document (user story, numbered EARS acceptance criteria, measurable non-functional requirements), ready to use as requirements for a spec. Use when the user pastes a ticket, user story or business request and wants requirements, acceptance criteria or a spec. Vietnamese: viết yêu cầu từ ticket, tiêu chí chấp nhận, user story, đặc tả yêu cầu."
metadata:
  model: sonnet
  version: "0.8"
---

# From ticket to requirements

## Input
The ticket or request text, pasted by the user (real data removed). If the user gives only a ticket key, ask them to paste the content. To only list open questions, use `ba-lam-ro-yeu-cau` instead.

## Steps
0. Scope check: if the request bundles capabilities that could be delivered and tested separately (each with its own users, data or group of acceptance criteria, e.g. setting a limit, notifications and monthly reports), propose splitting it into separate stories with a build order, and ask the user before writing criteria for all of them. Skip this for a single capability.
1. Summarize the business goal in 2–3 sentences.
2. List unclear points. If one affects the core business behaviour, ask the user before continuing; otherwise record it as an assumption.
3. Write the user story: "As a <role>, I want <action>, so that <benefit>". Add one story per distinct role if needed.
4. Write acceptance criteria, numbered (AC-1, AC-2, ...), in EARS form:
   - ubiquitous: `THE SYSTEM SHALL <behaviour>`
   - event: `WHEN <trigger> THE SYSTEM SHALL <behaviour>`
   - state: `WHILE <state> THE SYSTEM SHALL <behaviour>`
   - unwanted behaviour: `IF <condition> THEN THE SYSTEM SHALL <behaviour>`
   - optional feature: `WHERE <feature is enabled> THE SYSTEM SHALL <behaviour>`
   Each criterion states one behaviour, is testable and uses concrete values. No vague words (fast, easy, user-friendly, appropriate, etc.).
5. Cover unhappy paths: invalid input, insufficient balance or limits, duplicates, timeouts of dependent systems, reversals.
6. Write non-functional requirements with measurable targets where the ticket or banking practice needs them: permissions, audit logging, masking of sensitive data, performance (e.g. p95 latency, throughput), availability, data retention, regulatory constraints.
7. List assumptions and a short glossary of business terms used.
8. Out of scope: an explicit list of what this story will not do, so nobody builds it by accident.
9. Boundaries for whoever implements it: **always** (e.g. audit-log every change of a limit), **ask first** (e.g. schema change, new dependency), **never** (e.g. log a full account number).

## Rounds
This is the refinement stage. Each revision after BA or PO feedback is one round. End each round with `Stage refinement - round <n> - <what changed> - <what remains>`.

## Where to write
If the work belongs to an item (it has a ticket key or a record in `docs/work/`), read `docs/work/<item>/questions.md` for the answers (do not proceed past blocking questions without an answer) and write the document to `docs/work/<item>/requirements.md`. Then present the refinement approval gate and stop.

## Output
A Markdown document with the sections above. Keep the EARS keywords (WHEN, WHILE, IF, THEN, WHERE, THE SYSTEM SHALL) in English; write the rest in the user's language. If the user wants to continue with a spec, suggest opening a Spec session and using this document as input for requirements.md.

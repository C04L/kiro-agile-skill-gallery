---
name: giai-thich-code
description: "Explain existing (legacy) code to someone new to it - a file, a module or a business flow in a large, long-lived business system - with evidence, a flow diagram and risk points, then answer follow-up questions in the same session. Use when the user asks to explain, understand, walk through or onboard onto existing code. Vietnamese: giải thích code, đọc hiểu code cũ, luồng xử lý, module này làm gì."
metadata:
  model: auto
  version: "0.4"
---

# Explain code

## Input
A file, class, module or flow description (e.g. "the money transfer flow"). If none is given, use the open file. If the scope is too large to read fully (e.g. a whole service), propose narrowing it before reading.

## Steps
1. Find the entry points (controllers, consumers, scheduled jobs, UI actions) and follow the calls until the scope ends. Read code; do not guess about code you have not read.
2. Note configuration that changes behaviour (properties, feature flags, database-driven rules).
3. Write the first explanation with the full structure below.
4. Do not change code at any point in this conversation unless the user asks.

## Output (first explanation)
- **Summary**: 3–5 sentences on what this does in business terms.
- **Main flow**: numbered steps, each with `File.java:method`.
- **Unhappy paths**: validation failures, exceptions, timeouts, retries, compensations.
- **Diagram**: a Mermaid sequence or flowchart of the main flow.
- **Data**: tables, entities, topics, cache keys and external APIs read or written.
- **Watch out for**: transaction boundaries, concurrency, error-prone spots, duplication, TODOs, untested code.
- **Not read**: parts you skipped that could change the picture.
- **Open questions**: what the code cannot answer and a domain expert should.

## Save for reuse
Before explaining, check `docs/knowledge/` for an existing summary of this module and say whether it is current (compare with the code). After the first explanation, offer to save it to `docs/knowledge/<module>.md` with the commit it describes. Save only if the user agrees.

## Follow-up questions in the same session
- Answer briefly and only what was asked; do not repeat the full structure.
- Keep citing `file:method` as evidence and keep separating what the code shows from what you infer.
- Draw a new diagram only for a new flow with more than four steps.

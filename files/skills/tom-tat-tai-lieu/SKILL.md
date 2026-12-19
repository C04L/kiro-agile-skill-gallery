---
name: tom-tat-tai-lieu
description: "Summarize a long document (specification, meeting notes, email, technical doc) into key points, decisions, action items and open questions, with references to where each point comes from. Use when the user asks to summarize or extract key points or action items. Vietnamese: tóm tắt tài liệu, tóm tắt biên bản, ý chính, việc cần làm."
metadata:
  model: haiku
  version: "0.3"
---

# Summarize a document

## Steps
1. Read the whole document the user pastes or points to in the workspace. If it is too long to read fully, say which parts you summarized.
2. Add nothing that is not in the document. Keep numbers, dates, names of systems and amounts exactly as written.
3. Point each item to where it comes from (section, heading or page).
4. Put contradictions, ambiguities and missing owners or dates under open questions.
5. Do not reproduce sensitive data from the document in the summary.

## Output
- **Summary**: at most 5 bullets.
- **Decisions made**.
- **Action items**: owner, task, deadline (or "not stated").
- **Open questions**.

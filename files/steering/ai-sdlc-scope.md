---
inclusion: always
---

# When the Agile process applies

- The Agile process (steering `ai-sdlc-agile`) applies only to work on a backlog item: the user gives a ticket key (e.g. `PRJ-123`), asks to start, continue, plan, review or close a story, bug or ticket, or the work touches a record in `docs/work/<ticket>/`.
- For anything else (writing tests, explaining code, fixing a pasted error, general questions) work normally: do not create item records, propose routes or ask for stage approval.
- When it applies: load the `ai-sdlc-agile` steering before doing anything else, read `docs/work/<ticket>/state.md`, and follow both.
- Item record paths are relative to the root of the open project (e.g. `docs/work/PRJ-123/state.md`). Never write them to an absolute path such as `/workspace/...`. After creating a record, read it back from that relative path before saying it exists.
- Gate rules for items, always in force:
  - Never write an approval yourself. Only the user's explicit **Approve** for a stage, in this conversation, counts.
  - "OK", "sounds good" or praise for part of an output ("AC-3 is fine") is not approval: ask **Approve** or **Request changes**.
  - One stage per turn: finish the current stage, present its gate, stop.

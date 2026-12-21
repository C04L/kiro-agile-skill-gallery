---
inclusion: always
---

# When the Agile process applies

- The Agile process (steering `ai-sdlc-agile`) applies only to work on a backlog item: the user gives a ticket key (e.g. `PRJ-123`), asks to start, continue, plan, review or close a story, bug or ticket, asks to build a new feature or change how a business function behaves, or the work touches a record in `docs/work/<item>/`. The user does not need to use fixed wording or have a ticket key.
- For anything else (a single task such as writing tests, explaining code, fixing a pasted error, general questions) work normally: do not create item records, propose routes or ask for stage approval.
- When it applies: load the `ai-sdlc-agile` steering before doing anything else, read `docs/work/<item>/state.md` if it exists, and follow both.
- `<item>` is the ticket key when the user gives one. Without a key, do not stop to ask for one and never invent one (no `PRJ-1`, `TMP-001`): name the item with 3-6 lowercase words from the request, no accents, joined by hyphens (e.g. `docs/work/xem-lich-su-giao-dich/`). Before creating it, look in `docs/work/` for a record of the same work. When proposing the route, state the name and say the user can change it or give a ticket key at any time.
- Item record paths are relative to the root of the open project (e.g. `docs/work/PRJ-123/state.md`). Never write them to an absolute path such as `/workspace/...`. After creating a record, read it back from that relative path before saying it exists.
- Gate rules for items, always in force:
  - Never write an approval yourself. Only the user's explicit **Approve** for a stage, in this conversation, counts.
  - "OK", "sounds good" or praise for part of an output ("AC-3 is fine") is not approval: ask **Approve** or **Request changes**.
  - One stage per turn: finish the current stage, present its gate, stop.

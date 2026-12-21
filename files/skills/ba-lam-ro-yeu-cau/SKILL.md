---
name: ba-lam-ro-yeu-cau
description: "List the open questions in a requirement before anyone writes requirements or code: summarize it, then group and prioritize the questions to ask the requester. Only questions, no requirements document. Use when the user pastes a requirement, ticket or request and asks what is unclear or what to ask back. Vietnamese: làm rõ yêu cầu, câu hỏi làm rõ, điểm chưa rõ, cần hỏi lại gì."
metadata:
  model: auto
  version: "0.3"
---

# Clarify a requirement

Use this to find gaps. To write the requirements document itself, use `yeu-cau-tu-ticket`.

## Steps
1. Summarize the requirement in 3 sentences.
2. List the questions to ask the requester, grouped by:
   - scope and actors (who, which channels, which products or customer types);
   - business rules (conditions, limits, fees, rounding, cut-off times, statuses);
   - data (sources, formats, retention, volumes);
   - exceptions and errors (failures of dependent systems, duplicates, reversals);
   - permissions and approvals (roles, maker–checker);
   - non-functional (performance targets, availability, audit, masking);
   - compliance and reporting (internal rules, banking or industry regulations, reports affected).
3. For each question, give one line on why it matters (what changes depending on the answer) and mark it **Blocking** (cannot design without it) or **Can assume** (with the assumption you would make).
4. If the open repo has related code, point to the modules likely affected.

Do not assume answers silently and do not write user stories or acceptance criteria.

## Where to write
If the work belongs to an item (it has a ticket key or a record in `docs/work/`), write the questions to `docs/work/<item>/questions.md` (create the record if needed) in this format, then show them:

```
## Q1. [PO/BA] <short title> - Blocking
<question> (why it matters: <one line>)
A. <option>
B. <option>
X. Other (please specify)
[Answer]:
```

Fill each `[Answer]:` only with the user's reply word for word; never answer yourself. If an option seems obvious, add `Suggested: <letter> - <reason>` above `[Answer]:` and still ask. If an answer is blank, ambiguous or contradicts another, ask again. On resume, continue from unanswered questions; never recreate the file.

## Output
Summary; blocking questions first, then the rest by group, each with its reason; affected modules (if any).

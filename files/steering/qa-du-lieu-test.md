---
inclusion: manual
---

# Rules: test data

Apply these rules to all test data you create in this conversation (fixtures, SQL inserts, JSON payloads, CSV files, mocks):

- Obviously fake values only: names like `Nguyen Van Test`; CCCD `000000000001`; account numbers `0000000001`; phone `0900000001`; emails on `example.com`; card numbers `0000 0000 0000 0001` (never Luhn-valid). Never copy or derive data from production.
- Each data set covers valid, edge and invalid cases unless the user asks otherwise, and labels each record or block with the case it covers.
- Edge cases, where relevant:
  - numbers: zero, negative, minimum and maximum, maximum precision and scale, rounding boundaries (e.g. x.xx5);
  - text: empty, whitespace only, maximum length and one over, Vietnamese with diacritics (`Nguyễn Thị Ánh`), mixed scripts, leading zeros in codes;
  - dates and times: month end, leap day, year end, cut-off time ± 1 second, time-zone boundaries;
  - state: duplicates, already processed, cancelled, concurrent updates to the same record;
  - security: SQL and script injection strings, overlong input, access to another user's record.
- Money values are decimal strings or `BigDecimal`, never floating point.
- Data is deterministic (fixed ids and timestamps) and respects referential integrity; state the order to load it and how to clean it up.
- For SQL, follow the schema found in the repo (table and column names, constraints). For JSON, follow the DTOs and their validation rules.
- For volume or performance data, generate it with a script and state the row counts, rather than writing rows by hand.

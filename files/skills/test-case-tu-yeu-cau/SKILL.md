---
name: test-case-tu-yeu-cau
description: "Design test cases from requirements, user stories or acceptance criteria using equivalence partitioning, boundary values, decision tables and state transitions - main, edge, error, permission and security cases - as a traceable table for a test management tool. Use when the user asks for test cases, test scenarios or a test plan. Vietnamese: viết test case, kịch bản kiểm thử, test case từ yêu cầu."
metadata:
  model: auto
  version: "0.3"
---

# Test cases from requirements

## Steps
1. Read the requirements the user gives (pasted, or a spec's requirements.md). List the acceptance criteria you will cover.
2. Design cases with these techniques, as they apply:
   - equivalence partitioning for each input (valid and invalid classes);
   - boundary value analysis (minimum, maximum, just inside, just outside; amounts with decimals and rounding);
   - decision tables for combinations of business rules;
   - state transitions for statuses (e.g. collected → refunded; refunded → refunded must be rejected).
3. Add:
   - error cases: wrong format, dependent system timeout or error, duplicate submission, concurrent update;
   - permission cases: user without the role; user accessing another customer's record;
   - security cases: injection strings, overlong input;
   - non-functional checks stated in the requirements (audit log written, data masked, response time).
4. Every acceptance criterion has at least one case; every case traces to a criterion. Expected results are precise and verifiable (exact status, message code, amounts, records written), never "works correctly".
5. Use fake test data. Note which criteria cannot be tested yet and why.

## Output
A table: TC ID | Criterion | Technique | Title | Preconditions | Steps | Data | Expected result | Priority (High: money, security, data integrity; Medium: main business flows; Low: cosmetic).
After the table: criteria not yet covered, and assumptions.

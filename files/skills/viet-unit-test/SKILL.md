---
name: viet-unit-test
description: "Write unit tests for the open class or function (Java JUnit 5 + Mockito, or Angular/TypeScript with the repo's test setup) that check behaviour, edge and error cases, run them and report the real result. Use when the user asks to write, add or improve unit tests or coverage. Vietnamese: viết unit test, viết test, thêm test, tăng coverage."
metadata:
  model: sonnet
  version: "0.6"
---

# Write unit tests

## Steps
1. Identify the target (open file or the name given) and the test setup the repo uses: framework, assertion library, mocking, naming, folder layout (read `pom.xml`, `package.json`, existing tests). Match existing tests.
2. Read the target and list the behaviours to test before writing:
   - happy path for each public method;
   - every branch and every exception the code throws;
   - boundaries: null, empty, zero, negative, maximum, amounts with decimals and rounding, dates at cut-off and time-zone boundaries;
   - interactions that are the behaviour itself (e.g. "does not credit when already refunded").
   Show the list to the user if it has more than 10 cases.
3. Write the tests:
   - arrange–act–assert, one behaviour per test, a name that states the behaviour (`shouldRejectWhenBalanceTooLow`);
   - assert values and state precisely (money with `compareTo` or `isEqualByComparingTo`), not only "not null"; verify mock interactions only when the interaction is the behaviour;
   - mock external dependencies (repositories, HTTP clients, Kafka); never call real systems;
   - deterministic: fixed `Clock`, no `sleep`, no real network, fake data only.
4. Check each test would fail if the logic were wrong (e.g. mentally flip a condition). Rewrite tests that would still pass.
5. Run the tests with the repo's command: wrapper first (`./mvnw` or `mvnw.cmd`, e.g. `mvnw.cmd -q -Dtest=ClassNameTest test`), otherwise `mvn`; for Angular, the repo's test script. Shell commands ask the user before running.
6. If a test fails because the production code is wrong, report it as a probable bug; do not change production code without the user's agreement. Never disable, skip or weaken a test to make it pass.

## Rounds and traceability
- If the item has numbered acceptance criteria, put the AC id in each test's name or display name (e.g. `@DisplayName("AC-2: rejects when balance too low")`).
- Each run that fails and is fixed is one implementation round. End each round with `Stage implementation - round <n> - <what changed> - <what remains>`.

## Output
New or updated test files; a table of test cases (name, behaviour checked); the real run result (pass/fail counts); probable bugs found. Never say tests ran if they did not.

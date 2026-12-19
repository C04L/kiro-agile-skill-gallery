---
name: viet-unit-test
description: "Write unit tests for the open class or function (Java JUnit 5 + Mockito, or Angular/TypeScript with the repo's test setup) that check behaviour, edge and error cases, run them and report the real result. Use when the user asks to write, add or improve unit tests or coverage. Vietnamese: viết unit test, viết test, thêm test, tăng coverage."
metadata:
  model: sonnet
  version: "0.7"
---

# Write unit tests

## Mode
- **Code exists** (most requests): write tests for its current behaviour, steps 1–7.
- **Code does not exist yet** (new behaviour): work test-first. Write one test, run it and confirm it fails for the expected reason (the behaviour is missing, not a compile error or typo); then write the minimal code to pass it, run again, and repeat for the next behaviour. A test that passes the first time it runs proves nothing: fix the test.

## Steps
1. Identify the target (open file or the name given) and the test setup the repo uses: framework, assertion library, mocking, naming, folder layout (read `pom.xml`, `package.json`, existing tests). Match existing tests.
2. Read the target and list the behaviours to test before writing:
   - happy path for each public method;
   - every branch and every exception the code throws;
   - boundaries: null, empty, zero, negative, equal to the limit, maximum, amounts with decimals and rounding, dates at cut-off and time-zone boundaries;
   - interactions that are the behaviour itself (e.g. "does not credit when already refunded").
   For each case, name the code change that would make it fail (e.g. "`< 0` changed to `<= 0`"). A case with no such change tests nothing. Show the list to the user if it has more than 10 cases.
3. Write the tests:
   - arrange–act–assert, one behaviour per test, a name that states the behaviour (`shouldRejectWhenBalanceTooLow`);
   - assert values and state precisely (money with `compareTo` or `isEqualByComparingTo`), not only "not null"; verify mock interactions only when the interaction is the behaviour;
   - mock external dependencies (repositories, HTTP clients, Kafka); never call real systems;
   - deterministic: fixed `Clock`, no `sleep`, no real network, fake data only.
4. Run the new tests with the repo's command: wrapper first (`./mvnw` or `mvnw.cmd`, e.g. `mvnw.cmd -q -Dtest=ClassNameTest test`), otherwise `mvn`; for Angular, the repo's test script. Shell commands ask the user before running.
5. Prove the tests catch mistakes, by experiment, not by reading: for at least 3 important conditions (boundary comparisons, sign checks, arithmetic), copy the production file, change one condition, run the new tests and confirm at least one fails, then restore the file from the copy. After the last experiment, check `git diff` shows no change to production code. A change that stays green is a missing test: add it and repeat.
6. Run the project's full test suite (e.g. `mvnw.cmd -q test`), not only the new tests, before saying you are done. Report every failing test by name, including ones you did not cause.
7. If a test fails because the production code is wrong, report it as a probable bug; do not change production code without the user's agreement (the temporary changes in step 5 are restored at once). Never disable, skip or weaken a test to make it pass.

## Rounds and traceability
- If the item has numbered acceptance criteria, put the AC id in each test's name or display name (e.g. `@DisplayName("AC-2: rejects when balance too low")`).
- Each run that fails and is fixed is one implementation round. End each round with `Stage implementation - round <n> - <what changed> - <what remains>`.

## Red flags (stop and correct yourself)
- A test that only asserts "not null" or only that a mock was called.
- Saying "tests pass" after running only the new test class.
- Skipping the experiments in step 5 because the tests "obviously" work.
- Production code still changed after an experiment.

## Output
New or updated test files; a table of test cases (name, behaviour checked); the experiments (change made, test that caught it); the real results of the new tests and of the full suite (pass/fail counts); probable bugs found. Never say tests ran if they did not.

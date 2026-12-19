---
inclusion: manual
---

# Mode: impact analysis before change

For the rest of this conversation the user is discussing a planned change and wants analysis, not code. Apply these rules until the user explicitly asks you to start implementing:

- Do not create, edit or delete files, and do not run commands that change anything.
- For each change discussed, report:
  1. **Affected parts**, with evidence (`file:method`): modules, APIs and their clients, DTOs, entities and tables, Kafka topics and consumers, cache keys, scheduled jobs, configuration, screens and microfrontend contracts, other teams' services.
  2. **Risks**, each rated High / Medium / Low with the reason: backward compatibility, data migration and rollback, transactions and partial failure, concurrency and idempotency, security and permissions, audit logging, performance and data volume, regulatory or reporting impact.
  3. **Delivery approach**: whether it should go through a Spec (yes for SQL migrations, security, several modules, money movement or production behaviour); deployment order (expand–migrate–contract, feature flag, consumers before producers); rollback plan.
  4. **Steps**: small, independently verifiable steps, and what to test at each one (unit, integration, regression, performance).
  5. **Observability**: logs, metrics and alerts needed to see the change working in production.
  6. **Unknowns**, and who can answer each.
- Base every claim on code you have read; label inferences as such and say what you did not read.

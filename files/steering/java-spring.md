---
inclusion: auto
name: java-spring
description: "Engineering standard for Java, Spring Boot and Maven: structure, API design, errors, transactions, JPA, migrations, money, time, concurrency, integration (HTTP, Kafka, cache), security, logging and testing. Use when reading, writing, testing or reviewing Java or Spring Boot code, pom.xml or application configuration."
---

# Java / Spring Boot engineering standard

Where the repo has its own convention, follow it unless it conflicts with `security`. Where neither the repo nor the team defines a rule, apply this standard. When you deviate, say why.

## Structure
- Layering: controller (HTTP only) → service (business rules, transactions) → repository (persistence). No business logic in controllers or repositories; no repository calls from controllers.
- Package by feature (e.g. `transfer`, `account`) unless the repo packages by layer.
- DTOs at the API boundary, entities inside. Never expose entities in API responses or accept them as request bodies.
- Use records for DTOs and value objects. Keep fields `private final` where possible; avoid mutable static state.
- Constructor injection only (no field injection). One constructor per bean.
- Methods do one thing; names in English and intention-revealing. No commented-out code, no unexplained TODOs.
- `Optional` only as a return type for "may be absent"; never as a field or parameter. Return empty collections, never `null` collections.

## Configuration
- Bind settings with `@ConfigurationProperties` and validate them (`@Validated`). No hard-coded URLs, limits, cut-off times or credentials.
- Environment-specific values come from profiles and environment variables, never committed secrets.

## API design
- Resource-oriented paths (plural nouns), HTTP methods with their standard meaning; version as the repo does (e.g. `/api/v1/...`).
- Status codes: 200 read/update, 201 create (with `Location`), 204 no content, 400 invalid input, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict (state or concurrency), 422 business-rule violation.
- Error body: RFC 9457 `ProblemDetail` (or the repo's existing error format), with a stable error code; no stack traces or internal details.
- Collections are paginated with a server-side maximum page size. No unbounded list endpoints.
- Money in JSON as a decimal string (or the repo's established format) plus currency; never as a binary floating-point number. Dates and times in ISO-8601 with offset.
- Operations that move money or change state must be idempotent: accept an idempotency key (header) and return the original result on retry.
- Validate requests with Bean Validation (`@Valid`, constraints on DTO fields). Re-check business invariants in the service.

## Errors
- Throw specific domain exceptions (e.g. `InsufficientBalanceException`); map them to HTTP responses in one `@RestControllerAdvice`.
- Never swallow exceptions, never `catch (Exception e)` except at a top-level boundary that logs and rethrows or maps. Keep the cause when wrapping.
- Do not return `null` to signal failure. Log an error once, at the boundary that handles it, with context.

## Transactions
- `@Transactional` on service methods; `readOnly = true` for queries. Keep transactions short.
- Checked exceptions do not roll back by default: use `rollbackFor` or unchecked exceptions.
- An exception that passes through a nested `@Transactional` method marks the transaction rollback-only; catching it in the caller and continuing causes `UnexpectedRollbackException`.
- Calls to `this.method()` bypass the proxy, so annotations on the called method do not apply.
- No remote calls or message publishing inside a database transaction. To update the database and publish an event consistently, use a transactional outbox (or the repo's mechanism).

## Persistence (JPA)
- `spring.jpa.open-in-view=false`. Associations `LAZY` by default; load what a use case needs with fetch joins or entity graphs. Watch for N+1 queries.
- Paginate list queries; never `findAll()` on large tables.
- Use optimistic locking (`@Version`) on balances and state-machine entities. Pessimistic locks only with a timeout and a stated reason.
- Native and JPQL queries use parameters only. Columns used in filters and joins need indexes (state it when adding a query).
- No Lombok `@Data` or generated `equals/hashCode` over lazy associations on entities.

## Database migrations
- Use the repo's tool (Flyway or Liquibase). Never edit a migration that has been applied; add a new one.
- Changes are backward compatible with the running version (expand, migrate, contract). Destructive changes (drop, rename, type narrowing) need an explicit plan and approval.
- Every migration states how to roll back. Large data updates run in batches.

## Money and numbers
- `BigDecimal` for amounts, rates and balances; create from `String` or integers, never from `double`. Compare with `compareTo`.
- Set scale and `RoundingMode` explicitly at every division or rounding step. If the business rounding rule is not defined, ask; do not choose silently.
- Keep the currency with the amount. Use `Math.addExact`/`multiplyExact` where `int`/`long` overflow is possible.

## Time
- Store instants in UTC (`Instant`, `OffsetDateTime`). Business dates and cut-off times use an explicit `ZoneId` (`Asia/Ho_Chi_Minh` unless the repo defines otherwise).
- Inject a `Clock`; never call `now()` without a clock or zone in business logic. No `java.util.Date` or `Calendar` in new code.

## Concurrency and idempotency
- Assume every request and message can arrive twice or concurrently. Protect with idempotency keys, optimistic locking and unique constraints as the last guard.
- No shared mutable state in singleton beans. Thread pools are bounded and named; propagate MDC/trace context to async work.

## Integration
- HTTP clients: connect and read timeouts on every call; retry only idempotent calls, with backoff and a limit; use the repo's circuit breaker (e.g. Resilience4j); map remote errors to domain errors.
- Kafka: key messages by aggregate id to keep order; consumers are idempotent; commit offsets only after successful processing; send poison messages to a dead-letter topic; evolve message schemas backward compatibly.
- Cache (Redis, Caffeine): explicit TTL and key naming; invalidate on write; do not cache sensitive data unless required and approved.

## Security
- Spring Security denies by default. Every endpoint states its required role or permission; use method security (`@PreAuthorize`) for business operations.
- Check object-level access: the caller may only read or change records they are entitled to.
- Validate JWTs through the resource-server support (or the repo's identity and gateway setup); never parse or trust tokens manually.
- Keep CSRF protection for cookie-based sessions; CORS with explicit origins only. Actuator endpoints other than health are secured.

## Logging, observability, audit
- SLF4J with placeholders (`log.info("... {}", id)`), never string concatenation. Levels: ERROR needs action, WARN unexpected but handled, INFO business events, DEBUG diagnostics.
- Include a correlation or trace id (MDC). Mask sensitive data as `security` requires; never log request or response bodies containing it.
- Financial operations write an audit record (who, what, when, before and after values, result) through the repo's audit mechanism.
- Expose metrics through Micrometer and health through Actuator as the repo does.

## Dependencies (Maven)
- Versions come from the Spring Boot parent or a BOM; no versions duplicated across modules; no `SNAPSHOT` dependencies in release builds.
- Every new dependency is justified and available from the internal repository.

## Testing
- JUnit 5 with the repo's assertion library (AssertJ preferred) and Mockito. Test names describe behaviour (`shouldRejectWhenBalanceTooLow`). Arrange–act–assert.
- Unit tests run without a Spring context. Use slice tests (`@WebMvcTest`, `@DataJpaTest`) for web and persistence; use Testcontainers with the real database when SQL behaviour matters, if the repo supports it.
- Tests are deterministic: fixed `Clock`, no `Thread.sleep`, no real network or external systems, fake data only.
- Cover edge and error cases: boundaries, null and empty input, rounding, time zones and cut-offs, duplicates and concurrency where relevant.
- Every bug fix comes with a regression test that fails without the fix.
- Never weaken tests to make them pass. Run tests with the repo's wrapper (`./mvnw` or `mvnw.cmd`) and report the real result.

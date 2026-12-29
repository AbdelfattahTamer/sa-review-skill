# Backend checklist (Java, Spring Boot)

## Controllers and DTOs
- Endpoints return DTOs, never JPA entities
- Meaningful status codes, not 200 for everything, and no stack traces in responses
- Request bodies have `@Valid` and Bean Validation constraints
- Request data is bound to a DTO and mapped explicitly, never bound to an entity
- No business logic in controllers

## Services and transactions
- Sensible `@Transactional` boundaries, `readOnly = true` for queries, `rollbackFor` when a checked exception must roll back
- `@Transactional`, `@Async` and `@Cacheable` do nothing when the method is called from inside the same bean. `@Transactional` also does nothing on a `private` or `final` method. Protected and package-private methods work from Boot 3 on.
- No outbound HTTP call inside a transaction
- Constructor injection, not field `@Autowired`
- Beans are singletons: no mutable instance state that is not thread-safe
- An operation that a client, gateway or queue can repeat is idempotent, enforced by a unique constraint and not only by a check before the insert
- `@Version` where two users can update the same row

## Persistence (JPA, Hibernate)
- N+1: lazy associations touched per row. Use `JOIN FETCH`, `@EntityGraph` or batch fetching.
- No unbounded reads: `findAll()` and custom queries on growing tables take a `Pageable`
- Projections or DTO queries instead of whole object graphs. No `FetchType.EAGER` by default.
- Bound parameters only, never input concatenated into JPQL or SQL
- Foreign keys and common filter columns have an index
- Migrations are versioned and reversible, do not edit one that has already run, and do not lock a large table. No `ddl-auto: update` in production.

## Security
- Every new or changed endpoint has the authentication and authorization it needs. Open `SecurityFilterChain` and look for `@PreAuthorize`, because an existing rule may already cover the new path.
- Ownership is checked against the signed-in user, never against an ID the client sent
- No secrets in `application*.yml`, `application*.properties` or code. No secrets or personal data in logs.
- CSRF setting fits how the client signs in. No hand-written cryptography. No outbound URL built from user input (SSRF).

## Resilience
- Connect and read timeouts on every outbound call (`RestTemplate`, `RestClient`, `WebClient`, Feign). `new RestTemplate()` has none. Clients made from Boot's injected builders may get theirs from `spring.http.client*` properties.
- Retries with backoff only on repeatable calls. A circuit breaker where a dependency can be slow or down.
- A failing side call, such as a notification, does not fail the main operation unless it must

## Error handling, logging and configuration
- One `@RestControllerAdvice` with one error shape. No swallowed exceptions. No internal messages sent to the client.
- SLF4J, not `System.out` or `printStackTrace()`
- Settings come from `@ConfigurationProperties` or profiles, not from hardcoded values

## Correctness and tests
- `equals`, not `==` or `!=`, for strings and boxed numbers
- `Optional` without a blind `.get()`. Resources in try-with-resources.
- Scheduled jobs: safe when two instances run, safe to run twice, bounded in what they change
- New logic has tests (`@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest`, Mockito), including the failure path
- Names and structure match the code around them. No dead code.

## Severity here
CRITICAL: security vulnerability, data loss, broken access control, broken functionality. HIGH: likely bug, transaction or concurrency gap, N+1 on a hot path, missing edge case. MEDIUM: maintainability, performance concern.

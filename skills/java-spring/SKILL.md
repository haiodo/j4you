---
name: java-spring
description: Spring Boot 3.x/4.x and Spring Framework 6/7 on Java 17+. Use for MVC, WebFlux, Data JPA, Hibernate, Security, JWT, OAuth2, @RestController, @Service, @Transactional, Actuator, tests. Boot 3 vs 4 breaks, N+1, reactive, security.
user-invocable: true
license: MIT
metadata:
  version: "1.0.0"
  updated: "2026-12"
  sources: "Spring Boot 4.0 Migration Guide; Boot 3.5/4.0, Framework 6.2/7.0, Security 6.5/7.0, Data JPA docs; ecc-java; jeffallan; decebals"
---

# Java Spring

Rules for Java 17/21/25. Two columns: Boot 3.x (Framework 6) and Boot 4.x (Framework 7); starters, Jackson, tests, packages differ. Detect column first; use only its code.

## Step 0 - Detect the stack

| Check | Read | Decides |
|---|---|---|
| Build `pom.xml`, `build.gradle(.kts)` | parent or Boot plugin version | Boot 3.x or 4.x; other column's imports fail |
| Java | `java.version`, `options.release`, toolchain | level; virtual threads need 21+ |
| Dependencies | `starter-web`/`starter-webmvc`/`webflux`, `data-jpa`/`data-r2dbc`, flyway/liquibase | servlet or reactive (never both), migrations |
| Tests | `starter-test`, `*-test` starters, testcontainers | test imports |

Java: release/toolchain > user-named > 17; no build file: assume 17, say so, no unasked bump.

### Boot 3 vs Boot 4

| Concern | Boot 3.5.x / Framework 6.2 | Boot 4.0.x / Framework 7 |
|---|---|---|
| Java | 17 | 17; first-class 25 |
| Web starter | `spring-boot-starter-web` | `spring-boot-starter-webmvc` (`starter-web` deprecated) |
| JSON | Jackson 2 `com.fasterxml.jackson.databind.ObjectMapper` | Jackson 3 `tools.jackson.databind.json.JsonMapper`, unchecked `tools.jackson.core.JacksonException`; annotations stay `com.fasterxml.jackson.annotation.*` |
| Tests | `spring-boot-starter-test` supplies slices + JUnit 5 | core `spring-boot-starter-test` + JUnit 6; add `spring-boot-starter-<tech>-test` |
| Slices | `org.springframework.boot.test.autoconfigure.*` | `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest`; `data.jpa.test.autoconfigure.DataJpaTest`; `webflux.test.autoconfigure.WebFluxTest` |
| `@SpringBootTest` + MockMvc | add `@AutoConfigureMockMvc` (`test.autoconfigure.web.servlet`) | add it (`webmvc.test.autoconfigure`) |
| Bean override | `@MockBean` (deprecated 3.4), `@MockitoBean` since 3.4 | `@MockBean`/`@SpyBean` removed; `@MockitoBean`/`@MockitoSpyBean` (`org.springframework.test.context.bean.override.mockito`) |
| Flyway/Liquibase | `flyway-core` (+ `flyway-database-postgresql`) | starter `spring-boot-starter-flyway` / `spring-boot-starter-liquibase` |
| Extras | manual versioning, `@HttpExchange` | `version = "1.0"` mappings, `spring.mvc.apiversion.*`, `@ImportHttpServices`, JSpecify |

## Core rules

### DI and configuration
- Constructor injection, `private final`; one constructor: no `@Autowired`; NEVER field injection.
- Config: `@ConfigurationProperties(prefix = "app")` record +
  `@ConfigurationPropertiesScan`, `@Validated` jakarta constraints; `@Value` only for one
  scalar; kebab-case keys; `Duration`, `DataSize`, enums bind natively.
- Secrets from env or secret manager only: `${DB_PASSWORD}`, no default; never commit.
  `@Configuration(proxyBeanMethods = false)` for `@Bean` classes; profiles only for env differences.

### Web (MVC)
- Controller -> service -> repository. Controller only maps HTTP, triggers `@Valid`, sets
  status; NEVER business logic, repositories or `@Transactional`.
- DTOs are records, separate from entities. NEVER accept or return an entity.
- `@Valid` on `@RequestBody`; constraints on record components; `@Validated` on the
  controller only for `@RequestParam`/`@PathVariable` constraints.
- Status: 200 read/update, 201 + `Location` create, 204 delete, 400 invalid, 401, 403, 404,
  409 conflict or optimistic lock.
- GET safe, PUT replace/idempotent, PATCH partial, DELETE idempotent, POST create; retried
  POST needs an idempotency key.
- Pagination: `Pageable` + `@PageableDefault(size = 20)`, cap size, return DTO page; never
  unbounded `findAll()`.
- Errors: RFC 9457 `ProblemDetail` from `@RestControllerAdvice`; no stack traces or SQL in
  body; OpenAPI from springdoc matching the Boot major.

### Transactions
- `@Transactional` on public methods of Spring beans, service layer only. Not controllers,
  repositories, private/final methods. Self-invocation (`this.save()`) bypasses the proxy.
- Rollback on unchecked only. Checked needs `rollbackFor = Exception.class`; `noRollbackFor`
  for outcomes that must commit.
- `readOnly = true` on reads (class level, override on writes): skips dirty checking.
- Short transactions: no HTTP, messaging, file IO, sleep; publish after commit via
  `@TransactionalEventListener(phase = AFTER_COMMIT)`. A caught exception still commits
  partial writes: throw.
- `REQUIRED` default; `REQUIRES_NEW` only when inner work must commit after outer failure
  (second connection); `MANDATORY` when the caller must own the transaction.

### JPA and Hibernate
- Entity: class (not record, not final), protected no-arg constructor, private fields; no
  Lombok `@Data`/`@ToString`/`@EqualsAndHashCode`; `toString` excludes lazy fields.
- Every association `LAZY`, explicitly on `@ManyToOne`/`@OneToOne` (default `EAGER`).
  `spring.jpa.open-in-view: false`.
- N+1 fixes: `JOIN FETCH` (one collection or to-one), `@EntityGraph`,
  `hibernate.default_batch_fetch_size: 25`, DTO projection; detect by counting SQL in a
  test.
- NEVER collection `JOIN FETCH` + `Pageable` (in-memory pagination). Page parents, then
  batch-fetch children or DTO; `hibernate.query.fail_on_pagination_over_collection_fetch:
  true` makes it fail.
- IDs: `SEQUENCE` (pooled `allocationSize`) or `IDENTITY`; `IDENTITY` disables JDBC batch
  inserts. `@Version` on concurrently updated entities; map
  `OptimisticLockingFailureException` to 409.
- Schema via Flyway/Liquibase only: `ddl-auto: validate` or `none` in persistent
  environments, never `update`/`create` in production, never edit an applied migration.
- Batch: `hibernate.jdbc.batch_size: 50`, `order_inserts: true`, `order_updates: true`,
  SEQUENCE ids, `flush()`/`clear()` per chunk; `@Modifying` bulk JPQL bypasses the
  persistence context.

### WebFlux
- Reactive only for an all-non-blocking stack (R2DBC, reactive client). JPA/JDBC in a
  pipeline blocks the event loop; JDBC + high concurrency means servlet + virtual threads.
- Controller returns `Mono`/`Flux`. NEVER `.block()`, `.toFuture().join()`, `Thread.sleep`,
  JDBC in a pipeline; subscribe only at the framework boundary.
- `map` sync only; `flatMap` concurrent unordered; `concatMap` sequential ordered;
  `flatMap(fn, 8)` bounds concurrency; `switchIfEmpty`/`defaultIfEmpty`,
  `onErrorResume`/`onErrorMap`, `timeout(Duration)` on every outbound call.
- WebClient from injected builder; connect + response timeouts; 4xx/5xx via `retrieve()` or
  `onStatus`.
- ThreadLocal (MDC, tenant) does not cross operators: use Reactor `Context` (`contextWrite`,
  `deferContextual`).
- Reactive `@Transactional` needs a reactive transaction manager; rollback on the error
  signal.

### Security
- `SecurityFilterChain` bean, lambda DSL only. NEVER `WebSecurityConfigurerAdapter`;
  non-lambda DSL removed in Security 7.
- Stateless JWT API: `oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))` +
  `spring.security.oauth2.resourceserver.jwt.issuer-uri`; `SessionCreationPolicy.STATELESS`;
  CSRF off only for token-in-header APIs, never cookie/session auth.
- Prefer resource server over a hand-written JWT filter. Custom `OncePerRequestFilter`:
  `addFilterBefore(..., UsernamePasswordAuthenticationFilter.class)`; never log the header.
- `@EnableMethodSecurity` + `@PreAuthorize("hasRole('ADMIN')")` (`hasRole` adds `ROLE_`);
  JWT claims to authorities via `JwtAuthenticationConverter`.
- CORS: `CorsConfigurationSource` bean, explicit origins/methods/headers;
  `allowCredentials(true)` forbids `*`; `http.cors(Customizer.withDefaults())`.
- Passwords: `BCryptPasswordEncoder` or
  `PasswordEncoderFactories.createDelegatingPasswordEncoder()`; never MD5/SHA/plain/NoOp.
- Public: health, info, login/register only; secure Actuator. Never log tokens, passwords,
  Authorization headers.

### Config, observability, logging
- Actuator: `spring-boot-starter-actuator`; expose only `health,info,metrics,prometheus`;
  never `env`, `configprops`, `heapdump` unauthenticated; `health.show-details: never`.
- Micrometer `MeterRegistry`; `Timer`/`Counter` tags bounded (no user IDs, raw paths).
- SLF4J parameterized (`log.info("paid orderId={}", id)`); no concatenation, `System.out`,
  `printStackTrace()`; log an exception once at the boundary, throwable last; no passwords,
  tokens, PAN, PII.
- MDC request ID: `put` in filter, `clear` in `finally`, copy into async tasks. Structured
  logs (Boot 3.4+/4): `logging.structured.format.console: ecs` (`logstash`, `gelf`).
- Levels: ERROR action, WARN handled, INFO business event, DEBUG off.

### Testing
- Unit test first (no Spring, Mockito + AssertJ). `@WebMvcTest`: controller, validation,
  advice. `@DataJpaTest`: queries, mappings. `@SpringBootTest`: cross-layer wiring only.
- `@MockitoBean` on Boot 3.4+ and required on Boot 4; `@MockitoSpyBean` for spies.
  Boot 3.0-3.3: `@MockBean`; 3.4+: `@MockitoBean`.
  `@SpringBootTest` needs `@AutoConfigureMockMvc` on both lines.
- Testcontainers + `@ServiceConnection`; `@DataJpaTest` on a real container needs
  `@AutoConfigureTestDatabase(replace = NONE)`; pin image tags; Boot 4 uses Testcontainers
  2.
- No `@DirtiesContext` to isolate tests (use `@MockitoBean` or fix shared state). No
  `Thread.sleep`; inject `Clock`. Test `@Transactional` rolls back and does not wrap
  `RANDOM_PORT` HTTP calls.

### BAD / GOOD

| BAD | GOOD |
|---|---|
| field `@Autowired` | `private final` + constructor |
| controller returns entity from `repo.get()` | `UserResponse` record; `.orElseThrow(...)` |
| `mono.block()` in a pipeline | return `Mono`, `flatMap`, `timeout` |

### References

- `references/setup.md`: new project, build files, yml, config
- `references/jpa.md`: entities, N+1, fetch, pagination, tx, locking, batch, migrations
- `references/webflux.md`: Reactor, R2DBC, WebClient, StepVerifier
- `references/security.md`: filter chain, JWT, method security, CORS, CSRF, OAuth2, tests
- `references/testing.md`: slices, MockMvc, Testcontainers, `@MockitoBean`, imports

### Final check

- [ ] One Boot column: starters, imports, test annotations; constructor
  injection; config records; DTO records
  + `@Valid`; no entity leaves the controller.
- [ ] `@Transactional` on a public service method, right rollback and
  `readOnly`; LAZY associations; no new
  N+1; bounded pagination; no collection fetch join with `Pageable`.
- [ ] No blocking in a reactive chain; timeouts outbound; no secret or token
  logged; test slice matches the
  layer; `@MockitoBean` on Boot 3.4+/4; Testcontainers matches the Boot line.

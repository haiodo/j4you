---
name: java-quarkus
description: "Quarkus 3.x (Java 17+) and 4.x (Java 21+): CDI, Quarkus REST/JAX-RS, Panache, Uni/Multi, config, logging, @QuarkusTest, Dev Services, native image. Use for *Resource, Panache, reactive endpoints, tests."
license: MIT
metadata:
  version: "1.0.0"
  sources:
    - "ecc-java.md [QUARKUS]"
    - "emj-SKILL.md, emj-modern-java.md"
    - "Quarkus 3.40 LTS / 4.0 docs, Dec 2026"
user-invocable: true
---

# Quarkus (3.x: Java 17+, 4.x: Java 21+)

References: `references/rest-panache.md` (versions, DTOs, Panache, REST, errors, config); `references/reactive-testing.md` (Mutiny/offload, tests, events, logging, native, upgrades).

## Step 0 - Detect first

- Version gate: 3.x = Java 17+, 4.x = Java 21+. BOM `quarkus.platform.version`/`quarkus.version` (pom) or Gradle plugin.
- Java: `maven.compiler.release` > `source`/`target`; Gradle toolchain; `-parameters` for REST names and Panache projections.
- Extensions: grep build for `quarkus-` (REST, persistence, Flyway/Liquibase, tests).

| Finding | Decision |
|---|---|
| Java 17 | 3.x only: 3.40 LTS (to Sep 2027), Java 17+/21/25. 4.x needs Java 21+. |
| Java 21/25 | Stay 3.40 LTS; 4.0 (Nov 2026; Java 21+, wants 25; CDI 5, Jakarta REST 4, Jackson 3, Hibernate ORM 8) for 4.x repos or explicit ask. |
| `quarkus-rest` / `quarkus-resteasy-reactive` | Quarkus REST (pre-3.9); `quarkus-resteasy` legacy. One stack. |
| `quarkus-hibernate-orm-panache` | Active record or repository per context; new layered code: repository. |
| `Uni`/`Multi` or `quarkus-hibernate-reactive-panache` | Prefer reactive end-to-end; blocking offload only with `@Transactional` + bounded concurrency. Else imperative. |

## Core rules

### CDI

- `@ApplicationScoped` default: normal scope, lazy proxy, narrower-scope injection, interceptors work, `@InjectMock` works.
- `@Singleton` only if proxy unwanted (hot path, direct fields, eager); not mockable by default (needs normal scope).
- Constructor preferred (`@Inject`, `final` fields).
- Package-private `@Inject` fields OK on resources/tests.
- NEVER `private` fields or `new` for beans.
- `@Dependent` = new per injection; `@RequestScoped` = request state only.
- `@Produces` third-party types; `@Disposes` closes; `@Observes StartupEvent`/`ShutdownEvent`.

### Quarkus REST (JAX-RS)

- `*Resource`, not `*Controller`; `jakarta.ws.rs.*`, `jakarta.validation.Valid` (no `javax.*`).
- `quarkus-rest` (+ `quarkus-rest-jackson`), never classic `quarkus-resteasy`.
- `@Path` resource = shared: NO scope; package-private `@Inject` or one constructor works.
- DTO records or `Response`/`RestResponse`; NEVER entities. 200; 201+`Location`; 204; 400; 404; 409.
- `@GET`/`@POST`, `@PathParam`, `@QueryParam`, `@BeanParam` (`jakarta.ws.rs.*`), `@RestForm` (`org.jboss.resteasy.reactive.RestForm`); `@Valid` bodies, `@BeanParam`, form; invalid = 400.
- Errors: `@ServerExceptionMapper` (`org.jboss.resteasy.reactive.server.ServerExceptionMapper`) -> `RestResponse<Problem>`; or `@Provider ExceptionMapper<T>`.
- `Problem(code, message, fields)`; no stack traces/SQL.
- Pagination: 0-based `page` capped so `page * size` fits int, `size` default 20/max 100, `PageResponse<T>(items, total, page, size)`.

### Panache and transactions

- Active record: `extends PanacheEntity` (public fields, static queries); repository: `implements PanacheRepository<T>`. ONE per context; DTOs records, no entities.
- Bind params only: `find("slug", slug).firstResultOptional()`, `list(...)`, `count(...)`; no HQL concatenation.
- `@Transactional` (`jakarta.transaction.Transactional`) on public service writes (small apps: resource).
- One boundary, not on repository.
- DTO map/`join fetch` inside transaction avoids `LazyInitializationException`.
- Projections: `PanacheQuery.project(Dto.class)` (`@RegisterForReflection` native), `query.page(page, size)`.
- N+1: `join fetch` to-one; `@BatchSize(size=20)` collections; no collection `join fetch` + pagination (in-memory; two-step ids).
- Migrations: `quarkus-flyway`/`quarkus-liquibase`; `quarkus.flyway.migrate-at-start=true`, `quarkus.hibernate-orm.schema-management.strategy=none`.
- NEVER `drop-and-create`/`update` in `%prod`; `database.generation` renamed 3.22 (deprecated for removal), still accepted 3.33-3.40, removed 4.0 -> `schema-management.strategy`.

### Reactive (Mutiny)

- Prefer reactive end-to-end. `Uni`/`Multi` REST = event loop; blocking signatures = workers.
- NEVER block event loop: no JDBC/Panache, sleep, blocking HTTP, `.await()` in pipeline.
- Offload blocking ORM only with `@Transactional`/request context (Jakarta Transactions has no `readOnly` attribute): `Uni.createFrom().item(() -> call()).runSubscriptionOn(Infrastructure.getDefaultWorkerPool())` (`io.smallrye.mutiny.infrastructure.Infrastructure`); bound concurrency (`merge(n)`).
- Or `@Blocking` (worker). Java 21+: `@RunOnVirtualThread` (`io.smallrye.common.annotation.RunOnVirtualThread`) on blocking REST signatures.
- `Uni` lazy; per subscription re-runs. `.onItem().transform`, `.chain` (or `flatMap`), `.onItem().ifNull().failWith`; `.onFailure().recoverWithItem`, `.retry().atMost(2)`.
- `.await()` tests only. Shared `Uni`: `memoize().indefinitely()` avoids duplicate work; caches item/failure forever.
- `Multi`: `.onItem().transform`, `.transformToMultiAndMerge` (unordered), `.transformToMultiAndConcatenate` (ordered), `.merge()` for concurrency; `.collect().asList()`.
- 204: `Uni<Response>` + `Response.noContent()`; pagination bounded `page`/`size`; Hibernate Reactive Panache = `Uni`/`Multi`.

### Configuration

- `application.properties` default; YAML only with `quarkus-config-yaml`.
- `@ConfigMapping(prefix="market")` (`io.smallrye.config.ConfigMapping`) + `@WithDefault`, `Optional<T>`, nested interfaces; inject it.
- `defaultPageSize()` -> `market.default-page-size`; `@ConfigProperty` for one-offs.
- `%dev.`/`%test.`/`%prod.` override defaults.
- Secrets via env (`${DB_PASSWORD}`); never hardcode, commit, default.

### Logging

- `org.jboss.logging.Logger` (not `io.jboss`): static `Logger.getLogger(X.class)`; `log.infof("slug=%s", slug)`, `log.errorf(ex, "failed slug=%s", slug)`; `@Inject Logger` works.
- NEVER `System.out`/`printStackTrace()`, secrets/PII, raw CR/LF in logs. MDC `org.jboss.logging.MDC`: put/remove `requestId` (`finally`).

### Testing

- Pure logic: JUnit Jupiter + Mockito, NO `@QuarkusTest` (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`).
- `@QuarkusTest` (`io.quarkus.test.junit.QuarkusTest`) + RestAssured.
- `@TestHTTPEndpoint` (`io.quarkus.test.common.http.TestHTTPEndpoint`) avoids paths.
- `@InjectMock` = `io.quarkus.test.InjectMock`; normal scopes only (`@ApplicationScoped`/`@RequestScoped`).
- Old `io.quarkus.test.junit.mockito.InjectMock` removed 3.23; `@Singleton` not mockable by default; `@MockitoConfig(convertScopes=true)` only as exception.
- Deps: `quarkus-junit` (`quarkus-junit5` pre-3.31), `rest-assured`, `quarkus-junit-mockito` (`quarkus-junit5-mockito`); reset per test.
- Dev Services: JDBC/Kafka/Redis extension + no URL = container in dev/test (Docker/Podman); skip manual Testcontainers.
- Flyway/Liquibase with `migrate-at-start=true`.
- Other: `@QuarkusTestResource` (`io.quarkus.test.common.QuarkusTestResource`) + `QuarkusTestResourceLifecycleManager`.
- Test config: `src/test/resources/application.properties` or `%test.`; no sleeps; continuous testing in `mvn quarkus:dev`.

### Build and native

- Build-time augmentation: beans, endpoints, mappers, config resolved at build.
- Avoid runtime reflection/scanning/dynamic proxies; beans/entities non-final.
- Native reflection when needed: `@RegisterForReflection` (`io.quarkus.runtime.annotations.RegisterForReflection`) on DTOs/`targets` (e.g. entities in untyped `Response`); `RestResponse<T>`/typed returns auto-register.
- `./mvnw quarkus:dev` (Dev UI `/q/dev-ui`, continuous tests), `test`, `verify`, `package`, `package -Pnative` (GraalVM); CLI `quarkus dev`.
- Gradle: `./gradlew quarkusDev`, `./gradlew build`. Native only when asked; verify `@QuarkusIntegrationTest`.

## Common smells (BAD -> GOOD)

| BAD | GOOD |
|---|---|
| `@Singleton` mocked | `@ApplicationScoped`. |
| `quarkus-rest` + `quarkus-resteasy` | Pick one stack. |
| Active record + repository | One style per context. |
| Blocking in `Uni`/`Multi` | Offload with tx/context or `@Blocking`. |
| Entity in REST | DTO/projection. |
| `@Inject` private fields, `new` | Constructor injection. |
| No `@Transactional` on writes | Service boundary. |
| Lazy init outside transaction | Fetch/project inside transaction. |
| `drop-and-create`/`update` in prod | Strategy `none` + migrations. |
| `@QuarkusTest` on pure logic | Plain JUnit. |

## Checklist

- [ ] Quarkus line, Java baseline, REST stack, persistence style, imports.
- [ ] CDI: `@ApplicationScoped`, constructor injection, no `new`/private fields.
- [ ] REST: `*Resource`, records, validation, statuses, global errors, bounded pagination.
- [ ] Persistence: one Panache style, `@Transactional` writes, migrations, no prod schema generation.
- [ ] Reactive: no event-loop blocking; offloaded ORM has tx/context; failures handled; shared `Uni` memoized.
- [ ] Config: `@ConfigMapping`, profiles, secrets from env.
- [ ] Logging: `org.jboss.logging.Logger`, no stdout/secrets/PII, MDC cleared.
- [ ] Tests: unit + `@QuarkusTest`/RestAssured/`@InjectMock`; Dev Services; `./mvnw verify`.
- [ ] Build: dev mode works; `@RegisterForReflection` only for native.

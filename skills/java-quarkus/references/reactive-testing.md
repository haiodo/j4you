# Quarkus reactive, testing, and operations patterns

Worked examples for `SKILL.md`. Companion: `rest-panache.md` for versions, domain, DTOs, Panache, transactions, REST, errors, and config. APIs checked against Quarkus 3.x documentation and 4.0 release notes, Dec 2026. Examples target Quarkus 3.40 LTS; notes mark 3.31+ and 4.0 differences.

## Reactive REST and Mutiny

Prefer reactive end-to-end: Hibernate Reactive Panache (`quarkus-hibernate-reactive-panache`), reactive clients, and `Uni`/`Multi` all the way down. Offloading a blocking service is a coexistence escape hatch, not a reactive architecture: every offloaded call must run in an active transaction or request context, and concurrency must be bounded. Never call blocking JDBC/Panache directly inside a `Uni`/`Multi` pipeline without offload.

```java
// src/main/java/com/example/market/ReactiveMarketResource.java
package com.example.market;

import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;
import jakarta.ws.rs.DELETE;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.core.Response;

@Path("/reactive/markets")
public class ReactiveMarketResource {

    @Inject
    ReactiveMarketService marketService;

    @GET
    @Path("/{slug}")
    public Uni<MarketResponse> get(@PathParam("slug") String slug) {
        return marketService.findBySlugOrFail(slug);
    }

    @DELETE
    @Path("/{slug}")
    public Uni<Response> delete(@PathParam("slug") String slug) {
        return marketService.delete(slug)
                .onItem().transform(ignored -> Response.noContent().build());
    }
}
```

```java
// src/main/java/com/example/market/ReactiveMarketService.java
package com.example.market;

import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.Uni;
import io.smallrye.mutiny.infrastructure.Infrastructure;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.List;
import java.util.Optional;

@ApplicationScoped
public class ReactiveMarketService {

    private final MarketService blockingService;

    @Inject
    public ReactiveMarketService(MarketService blockingService) {
        this.blockingService = blockingService;
    }

    public Uni<MarketResponse> findBySlugOrFail(String slug) {
        // getBySlug is @Transactional, so the offloaded worker has a transaction/context.
        return Uni.createFrom().item(() -> blockingService.getBySlug(slug))
                .runSubscriptionOn(Infrastructure.getDefaultWorkerPool());
    }

    public Uni<Void> delete(String slug) {
        // delete is @Transactional on MarketService.
        return Uni.createFrom().<Void>item(() -> {
                    blockingService.delete(slug);
                    return null;
                })
                .runSubscriptionOn(Infrastructure.getDefaultWorkerPool());
    }

    public Uni<Optional<MarketResponse>> findOptional(String slug) {
        // findOptional is @Transactional, so empty is a value and missing is not a failure.
        return Uni.createFrom().item(() -> blockingService.findOptional(slug))
                .runSubscriptionOn(Infrastructure.getDefaultWorkerPool());
    }

    public Uni<String> displayNameOrUnknown(String slug) {
        return findOptional(slug)
                .onItem().transform(found -> found.map(MarketResponse::name).orElse("Unknown market"));
    }

    public Uni<String> displayNameOrFail(String slug) {
        return findBySlugOrFail(slug)
                .onItem().transform(MarketResponse::name);
    }

    public Multi<MarketResponse> findAll(List<String> slugs) {
        // Concatenate keeps input order; each lookup offloads with an active transaction.
        return Multi.createFrom().iterable(slugs)
                .onItem().transformToMultiAndConcatenate(slug -> findBySlugOrFail(slug).toMulti());
    }

    public Multi<MarketResponse> findAllConcurrent(List<String> slugs) {
        // Bound concurrency so offloaded tasks cannot exhaust the worker pool or DB pool.
        return Multi.createFrom().iterable(slugs)
                .onItem().transformToMulti(slug -> findBySlugOrFail(slug).toMulti())
                .merge(8);
    }
}
```

Notes:

- `MarketService.findOptional`, `getBySlug`, and `delete` use plain `@Transactional` (see `rest-panache.md`); Jakarta Transactions has no `readOnly` attribute. Without an active transaction or request context, the offloaded worker throws `ContextNotActiveException: neither a transaction nor a CDI request context is active`. `@ActivateRequestContext` is the alternative when no transaction is needed.
- `findOptional` emits `Optional.empty()` for a missing market; `displayNameOrUnknown` returns `"Unknown market"`; `displayNameOrFail` fails with `MarketNotFoundException` (mapped to 404). Names match behavior.
- `merge(8)` bounds in-flight offloads; an unbounded merge can exhaust the worker and DB pools. `findAll` is sequential and preserves order via `transformToMultiAndConcatenate`.
- `onFailure(Class)` selects failures; `recoverWithItem` supplies a fallback; `failWith` turns null/failure into an error. For a real not-found endpoint, let `MarketNotFoundException` reach the global mapper.
- `memoize().indefinitely()` caches the first item or failure for all subscribers forever; use only for shared fan-out, never as a general cache.
- `Multi`: `transformToMultiAndMerge(fn)` and `Multi.flatMap(fn)` run concurrently and unordered; `transformToMulti(fn).merge(concurrency)` sets concurrency; `transformToMultiAndConcatenate(fn)` keeps order. `.collect().asList()` is only for bounded lists.
- No `.await().indefinitely()` in application code; tests can use it to assert values. If the project uses Hibernate Reactive Panache, repositories already return `Uni`/`Multi`; do not wrap blocking Panache in that flow.

## Blocking offload options

```java
// src/main/java/com/example/market/BlockingMarketResource.java
package com.example.market;

import io.smallrye.common.annotation.Blocking;
import io.smallrye.common.annotation.RunOnVirtualThread;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import java.util.List;

@Path("/blocking/markets")
public class BlockingMarketResource {

    @Inject
    MarketService marketService;

    @GET
    @Blocking // forces a worker thread; blocking signatures already run on workers by default
    public List<MarketResponse> list() {
        return marketService.list(0, 100).items();
    }

    @GET
    @Path("/vt")
    @RunOnVirtualThread // Java 21+; only on blocking signatures, not on Uni/Multi
    public List<MarketResponse> listOnVirtualThread() {
        return marketService.list(0, 100).items();
    }
}
```

- `@Blocking` and `@RunOnVirtualThread` are `io.smallrye.common.annotation.*`, not `io.quarkus.*`.
- `Uni.createFrom().item(() -> blockingCall()).runSubscriptionOn(Infrastructure.getDefaultWorkerPool())` moves the blocking supplier to the worker pool. The called bean method must establish context (`@Transactional` or `@ActivateRequestContext`); otherwise Panache throws `ContextNotActiveException` on the worker thread.
- `emitOn(executor)` moves downstream processing instead; bound concurrency (`merge(n)`) for parallel offloads.
- `@RunOnVirtualThread` on Java 21+ runs a blocking endpoint on a new virtual thread per request. Do not combine it with `Uni`/`Multi` return types; watch for pinning with `synchronized` on Java 21-23 (fixed in JDK 24 by JEP 491).

## Tests

### Plain unit test (no Quarkus startup)

```java
// src/test/java/com/example/market/MarketServiceTest.java
package com.example.market;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import jakarta.persistence.PersistenceException;
import java.util.List;
import java.util.Optional;
import org.hibernate.exception.ConstraintViolationException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class MarketServiceTest {

    @Mock
    MarketRepository repository;

    @Mock
    MarketConfig config;

    @InjectMocks
    MarketService service;

    @Test
    void rejects_missing_market() {
        when(repository.findBySlug("missing")).thenReturn(Optional.empty());

        assertThrows(MarketNotFoundException.class, () -> service.getBySlug("missing"));
    }

    @Test
    void rejects_duplicate_slug_on_fast_path() {
        when(repository.existsBySlug("paris")).thenReturn(true);

        assertThrows(DuplicateMarketException.class,
                () -> service.create(new CreateMarketRequest("paris", "Paris")));
    }

    @Test
    void translates_unique_constraint_race_to_duplicate() {
        when(repository.existsBySlug("paris")).thenReturn(false);
        ConstraintViolationException violation = mock(ConstraintViolationException.class);
        when(violation.getConstraintName()).thenReturn("market_slug_key");
        doThrow(new PersistenceException(violation)).when(repository).flush();

        assertThrows(DuplicateMarketException.class,
                () -> service.create(new CreateMarketRequest("paris", "Paris")));
    }

    @Test
    void caps_page_and_page_size() {
        when(config.maxPageSize()).thenReturn(100);
        when(repository.count()).thenReturn(0L);
        when(repository.pageResponses(anyInt(), anyInt())).thenReturn(List.of());

        PageResponse<MarketResponse> response = service.list(Integer.MAX_VALUE, 1000);

        assertEquals(Integer.MAX_VALUE / 100, response.page());
        assertEquals(100, response.size());
        verify(repository).pageResponses(Integer.MAX_VALUE / 100, 100);
    }
}
```

Use Mockito for collaborators; no CDI, no HTTP, no database. Quarkus 3.31+ ships JUnit 6; these `org.junit.jupiter.api` APIs are unchanged. The race test makes `flush()` throw a unique violation and asserts translation to `DuplicateMarketException`.

### `@QuarkusTest` with RestAssured and `@InjectMock`

```java
// src/test/java/com/example/market/MarketResourceTest.java
package com.example.market;

import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.equalTo;
import static org.mockito.Mockito.when;

import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import org.junit.jupiter.api.Test;

@QuarkusTest
class MarketResourceTest {

    @InjectMock
    MarketService marketService;

    @Test
    void returns_404_when_market_missing() {
        when(marketService.getBySlug("missing")).thenThrow(new MarketNotFoundException("missing"));

        given()
                .when().get("/markets/missing")
                .then()
                .statusCode(404)
                .body("code", equalTo("market_not_found"));
    }

    @Test
    void rejects_unsafe_slug_before_the_service_runs() {
        given()
                .contentType("application/json")
                .body("{\"slug\":\"bad slug\",\"name\":\"Paris\"}")
                .when().post("/markets")
                .then()
                .statusCode(400);
    }
}
```

- The validation test fails on `@Pattern(regexp = "[a-z0-9-]+")` before `MarketService` runs; the pattern rejects CR/LF and other control characters too.
- `@InjectMock` is `io.quarkus.test.InjectMock`. The old `io.quarkus.test.junit.mockito.InjectMock` was removed in 3.23.
- It replaces normal-scoped beans (`@ApplicationScoped`, `@RequestScoped`) for the current test class. `@Singleton` is not mockable by default; prefer changing the bean to `@ApplicationScoped`. `@MockitoConfig(convertScopes = true)` is only an exception when the scope cannot change.
- Requires `quarkus-junit-mockito` (3.31+) or `quarkus-junit5-mockito` (older 3.x). Mockito stubs are reset between tests.
- RestAssured starts on the test HTTP port automatically; no `port` setup needed.

### Reactive service unit test

```java
// src/test/java/com/example/market/ReactiveMarketServiceTest.java
package com.example.market;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.when;

import java.util.Optional;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class ReactiveMarketServiceTest {

    @Mock
    MarketService blockingService;

    @InjectMocks
    ReactiveMarketService service;

    @Test
    void display_name_or_unknown_falls_back_for_missing_market() {
        when(blockingService.findOptional("missing")).thenReturn(Optional.empty());

        assertEquals("Unknown market", service.displayNameOrUnknown("missing").await().indefinitely());
    }

    @Test
    void display_name_or_fail_propagates_market_not_found() {
        when(blockingService.getBySlug("missing")).thenThrow(new MarketNotFoundException("missing"));

        assertThrows(MarketNotFoundException.class,
                () -> service.displayNameOrFail("missing").await().indefinitely());
    }
}
```

Tests verify the names match behavior; production transaction guarantees come from `MarketService`.

### `@TestHTTPEndpoint`

`@TestHTTPEndpoint(MarketResource.class)` on a `@QuarkusTest` class (`io.quarkus.test.common.http.TestHTTPEndpoint`) prepends the resource's `@Path`, so `given().get("/missing")` resolves to `/markets/missing`.

### Dev Services + Flyway integration test

```java
// src/test/java/com/example/market/MarketPersistenceTest.java
package com.example.market;

import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import java.util.UUID;
import org.junit.jupiter.api.Test;

@QuarkusTest
class MarketPersistenceTest {

    @Inject
    MarketService marketService;

    @Test
    void persists_and_reads_market_in_dev_services_database() {
        String slug = "paris-" + UUID.randomUUID();

        MarketResponse created = marketService.create(new CreateMarketRequest(slug, "Paris"));

        assertEquals(slug, created.slug());
        assertEquals("Paris", marketService.getBySlug(slug).name());
        marketService.delete(slug);
    }
}
```

- The generated slug (`paris-` plus a lowercase UUID) matches `[a-z0-9-]+` and stays under 80 characters.
- With `quarkus-jdbc-postgresql` (or another driver), Kafka, or Redis extensions on the test classpath and no configured URL, Dev Services starts a container for dev/test. A Docker or Podman runtime must be available.
- `quarkus.flyway.migrate-at-start=true` applies `db/migration/V1__create_market.sql` to that database before tests run.
- If Dev Services is unavailable, set `%test.quarkus.datasource.*` to a test database instead of building manual Testcontainers wiring.
- `@QuarkusIntegrationTest` runs the packaged JAR or native executable; CDI injection and `@InjectMock` do not work there.

### Custom external service with `@QuarkusTestResource`

```java
// src/test/java/com/example/market/StubServiceResource.java
package com.example.market;

import io.quarkus.test.common.QuarkusTestResourceLifecycleManager;
import java.util.Map;

public class StubServiceResource implements QuarkusTestResourceLifecycleManager {

    @Override
    public Map<String, String> start() {
        // Start a stub server here and return config overrides for the test profile.
        return Map.of("external.base-url", "http://localhost:18080");
    }

    @Override
    public void stop() {
        // Stop the stub server started in start().
    }
}
```

```java
@QuarkusTest
@QuarkusTestResource(StubServiceResource.class) // io.quarkus.test.common.QuarkusTestResource
class ExternalServiceTest {
}
```

Use this only for services Dev Services does not manage. Do not start a database container manually here when `quarkus-jdbc-*` plus Dev Services already does it.

## Events, scheduled task, health

### CDI events and lifecycle

```java
// src/main/java/com/example/market/MarketCreated.java
package com.example.market;

public record MarketCreated(String slug) {
}
```

```java
// src/main/java/com/example/market/MarketEventLogger.java
package com.example.market;

import io.quarkus.runtime.ShutdownEvent;
import io.quarkus.runtime.StartupEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.enterprise.event.TransactionPhase;
import org.jboss.logging.Logger;

@ApplicationScoped
public class MarketEventLogger {

    private static final Logger log = Logger.getLogger(MarketEventLogger.class);

    void onStart(@Observes StartupEvent event) {
        log.info("market_service_started");
    }

    void onStop(@Observes ShutdownEvent event) {
        log.info("market_service_stopped");
    }

    void onCreated(@Observes(during = TransactionPhase.AFTER_SUCCESS) MarketCreated event) {
        log.infof("market_created slug=%s", safe(event.slug()));
    }

    private static String safe(String value) {
        return value == null ? "null" : value.replaceAll("\\p{Cntrl}", "_");
    }
}
```

Fire the event after persistence inside the transaction, and let the observer run after commit:

```java
@Inject
Event<MarketCreated> events;

// in @Transactional MarketService.create(), after persist/flush succeeds:
events.fire(new MarketCreated(market.slug));
```

- `@Observes(during = TransactionPhase.AFTER_SUCCESS)` runs only after commit; if `create` rolls back, the observer never runs. Firing inside the transactional method is fine; CDI defers it to after-success.
- A plain synchronous `@Observes` fired before commit would log or call externally even after rollback; do not use it for side effects.
- A plain `@ObservesAsync` does not participate in the transaction phase and may run before commit without seeing the new row. For external async side effects (Kafka, email), write an outbox row in the same transaction and publish after commit.

### Scheduled method

```java
// src/main/java/com/example/market/MarketCleanupJob.java
package com.example.market;

import io.quarkus.scheduler.Scheduled;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;
import org.jboss.logging.Logger;

@ApplicationScoped
public class MarketCleanupJob {

    private static final Logger log = Logger.getLogger(MarketCleanupJob.class);

    private final MarketRepository repository;

    @Inject
    public MarketCleanupJob(MarketRepository repository) {
        this.repository = repository;
    }

    @Scheduled(every = "1h")
    @Transactional
    void deleteClosedMarkets() {
        long removed = repository.delete("status", MarketStatus.CLOSED);
        log.infof("closed_markets_removed count=%s", removed);
    }
}
```

Requires `quarkus-scheduler`. The method is discovered at build time; no extra registration needed. `every` accepts duration strings such as `1h`, `30m`, `10s`; use `cron = "..."` for cron-style schedules.

### Health checks

```java
// src/main/java/com/example/market/DatabaseReadinessCheck.java
package com.example.market;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.sql.Connection;
import java.sql.SQLException;
import javax.sql.DataSource;
import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;

@ApplicationScoped
@Readiness
public class DatabaseReadinessCheck implements HealthCheck {

    private final DataSource dataSource;

    @Inject
    public DatabaseReadinessCheck(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Override
    public HealthCheckResponse call() {
        try (Connection connection = dataSource.getConnection()) {
            if (connection.isValid(1)) {
                return HealthCheckResponse.named("database").up().build();
            }
            return HealthCheckResponse.named("database").down().build();
        } catch (SQLException ex) {
            return HealthCheckResponse.named("database").down().build();
        }
    }
}
```

Requires `quarkus-smallrye-health`. Endpoints: `/q/health`, `/q/health/live`, `/q/health/ready`. Use `@Liveness` for the same pattern when the process itself is unhealthy; readiness should reflect dependencies needed to serve traffic.

## Logging and MDC

```java
// src/main/java/com/example/market/AuditLogger.java
package com.example.market;

import jakarta.enterprise.context.ApplicationScoped;
import org.jboss.logging.Logger;
import org.jboss.logging.MDC;

@ApplicationScoped
public class AuditLogger {

    private static final Logger log = Logger.getLogger(AuditLogger.class);

    public void recordView(String requestId, String slug) {
        MDC.put("requestId", requestId);
        try {
            log.infof("market_viewed slug=%s", safe(slug));
        } finally {
            MDC.remove("requestId");
        }
    }

    private static String safe(String value) {
        return value == null ? "null" : value.replaceAll("\\p{Cntrl}", "_");
    }
}
```

- Package is `org.jboss.logging`, not `io.jboss`. `AuditLogger` is `@ApplicationScoped`, so other beans can `@Inject AuditLogger` and ArC resolves it.
- Prefer static final loggers; `@Inject Logger log;` also works in CDI beans and is scoped to the declaring class.
- Never log tokens, passwords, card data, full request bodies, or PII. Log stable event names plus ids, for example `market_create_failed slug=%s`.
- Input DTOs restrict `slug` with `@Pattern(regexp = "[a-z0-9-]+")`; the `safe` helper still replaces control characters before logging as defense in depth against log forging.
- In an HTTP filter, set `requestId` before the chain and clear it in `finally`; pooled threads otherwise leak MDC values to unrelated requests.

## Native image and reflection

- `@RegisterForReflection` package: `io.quarkus.runtime.annotations.RegisterForReflection`. Put it on a DTO or a config holder: `@RegisterForReflection(targets = {MarketSummary.class})`.
- Quarkus registers REST endpoint parameter/return types automatically at build time. A typed `RestResponse<MarketResponse>` keeps that information; an untyped `Response.ok(entity).build()` hides the entity class, so register it when native mode ignores it (often silently: JSON fields disappear).
- Panache projection targets used from native builds need reflection registration too.
- Avoid registering whole packages or third-party libraries "just in case"; each registration increases native image size and build time.
- Build commands: `./mvnw package -Pnative` (generated Maven projects include the `native` profile). Verify native behavior with `@QuarkusIntegrationTest`; test JVM mode first.

## Quarkus 3.x to 4.0 upgrade notes

| Area | Quarkus 3.40 LTS | Quarkus 4.0 |
|---|---|---|
| Java | 17+ (21/25 supported) | 21+ (25 recommended) |
| CDI | ArC (CDI Lite) | CDI 5.0 (new annotations such as `@Reserve`, `@Eager`, `@AutoClose`) |
| Jakarta REST | Jakarta REST 3.x | Jakarta REST 4 |
| JSON | Jackson 2 (`com.fasterxml.jackson.databind`) | Jackson 3 (`tools.jackson.databind`; annotations stay `com.fasterxml.jackson.annotation`) |
| ORM | Hibernate ORM 6/7 | Hibernate ORM 8, Jakarta Persistence 4 |
| Data access | Panache active record/repository | Also Quarkus Data (Panache + Jakarta Data repositories) |

Other version traps already handled in this skill:

- `@InjectMock`: `io.quarkus.test.InjectMock`; old `io.quarkus.test.junit.mockito.InjectMock` removed in 3.23.
- Test artifacts renamed in 3.31: `quarkus-junit5` -> `quarkus-junit`, `quarkus-junit5-mockito` -> `quarkus-junit-mockito`, `quarkus-junit5-component` -> `quarkus-junit-component`. JUnit 6 replaced JUnit 5; Jupiter imports are unchanged.
- `quarkus.hibernate-orm.database.generation` renamed in 3.22 (deprecated for removal), still accepted with a warning in 3.33-3.40, removed in Quarkus 4.0; use `quarkus.hibernate-orm.schema-management.strategy`.
- `quarkus-resteasy-reactive`/`quarkus-resteasy-reactive-jackson` renamed to `quarkus-rest`/`quarkus-rest-jackson`.
- `@RunOnVirtualThread` and `@Blocking`: `io.smallrye.common.annotation.*`.
- `@BatchSize`: `org.hibernate.annotations.BatchSize`; `@ServerExceptionMapper`: `org.jboss.resteasy.reactive.server.ServerExceptionMapper`.

Run `quarkus update` for the mechanical parts of a major upgrade, then compile and run tests on the target Java baseline before touching production code.

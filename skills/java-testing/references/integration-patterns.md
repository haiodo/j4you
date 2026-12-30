# Java Testing - Integration Patterns

Two self-contained examples (6-7): Testcontainers PostgreSQL and Awaitility. Examples 1-5, 8 and 9 live in `unit-patterns.md`. Each Java block includes the production types it tests in the same file, so the block can be dropped into `src/test/java` or a scratch project and compiled as one unit. Package-private types keep each example short; real projects put production types in `src/main/java`.

Example 6 was compiled against Testcontainers 1.21.4 and 2.0.3; example 7 was compiled and executed against JUnit Jupiter 5.11.4 and 6.0.2, AssertJ 3.27.6 and Awaitility 4.3.0. Example 6 was not executed (it needs Docker).

Spring Boot slice and integration test patterns: use the java-spring skill (`references/testing.md`).

## 6. Testcontainers PostgreSQL integration test

Plain JDBC so the example is independent of a persistence framework. In a Spring application, replace the JDBC block with a repository or `JdbcClient` and wire the container through `@DynamicPropertySource` or `@ServiceConnection` (see the java-spring skill).

Testcontainers 1.x:

```java
package com.example.db;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
class CustomerRepositoryIntegrationTest {

    @Container
    static final PostgreSQLContainer<?> POSTGRES =
        new PostgreSQLContainer<>("postgres:16-alpine")
            .withDatabaseName("shop")
            .withUsername("shop")
            .withPassword("shop");

    private Connection connection;

    @BeforeEach
    void openConnection() throws SQLException {
        connection = DriverManager.getConnection(
            POSTGRES.getJdbcUrl(), POSTGRES.getUsername(), POSTGRES.getPassword());
        try (Statement statement = connection.createStatement()) {
            statement.execute("CREATE TABLE IF NOT EXISTS customers (id BIGINT PRIMARY KEY, email TEXT NOT NULL)");
            statement.execute("TRUNCATE customers");
        }
    }

    @AfterEach
    void closeConnection() throws SQLException {
        connection.close();
    }

    @Test
    void should_persistAndFindCustomer() throws SQLException {
        try (PreparedStatement insert = connection.prepareStatement(
                "INSERT INTO customers (id, email) VALUES (?, ?)")) {
            insert.setLong(1, 1L);
            insert.setString(2, "ada@example.com");
            insert.executeUpdate();
        }

        try (Statement query = connection.createStatement();
             ResultSet rows = query.executeQuery("SELECT email FROM customers WHERE id = 1")) {
            assertThat(rows.next()).isTrue();
            assertThat(rows.getString("email")).isEqualTo("ada@example.com");
        }
    }
}
```

The same test on Testcontainers 2.x changes only the import, the type and the coordinates:

```java
import org.testcontainers.postgresql.PostgreSQLContainer;
// no wildcard type parameter
@Container
static final PostgreSQLContainer POSTGRES =
    new PostgreSQLContainer("postgres:16-alpine")
        .withDatabaseName("shop")
        .withUsername("shop")
        .withPassword("shop");
```

| Item | 1.x | 2.x |
|---|---|---|
| PostgreSQL dependency | `org.testcontainers:postgresql` | `org.testcontainers:testcontainers-postgresql` |
| JUnit 5 dependency | `org.testcontainers:junit-jupiter` | `org.testcontainers:testcontainers-junit-jupiter` |
| Container import | `org.testcontainers.containers.PostgreSQLContainer` | `org.testcontainers.postgresql.PostgreSQLContainer` |
| Container type | `PostgreSQLContainer<?>` | `PostgreSQLContainer` |
| JDBC driver | add `org.postgresql:postgresql` (test scope) | same |

Notes:
- The static `@Container` field starts once before the class, is shared by all test methods in the class, and is stopped after. That is the reuse between tests. `@BeforeEach` truncates tables to isolate tests.
- Reuse across test classes: start a singleton container once in a shared base class/utility, or enable `withReuse(true)` together with `testcontainers.reuse.enable=true` in `~/.testcontainers.properties`. Reuse is opt-in and requires a compatible Docker setup; do not assume it is on.
- Pin the image tag to the production major version (`postgres:16-alpine`), never `latest`.
- No explicit wait is needed here: `PostgreSQLContainer` waits for readiness by default. For custom containers use a wait strategy (`Wait.forListeningPort()`, `Wait.forLogMessage(...)`), never `Thread.sleep`.
- Docker must be running. If it is not, the test fails or is skipped depending on `@Testcontainers(disabledWithoutDocker = true)`; report that instead of switching the test to H2.

## 7. Awaitility async test

Wait for an observable condition with a bound; never sleep for a guessed duration.

```java
package com.example.prices;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.time.Duration;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import static org.assertj.core.api.Assertions.assertThat;
import static org.awaitility.Awaitility.await;

@FunctionalInterface
interface PriceSource {
    BigDecimal fetch(String symbol);
}

class PriceCache {
    private final ExecutorService executor;
    private final Map<String, BigDecimal> prices = new ConcurrentHashMap<>();

    PriceCache(ExecutorService executor) {
        this.executor = executor;
    }

    CompletableFuture<Void> refresh(String symbol, PriceSource source) {
        return CompletableFuture.runAsync(() -> prices.put(symbol, source.fetch(symbol)), executor);
    }

    Optional<BigDecimal> price(String symbol) {
        return Optional.ofNullable(prices.get(symbol));
    }
}

class PriceCacheTest {

    private final ExecutorService executor = Executors.newSingleThreadExecutor();

    @AfterEach
    void shutDown() {
        executor.shutdownNow();
    }

    @Test
    void should_holdPrice_when_refreshFinishes() {
        CountDownLatch allowFetch = new CountDownLatch(1);
        PriceSource source = symbol -> {
            awaitUninterruptibly(allowFetch);
            return new BigDecimal("42.50");
        };
        PriceCache cache = new PriceCache(executor);

        try {
            cache.refresh("AAPL", source);
            assertThat(cache.price("AAPL")).isEmpty();

            allowFetch.countDown();

            await().atMost(Duration.ofSeconds(5)).untilAsserted(() ->
                assertThat(cache.price("AAPL")).contains(new BigDecimal("42.50")));
        } finally {
            allowFetch.countDown();
        }
    }

    private static void awaitUninterruptibly(CountDownLatch latch) {
        boolean interrupted = false;
        try {
            while (true) {
                try {
                    latch.await();
                    return;
                } catch (InterruptedException e) {
                    interrupted = true;
                }
            }
        } finally {
            if (interrupted) {
                Thread.currentThread().interrupt();
            }
        }
    }
}
```

Notes:
- The latch makes the first assertion deterministic: the fetch cannot finish before `allowFetch.countDown()`, so `cache.price("AAPL")` is empty without a race. The `finally` releases the latch even if an assertion fails, so the uninterruptible worker cannot stay blocked in `@AfterEach`.
- `awaitUninterruptibly` loops until the latch opens; on interruption it only remembers the flag and restores it on return, so an interrupt cannot let the price be published early.
- Awaitility polls `untilAsserted` until the assertion passes or `atMost` expires. On failure it rethrows the last assertion error with the condition, so the message points at the real problem.
- Never `Thread.sleep(500)` before asserting. If the code never publishes the price, Awaitility fails after 5 seconds with a clear message; a sleep only makes the failure slower and load-dependent.
- Keep timeouts small and stated (`atMost(Duration.ofSeconds(5))`). Without `atMost` the default timeout is 10 s unless changed via `setDefaultTimeout`; still specify `atMost` explicitly for clarity and to bound the test.
- Do not use `Awaitility.setDefaultTimeout(...)` globally in a test class unless the project already does; it hides per-test limits from the reader.
- The executor is shut down in `@AfterEach` because `ExecutorService` is not `AutoCloseable` on Java 17.

## Version notes

### Testcontainers 1.x vs 2.x

- 2.0 renames module artifacts with the `testcontainers-` prefix: `postgresql` becomes `testcontainers-postgresql`, `junit-jupiter` becomes `testcontainers-junit-jupiter`, `kafka` becomes `testcontainers-kafka`; the core `org.testcontainers:testcontainers` keeps its name.
- Container classes move from the shared `org.testcontainers.containers` package to module packages, e.g. `org.testcontainers.postgresql.PostgreSQLContainer`, `org.testcontainers.kafka.KafkaContainer`, `org.testcontainers.mysql.MySQLContainer`. The self-referential type parameter is dropped (`PostgreSQLContainer`, not `PostgreSQLContainer<?>`).
- `@Testcontainers`, `@Container` (`org.testcontainers.junit.jupiter`) and `GenericContainer` (`org.testcontainers.containers`) keep their packages.
- Spring Boot 4.0.2 manages Testcontainers 2.0.3; Spring Boot 3.x manages Testcontainers 1.x. Follow the version the build manages and do not mix 1.x and 2.x imports in one module.
- 2.x has no JUnit 4 support. Verified against the Testcontainers 2.0.0 release notes, the OpenRewrite migration recipe and the 2.0.3 JAR contents.

### Not verified here / ceilings

- Snippets were compiled with JDK 26 `javac --release 17`; example 6 was compiled against Testcontainers 1.21.4 and 2.0.3 but not executed (needs Docker); example 7 was compiled and executed on JUnit 5 and 6. Exact behavior of a library version newer than the ones listed is not claimed; re-check release notes before upgrading major versions.

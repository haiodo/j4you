# Testing Spring Boot 3.x and 4.x
Pick the smallest context that proves the behaviour. Plain JUnit + Mockito for logic, a slice for one layer, `@SpringBootTest` only when the wiring between layers is what you are testing.

| Layer under test | Tool | Context |
|---|---|---|
| Business logic, calculations, validation rules | JUnit 5/6 + Mockito + AssertJ | None (plain `new`) |
| Controller mapping, `@Valid`, error advice, JSON shape | `@WebMvcTest` + `MockMvc` | Web slice only |
| Repository queries, mappings, constraints | `@DataJpaTest` + Testcontainers | JPA slice only |
| Everything wired over HTTP | `@SpringBootTest` + `@AutoConfigureMockMvc` | Full context |
| WebFlux controller / router | `@WebFluxTest` + `WebTestClient` (or `StepVerifier`) | Reactive web slice |
| External HTTP client | Mock the client interface, or `MockRestServiceServer` / `WireMock` | None or slice |

## Boot 3 vs Boot 4 in tests
| Item | Boot 3.5.x | Boot 4.0.x |
|---|---|---|
| Core test starter | `spring-boot-starter-test` (includes slices, JUnit 5, AssertJ, Mockito) | `spring-boot-starter-test` (core only) + `spring-boot-starter-<tech>-test` |
| MVC slice | starter `spring-boot-starter-test` | `spring-boot-starter-webmvc-test` |
| JPA slice | starter `spring-boot-starter-test` | `spring-boot-starter-data-jpa-test` |
| WebFlux slice | starter `spring-boot-starter-test` | `spring-boot-starter-webflux-test` |
| Security test helpers | `org.springframework.security:spring-security-test` | `spring-boot-starter-security-test` |
| `@WebMvcTest` | `org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest` | `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest` |
| `@DataJpaTest` | `org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest` | `org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest` |
| `@WebFluxTest` | `org.springframework.boot.test.autoconfigure.web.reactive.WebFluxTest` | `org.springframework.boot.webflux.test.autoconfigure.WebFluxTest` |
| `@AutoConfigureTestDatabase` | `org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase` | `org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase` |
| `TestEntityManager` | `org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager` | `org.springframework.boot.jpa.test.autoconfigure.TestEntityManager` |
| `@AutoConfigureMockMvc` | `org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc` | `org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc` |
| `@SpringBootTest` + MockMvc | add `@AutoConfigureMockMvc` (no implicit MockMvc) | add `@AutoConfigureMockMvc`; no implicit `MockMvc`/`TestRestTemplate`/`WebTestClient` |
| Bean override | `@MockBean` (deprecated 3.4), `@MockitoBean` from 3.4 | `@MockitoBean` / `@MockitoSpyBean` (required; `@MockBean` removed) |
| JUnit | JUnit 5 (`org.junit.jupiter.api.*`) | JUnit 6 (`org.junit.jupiter.api.*` unchanged) |
| JSON mapper bean | `com.fasterxml.jackson.databind.ObjectMapper` | `tools.jackson.databind.json.JsonMapper` |
| Testcontainers | 1.x | 2.x (new artifacts and packages, see below) |

`@MockitoBean` and `@MockitoSpyBean` come from Spring Framework, package `org.springframework.test.context.bean.override.mockito`, so the import is the same on Boot 3.4+ and Boot 4. `@MockBean`/`@SpyBean` (`org.springframework.boot.test.mock.mockito`) exist in Boot 3.0-3.5 (deprecated in 3.4+) and are removed in Boot 4; use `@MockitoBean` on Boot 3.4+.

## Plain unit test
```java
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.when;
import java.util.Optional;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock
    OrderRepository orders;

    @Test
    void unknownOrderThrows() {
        when(orders.findById(99L)).thenReturn(Optional.empty());
        OrderService service = new OrderService(orders);

        assertThatThrownBy(() -> service.get(99L))
                .isInstanceOf(OrderNotFoundException.class)
                .hasMessageContaining("99");
    }
}
```

- No Spring, no context, milliseconds per test. Mock only the collaborators the test drives; prefer real objects for value types and mappers.
- `MockitoExtension` defaults to strict stubs: an unused `when(...)` fails the test. Remove unneeded stubbing instead of loosening the extension.
- AssertJ `assertThatThrownBy` for exceptions; `assertThat` for values. No `assertEquals` mixing in new code.
- Time: inject a `Clock` bean (see `setup.md`) and pass `Clock.fixed(...)`; never `Thread.sleep`.

## Controller slice - @WebMvcTest (Boot 4 imports shown)
```java
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired
    MockMvc mockMvc;
    @MockitoBean
    OrderService orders;
    @Test
    void rejectsBlankCustomer() throws Exception {
        mockMvc.perform(post("/api/v1/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"customerId": ""}
                                """))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.status").value(400));
    }
    @Test
    void returnsCreated() throws Exception {
        when(orders.create(any(CreateOrderRequest.class))).thenReturn(new OrderResponse(1L, "c-1"));
        mockMvc.perform(post("/api/v1/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"customerId": "c-1"}
                                """))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value(1));
    }
}
```

- `@WebMvcTest(OrderController.class)` loads only MVC infrastructure, the named controller, `@RestControllerAdvice` beans, filters and converters. `@Service`/`@Repository` beans are not loaded: replace them with `@MockitoBean`.
- Send JSON as text blocks and assert with `jsonPath`; do not build requests by serializing DTOs through the production mapper. The request then matches what a client really sends.
- If Spring Security is on the classpath the slice applies the security filter chain. Either test security deliberately (`@WithMockUser`, `jwt()`) or, for pure mapping tests, use `@AutoConfigureMockMvc(addFilters = false)`.
- `@WebMvcTest` needs `@Valid` handling from the controller and an advice that maps `MethodArgumentNotValidException` to 400 `ProblemDetail`; the advice is part of the slice.
- Boot 3: the same test with `import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;` and `@MockitoBean` (Boot 3.4+) or `@MockBean` (Boot 3.0-3.3). `MockMvc`, `jsonPath`, `post`, `status` imports are identical.

## Repository slice - @DataJpaTest with Testcontainers
```java
import static org.assertj.core.api.Assertions.assertThat;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase.Replace;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.postgresql.PostgreSQLContainer;
@DataJpaTest
@Testcontainers
@AutoConfigureTestDatabase(replace = Replace.NONE)
class OrderRepositoryTest {
    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");
    @Autowired
    OrderRepository orders;
    @Test
    void findsByCustomer() {
        orders.save(new Order("c-1"));
        assertThat(orders.findByCustomerId("c-1")).hasSize(1);
    }
}
```

- `@DataJpaTest` defaults to an embedded database (H2) when it is on the classpath. `@AutoConfigureTestDatabase(replace = NONE)` keeps the real `@ServiceConnection` database instead.
- `@ServiceConnection` builds the datasource from the container; no `@DynamicPropertySource` and no `spring.datasource.url` needed. The container must be started by `@Testcontainers`/`@Container` (as above) or be a `@Bean` in a `@TestConfiguration`.
- `@DataJpaTest` is transactional and rolls back each test. Flush and clear the `TestEntityManager` (`org.springframework.boot.jpa.test.autoconfigure.TestEntityManager` on Boot 4) when asserting generated ids or constraint violations.
- `@DataJpaTest` loads Flyway/Liquibase migrations by default when they are on the classpath: the test schema is production's schema. If migrations are slow in a slice, keep the same migrations anyway; drift between test schema and migrations hides bugs.

Shared container configuration for several tests (one container per context):

```java
import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.context.annotation.Bean;
import org.testcontainers.postgresql.PostgreSQLContainer;
@TestConfiguration(proxyBeanMethods = false)
class PostgresTestcontainersConfig {
    @Bean
    @ServiceConnection
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:17-alpine");
    }
}
```

Reference it with `@Import(PostgresTestcontainersConfig.class)` on the test. The container starts and stops with the Spring context, so tests with the same configuration reuse one cached context and one container.

## Full integration - @SpringBootTest (Boot 4 imports shown)
```java
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.MvcResult;
@SpringBootTest
@AutoConfigureMockMvc
@Import(PostgresTestcontainersConfig.class)
class OrderApiIntegrationTest {
    @Autowired
    MockMvc mockMvc;
    @Test
    void createsThenReads() throws Exception {
        MvcResult created = mockMvc.perform(post("/api/v1/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"customerId": "c-1"}
                                """))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.customerId").value("c-1"))
                .andReturn();
        mockMvc.perform(get(created.getResponse().getHeader("Location")))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.customerId").value("c-1"));
    }
}
```

- Both Boot 3 and Boot 4 require `@AutoConfigureMockMvc` on `@SpringBootTest` to inject `MockMvc`; the import differs: `org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc` (Boot 3) vs `org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc` (Boot 4).
- Boot 4 `@SpringBootTest` also no longer provides `TestRestTemplate` or `WebTestClient`. For real HTTP with `webEnvironment = RANDOM_PORT`, add `@AutoConfigureRestTestClient` (`org.springframework.boot.resttestclient.autoconfigure.AutoConfigureRestTestClient`), `@AutoConfigureTestRestTemplate` (`org.springframework.boot.resttestclient.autoconfigure.AutoConfigureTestRestTemplate`) or `@AutoConfigureWebTestClient` (`org.springframework.boot.webtestclient.autoconfigure.AutoConfigureWebTestClient`). Boot 3: `TestRestTemplate` comes with `RANDOM_PORT`; `@AutoConfigureWebTestClient` is in `org.springframework.boot.test.autoconfigure.web.reactive`.
- One `@SpringBootTest` class per application is a healthy ceiling. Keep the context cache warm: avoid `@MockitoBean`/`@DirtiesContext` variants that create a new context per test class unless needed.
- This snippet shares one container through `@Import(PostgresTestcontainersConfig.class)`. The static `@Container` field form in the `@DataJpaTest` snippet above is the alternative when a test needs its own container.

## Testcontainers - Boot 3 (1.x) vs Boot 4 (2.x)
| Item | Boot 3.5 (Testcontainers 1.x) | Boot 4.0 (Testcontainers 2.x) |
|---|---|---|
| PostgreSQL artifact | `org.testcontainers:postgresql` | `org.testcontainers:testcontainers-postgresql` |
| JUnit 5 extension artifact | `org.testcontainers:junit-jupiter` | `org.testcontainers:testcontainers-junit-jupiter` |
| Spring Boot support | `spring-boot-testcontainers` | `spring-boot-testcontainers` |
| Container import | `org.testcontainers.containers.PostgreSQLContainer` | `org.testcontainers.postgresql.PostgreSQLContainer` |
| Declaration | `static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17-alpine");` | `static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17-alpine");` |

- Boot manages the Testcontainers version through its BOM: never pin a different major in the POM.
- Pin the image tag to the major version used in production (`postgres:17-alpine`), not `latest`.
- `@ServiceConnection` is the default. Use `@DynamicPropertySource` only for containers without a service connection (or a property the connection does not cover):

```java
@DynamicPropertySource
static void properties(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
}
```

- The JDBC driver (`org.postgresql:postgresql`, runtime scope) must be on the classpath for JDBC tests. Testcontainers needs a running Docker daemon; CI must provide one.
- On a machine without Docker, Testcontainers fails or skips depending on the extension and version; do not silently fall back to H2 for integration tests.

## Mocking beans in tests
- `@MockitoBean` replaces (or creates) a bean in the test context: `@MockitoBean OrderService orders;`. `@MockitoSpyBean` wraps the real bean for partial stubbing.
- Boot 4: `@MockBean` and `@SpyBean` were removed; replace them with `@MockitoBean` / `@MockitoSpyBean` and add the test starter for the slice. Existing Boot 3.0-3.3 code may use `@MockBean`; on Boot 3.4+ use `@MockitoBean`.
- Prefer `@MockitoBean` in a slice over `@SpringBootTest` with half the context mocked; five mocks of a full context mean the boundary is wrong.
- `@DirtiesContext` rebuilds the application context (seconds, plus container restart unless the context is reused). Use it only when a test deliberately changes context state that no other test can reset; never as a blanket annotation on the class.

## Test data builders
```java
final class OrderFixtures {
    private String customerId = "c-1";
    static OrderFixtures anOrder() { return new OrderFixtures(); }
    OrderFixtures withCustomerId(String customerId) { this.customerId = customerId; return this; }
    Order build() { return new Order(customerId); }
}
// usage: Order order = anOrder().withCustomerId("c-2").build();
```

- Builders live in test sources (`src/test/java/...`), default valid values, only override what the test is about. No random data except where uniqueness is the point.
- Do not use Lombok `@Builder` on entities; a test fixture builder constructs through the real constructor or factory.

## JSON and assertions
- Boot 3: `ObjectMapper` bean (`com.fasterxml.jackson.databind.ObjectMapper`). Boot 4: Jackson 3, `JsonMapper` bean (`tools.jackson.databind.json.JsonMapper`); `writeValueAsString` throws unchecked `tools.jackson.core.JacksonException`. Annotations stay `com.fasterxml.jackson.annotation.*` in both.
- In `MockMvc` tests prefer raw JSON text blocks and `jsonPath` assertions over serializing DTOs: the test stays valid when the mapper changes.
- For `@JsonTest` on Boot 4 the auto-configured mapper is `JsonMapper`; on Boot 3 it is `ObjectMapper`. `@WebMvcTest` expects JSON media type and produces `application/json` (or `application/problem+json` for `ProblemDetail`).

## Common mistakes
| Mistake | Consequence | Fix |
|---|---|---|
| `@SpringBootTest` for every test | Slow suite, context cache misses | Unit test or slice first |
| `@MockBean` on Boot 4 | Does not compile | `@MockitoBean` from `org.springframework.test.context.bean.override.mockito` |
| Boot 3 `@WebMvcTest`/`@DataJpaTest` imports in Boot 4 | Does not compile; missing `-test` starter | New package and starter from the table |
| `@DataJpaTest` against H2 while production runs PostgreSQL | Dialect and constraint differences slip through | Testcontainers + `@AutoConfigureTestDatabase(replace = NONE)` |
| `@DirtiesContext` on many classes | Context and container restarts, minutes lost | `@MockitoBean` or reset state yourself |
| Real secrets or real IdP in tests | Leaks, flaky network | Stub clients, `@MockitoBean JwtDecoder`, `jwt()` post-processor |

## Checklist for a test change
- [ ] Test layer matches the risk: logic unit test, slice, or full context; test starter and slice imports match the Boot major; `@MockitoBean` on Boot 3.4+/4.
- [ ] Repository and integration tests use Testcontainers with `@ServiceConnection` and a pinned image tag; no H2 substitute for PostgreSQL behaviour.
- [ ] `@SpringBootTest` with MockMvc has `@AutoConfigureMockMvc` on Boot 3 and Boot 4.
- [ ] Security tests cover 401, 403 and the allowed role; no CSRF token missing on cookie-based POST tests.
- [ ] No `Thread.sleep`, no random data, no shared mutable static state, no `@DirtiesContext` unless justified; test names state the behaviour (`rejectsBlankCustomer`).

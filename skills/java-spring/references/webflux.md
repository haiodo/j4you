# WebFlux, Reactor, R2DBC and WebClient
Use WebFlux only when the whole stack is non-blocking. A single JDBC or JPA call on the event loop stalls every request handled by that thread.

| Need | Stack |
|---|---|
| CRUD over JPA/JDBC, moderate concurrency | Spring MVC. On Java 21+ add `spring.threads.virtual.enabled=true` |
| Streaming, SSE, many concurrent I/O calls, R2DBC, reactive Mongo/Redis | WebFlux |
| WebFlux plus JPA or JDBC | Wrong. Keep MVC or move the data access to R2DBC |
| Virtual threads | Servlet/imperative only; no effect on Netty or WebFlux |

Dependencies: `spring-boot-starter-webflux` on both Boot lines (`spring-boot-starter-data-r2dbc` for R2DBC). Tests: Boot 3 uses `spring-boot-starter-test`; Boot 4 adds `spring-boot-starter-webflux-test`. `io.projectreactor:reactor-test` (version from the BOM) provides `StepVerifier`. Boot 4 test slices moved: `@WebFluxTest` is `org.springframework.boot.webflux.test.autoconfigure.WebFluxTest` (Boot 3: `org.springframework.boot.test.autoconfigure.web.reactive.WebFluxTest`).

## Controller
```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import reactor.core.publisher.Mono;
record CreateOrderRequest(@NotBlank String customerId) {
}
record OrderResponse(Long id, String customerId, String status) {
}
@RestController
@RequestMapping("/api/v1/orders")
class OrderController {
    private final OrderService orders;
    OrderController(OrderService orders) {
        this.orders = orders;
    }
    @GetMapping("/{id}")
    Mono<OrderResponse> get(@PathVariable Long id) {
        return orders.findById(id);
    }
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    Mono<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request) {
        return orders.create(request);
    }
}
```

- Return `Mono<T>` / `Flux<T>` directly; `@ResponseStatus` or `ResponseEntity` sets 201/204.
- Everything that is true for MVC controllers still applies: records as DTOs, `@Valid`, thin controllers, no entity in the response.
- Functional style: `RouterFunction<ServerResponse>` plus handler functions is equivalent. Use one style per codebase; annotated controllers are the default for weak models.
- A `Flux` returned with `application/json` is serialized as one JSON array. For streaming use `produces = MediaType.TEXT_EVENT_STREAM_VALUE` (SSE; wrap elements in `ServerSentEvent` when event fields are needed) and assert the content type in a test.

## Service and operators
```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import reactor.core.publisher.Mono;
@Service
class OrderService {
    private final OrderRepository orders;
    OrderService(OrderRepository orders) {
        this.orders = orders;
    }
    Mono<OrderResponse> findById(Long id) {
        return orders.findById(id)
                .map(OrderService::toResponse)
                .switchIfEmpty(Mono.error(new OrderNotFoundException(id)));
    }
    @Transactional
    public Mono<OrderResponse> create(CreateOrderRequest request) {
        return orders.save(new Order(null, request.customerId(), "NEW"))
                .map(OrderService::toResponse);
    }
    private static OrderResponse toResponse(Order order) {
        return new OrderResponse(order.id(), order.customerId(), order.status());
    }
}
```

A reactive pipeline does nothing until someone subscribes. The framework subscribes to the returned `Mono`/`Flux`; `@Transactional` starts the transaction at subscription and rolls back when the signal is an error. Services must return the pipeline untouched, not subscribe to it.

| Operator | Meaning | Trap |
|---|---|---|
| `map` | Synchronous 1:1 transform | Never put I/O or blocking code here |
| `flatMap` | Asynchronous 1:N, subscribed concurrently | Order not preserved; unbounded by default |
| `flatMap(fn, 8)` | Same, at most 8 in flight | Required when calling a remote service per element |
| `concatMap` | Asynchronous, strictly sequential | Preserves order, lower throughput |
| `flatMapSequential` | Concurrent, results in source order | Buffers out-of-order results |
| `switchIfEmpty(Mono.error(...))` | Alternative when empty | Use `Mono.error`, not `Mono.just` or a thrown exception |
| `defaultIfEmpty(value)` | Constant fallback when empty | For values only, not for errors |
| `onErrorResume` | Replace an error with another publisher | Broad `Exception.class` hides bugs; narrow it |
| `onErrorMap` | Translate the exception type | Keep the cause: `ex -> new X(ex)` |
| `timeout(Duration)` | Fail when no signal within the window | Apply per outbound call; throws `TimeoutException` |
| `retryWhen(Retry.backoff(3, ...))` | Bounded retries with backoff | Idempotent operations only |
| `Mono.zip(a, b)` | Parallel combine | Empty source makes the whole zip empty |
| `then` / `thenReturn` | Ignore the value, continue | Common after `save()` |
| `defer` | Build the publisher lazily per subscription | Needed for per-request state in shared code |
| `doOnNext` | Side effect (log, metric) | Never block inside |

## Never block the event loop
- NEVER call `.block()`, `.blockFirst()`, `.blockLast()`, `.toFuture().join()`, `Thread.sleep`, `JDBC`, JPA, `RestTemplate`, `Files.read*` or `synchronized` waits inside a reactive pipeline. A Netty event-loop thread serves many requests; one blocked thread stalls all of them.
- `.block()` is acceptable only in `main`, in a CLI/test harness outside the request path, or in a `@PostConstruct` warmup where blocking is the point. Not in a controller, service, repository or filter.
- `publishOn(Schedulers.boundedElastic())` around a blocking call is a workaround, not a fix: it hides the blocking call and can exhaust the worker pool. Replace the blocking client with a reactive one (WebClient, R2DBC, reactive driver).
- Virtual threads do not help WebFlux: Netty handles requests on its own event loops, not on per-task virtual threads. If the stack stays JDBC, move to MVC + virtual threads (Java 21+).
- Detect blocking in tests: add BlockHound (`io.projectreactor.tools:blockhound`) and call `BlockHound.install()` in a test setup on a supported JDK; it fails the test when a blocking call runs on a non-blocking thread. Review every `Schedulers.` or `subscribe(` call as a suspect.

## Concurrency and context
```java
// bounded fan-out: at most 8 remote calls in flight, results are combined after all complete
Flux<Price> prices = Mono.fromCallable(() -> List.of("a", "b", "c"))
        .flatMapMany(Flux::fromIterable)
        .flatMap(priceClient::fetch, 8)
        .collectList()
        .flatMapMany(Flux::fromIterable);
```

```java
Mono<OrderResponse> load(Long id, String tenantId) {
    return orders.findById(id)
            .contextWrite(Context.of("tenantId", tenantId))
            .map(OrderService::toResponse);
}
// read it: Mono.deferContextual(context -> Mono.justOrEmpty(context.<String>get("tenantId")))
//            .switchIfEmpty(Mono.error(new IllegalStateException("tenantId missing")))
```

- `ThreadLocal` (MDC, tenant, locale) is not available inside operators that run on another thread. Security context and transaction context are propagated by Spring; MDC needs Micrometer context propagation or explicit `Context` usage. Read optional keys with `Mono.justOrEmpty(context.<String>get(...))`, not `context.get(...)` alone (NPE when absent).
- Use `flatMap(fn, concurrency)` everywhere a per-element remote call is made; an unbounded `flatMap` over 10k items opens 10k connections.
- `Mono.zip` fails fast on the first error and is empty if any source is empty; use `switchIfEmpty` on each source when that matters.
- Prefer `Schedulers.boundedElastic()` only for unavoidable blocking third-party clients, wrapped via `Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())`; never `Schedulers.immediate()` hacks.

## WebClient
```java
import java.time.Duration;
import java.util.concurrent.TimeoutException;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientException;
import reactor.core.publisher.Mono;
@ConfigurationProperties("inventory")
record InventoryProperties(String baseUrl, Duration timeout) {
}
record InventoryLevel(String sku, int available) {
}
class InventoryUnavailableException extends RuntimeException {
    InventoryUnavailableException(String sku, Throwable cause) {
        super("Inventory unavailable for " + sku, cause);
    }
}
@Component
class InventoryClient {
    private final WebClient client;
    private final InventoryProperties properties;
    InventoryClient(WebClient.Builder builder, InventoryProperties properties) {
        this.properties = properties;
        this.client = builder.baseUrl(properties.baseUrl()).build();
    }
    Mono<InventoryLevel> level(String sku) {
        return client.get()
                .uri("/inventory/{sku}", sku)
                .retrieve()
                .bodyToMono(InventoryLevel.class)
                .timeout(properties.timeout())
                .onErrorMap(WebClientException.class,
                        ex -> new InventoryUnavailableException(sku, ex))
                .onErrorMap(TimeoutException.class,
                        ex -> new InventoryUnavailableException(sku, ex));
    }
}
```

- Inject the auto-configured `WebClient.Builder` (prototype-scoped) and call `build()` per client; never create `WebClient.create()` per request.
- `.timeout(Duration)` bounds the whole call. The connector has no response timeout by default; for connect/response timeouts supply `new ReactorClientHttpConnector(HttpClient.create().option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 2_000).responseTimeout(Duration.ofSeconds(5)))` (Reactor Netty) or configure the underlying HTTP client's timeouts. Do not rely on `.timeout` alone for slow-body downloads.
- `retrieve()` turns 4xx/5xx into `WebClientResponseException` (`WebClientResponseException.NotFound`, `BadRequest`, ...), a `WebClientException`; transport failures are `WebClientRequestException`, also a `WebClientException`; `.timeout(...)` throws `TimeoutException`. Map both classes as above; never return raw client exceptions to controllers. Use `.onStatus(...)` or `.exchangeToMono(...)` when the error body matters. `restClient` (blocking, MVC side) is the servlet equivalent.
- `bodyToMono` of an empty body is `Mono.empty()`: use `switchIfEmpty` if the value is required. `retrieve()` does not deserialize error bodies into `ProblemDetail` for you.
- Tests cover both mappings: a stubbed `ExchangeFunction` returning 503 (`ClientResponse.create(HttpStatus.SERVICE_UNAVAILABLE).build()`) must emit `InventoryUnavailableException`, and a never-completing stub with a short timeout must also emit it (`StepVerifier`).

## R2DBC
```java
import org.springframework.data.annotation.Id;
import org.springframework.data.relational.core.mapping.Table;
@Table("orders")
record Order(@Id Long id, String customerId, String status) {
}
```

```java
import org.springframework.data.r2dbc.repository.Query;
import org.springframework.data.r2dbc.repository.R2dbcRepository;
import reactor.core.publisher.Flux;
interface OrderRepository extends R2dbcRepository<Order, Long> {
    Flux<Order> findByCustomerId(String customerId);
    @Query("select * from orders where status = :status order by id limit :limit")
    Flux<Order> findByStatus(String status, int limit);
}
```

```yaml
spring.r2dbc:
  url: r2dbc:postgresql://localhost:5432/orders
  username: ${DB_USER:orders}
  password: ${DB_PASSWORD}
  pool: {initial-size: 5, max-size: 20}
```

- R2DBC has no Hibernate: no lazy loading, no `@EntityGraph`, no dirty checking. Optimistic locking still exists: annotate a field with `org.springframework.data.annotation.Version`; save/update/delete with a stale version throws `OptimisticLockingFailureException`. Records are fine as R2DBC entities (immutable, constructor-bound).
- Joins are explicit SQL in `@Query`; map results to projections with `DatabaseClient` or repository methods. Keep queries simple; complex reads are easier with `DatabaseClient.sql(...)`.
- `@Transactional` on a reactive service method requires a reactive transaction manager (Boot auto-configures `R2dbcTransactionManager` when `spring-boot-starter-data-r2dbc` is present). The transaction is bound to the subscriber context, not to a ThreadLocal.
- Migrations: Flyway/Liquibase use JDBC and are not reactive. Run them at startup through the Flyway starter with a JDBC driver (both `postgresql` and `r2dbc-postgresql` on the classpath), or as a separate deploy step. `spring.r2dbc` config does not feed Flyway.
- Pool sizing: `max-size` is the real concurrency limit on the database. Size it to DB capacity, not to the number of reactive requests.

## Error handling
```java
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
class OrderErrorHandler {
    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail notFound(OrderNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }
}
```

- `@RestControllerAdvice` works in WebFlux the same way as in MVC. `ResponseStatusException(HttpStatus.NOT_FOUND, "...")` is the quick inline alternative.
- Functional endpoints: return `ServerResponse.status(...).bodyValue(problem)` or `Mono<ServerResponse>` and map errors in the handler.
- Errors flowing through a `Flux` end the stream and cancel the subscription; a partially streamed response cannot be turned into a 500 afterwards. Validate before streaming.
- Log once at the boundary; do not log every error inside operators with `doOnError` in addition to the advice.

## Testing
```java
import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.Mockito.when;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import reactor.core.publisher.Mono;
import reactor.test.StepVerifier;
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    @Mock
    OrderRepository orders;
    OrderService service;
    @BeforeEach
    void setUp() {
        service = new OrderService(orders);
    }
    @Test
    void unknownOrderIsAnError() {
        when(orders.findById(99L)).thenReturn(Mono.empty());
        StepVerifier.create(service.findById(99L))
                .expectError(OrderNotFoundException.class)
                .verify();
    }
}
```

- `StepVerifier` is the unit test tool for any publisher: `assertNext`, `expectNextCount`, `expectError(Class)`, `verifyComplete()`, `verify(Duration)` (timeout), `thenCancel().verify()` for infinite sources.
- Stub repositories with `Mono.just` / `Mono.empty()` / `Mono.error(...)`; never with `null`. Use `Mono.never()` and `expectNoEvent(Duration)` to assert silence.
- For timeouts, pass a `StepVerifier.withVirtualTime(() -> ...)` or `verify(Duration.ofSeconds(1))`; do not sleep.
- Web layer without a Spring context: `WebTestClient.bindToController(new OrderController(service)).controllerAdvice(new OrderErrorHandler()).build()`; then `client.get().uri(...).exchange().expectStatus().isNotFound().expectBody().jsonPath("$.status").isEqualTo(404)`.
- Full reactive integration: `@SpringBootTest(webEnvironment = RANDOM_PORT)` with R2DBC Testcontainers (see `testing.md`, including the Boot 4 Testcontainers 2 names). `@WebFluxTest` in Boot 4 lives in `org.springframework.boot.webflux.test.autoconfigure`.
- Context propagation: `StepVerifier` can check context with `.expectAccessibleContext().hasKey("tenantId").then()`.

## Checklist for a reactive change
- [ ] No blocking call, no `.block()`, no JDBC/JPA in any pipeline that serves a request.
- [ ] Every per-element remote call has a concurrency bound and a timeout.
- [ ] Errors mapped to domain exceptions, then `ProblemDetail`; no raw client exceptions leak; no unbounded `flatMap`; retries bounded and idempotent.
- [ ] No `ThreadLocal` reliance; request-scoped values passed via Reactor `Context` or arguments.
- [ ] Tests use `StepVerifier` and `WebTestClient`, no sleeps; R2DBC entities use `@Id`/`@Table`, SQL reviewed, pool sized to DB capacity.

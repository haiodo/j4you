# Java Testing - Unit Patterns

Seven self-contained examples (1-5 and 8-9). Examples 6-7 (Testcontainers, Awaitility) live in `integration-patterns.md`. Each Java block includes the production types it tests in the same file, so the block can be dropped into `src/test/java` or a scratch project and compiled as one unit. Package-private types keep each example short; real projects put production types in `src/main/java`.

Examples 1-5, 8 and 9 were compiled and executed against JUnit Jupiter 5.11.4 and 6.0.2, AssertJ 3.27.6, Mockito 5.20.0 and Awaitility 4.3.0. Spring Boot slice and integration test patterns: use the java-spring skill (`references/testing.md`).

## 1. Mockito unit test with AssertJ and @ExtendWith

Mock only the boundaries (`OrderRepository`, `PaymentGateway`). Use the real `Order` record. Verify the state change that the caller cannot see from the return value alone, and verify that nothing is paid when the order is missing.

```java
package com.example.order;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.BDDMockito.given;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.verifyNoInteractions;

enum OrderStatus { NEW, PAID }

record Order(long id, OrderStatus status, BigDecimal total) {
    Order paid() {
        return new Order(id, OrderStatus.PAID, total);
    }
}

class OrderNotFoundException extends RuntimeException {
    OrderNotFoundException(long id) {
        super("Order " + id + " not found");
    }
}

interface OrderRepository {
    Optional<Order> findById(long id);

    Order save(Order order);
}

interface PaymentGateway {
    boolean charge(long orderId, BigDecimal amount);
}

class OrderService {
    private final OrderRepository orders;
    private final PaymentGateway payments;

    OrderService(OrderRepository orders, PaymentGateway payments) {
        this.orders = orders;
        this.payments = payments;
    }

    Order pay(long orderId) {
        Order order = orders.findById(orderId).orElseThrow(() -> new OrderNotFoundException(orderId));
        if (!payments.charge(orderId, order.total())) {
            throw new IllegalStateException("Payment declined for order " + orderId);
        }
        return orders.save(order.paid());
    }
}

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orders;

    @Mock
    private PaymentGateway payments;

    @InjectMocks
    private OrderService service;

    @Test
    @DisplayName("marks the order PAID and saves it when payment succeeds")
    void should_markOrderPaid_when_paymentSucceeds() {
        // Given
        Order order = new Order(42L, OrderStatus.NEW, new BigDecimal("19.99"));
        given(orders.findById(42L)).willReturn(Optional.of(order));
        given(payments.charge(42L, new BigDecimal("19.99"))).willReturn(true);
        given(orders.save(any(Order.class))).willAnswer(invocation -> invocation.getArgument(0));

        // When
        Order result = service.pay(42L);

        // Then
        assertThat(result.status()).isEqualTo(OrderStatus.PAID);
        ArgumentCaptor<Order> saved = ArgumentCaptor.forClass(Order.class);
        verify(orders).save(saved.capture());
        assertThat(saved.getValue())
            .extracting(Order::id, Order::status)
            .containsExactly(42L, OrderStatus.PAID);
    }

    @Test
    @DisplayName("throws OrderNotFoundException without calling payment when the order is missing")
    void should_throwNotFound_when_orderDoesNotExist() {
        given(orders.findById(7L)).willReturn(Optional.empty());

        assertThatThrownBy(() -> service.pay(7L))
            .isInstanceOf(OrderNotFoundException.class)
            .hasMessage("Order 7 not found");

        verifyNoInteractions(payments);
    }
}
```

Notes:
- `MockitoExtension` uses strict stubs by default: every `given(...)` above is consumed. Add a stub the test never reaches and the test fails with `UnnecessaryStubbingException`.
- `@InjectMocks` uses constructor injection here because `OrderService` has one constructor. If construction gets complex, build the service yourself in a field initializer instead.
- `verifyNoInteractions(payments)` is the assertion behind "payment is not attempted". Without it, a refactor could charge before checking the order and the test would stay green.
- Do not assert `verify(orders, never()).save(any())` here: `verifyNoInteractions` already covers the meaningful boundary, and extra negative verifications couple to internals.

## 2. Parameterized tests with @CsvSource and @MethodSource

`@CsvSource` for literal rows, including enum conversion and boundary rows. `@MethodSource` when rows are objects or are built with code.

```java
package com.example.pricing;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.Arguments;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.MethodSource;

import java.util.stream.Stream;

import static org.assertj.core.api.Assertions.assertThat;

enum CustomerTier { REGULAR, SILVER, GOLD }

class DiscountCalculator {
    int discountPercent(CustomerTier tier, int years) {
        if (years < 0) {
            throw new IllegalArgumentException("years must not be negative");
        }
        return switch (tier) {
            case REGULAR -> 0;
            case SILVER -> 5 + Math.min(years, 5);
            case GOLD -> 10 + Math.min(years * 2, 10);
        };
    }
}

class DiscountCalculatorTest {

    private final DiscountCalculator calculator = new DiscountCalculator();

    @ParameterizedTest(name = "{0} with {1} years -> {2}%")
    @CsvSource({
        "REGULAR, 0, 0",
        "REGULAR, 10, 0",
        "SILVER, 0, 5",
        "SILVER, 3, 8",
        "SILVER, 4, 9",
        "SILVER, 5, 10",
        "SILVER, 20, 10",
        "GOLD, 0, 10",
        "GOLD, 4, 18",
        "GOLD, 5, 20",
        "GOLD, 10, 20"
    })
    @DisplayName("discountPercent follows the tier table and caps loyalty years")
    void should_computeDiscount_fromTierAndYears(CustomerTier tier, int years, int expectedPercent) {
        assertThat(calculator.discountPercent(tier, years)).isEqualTo(expectedPercent);
    }

    @ParameterizedTest(name = "{0} years for {1} -> {2}%")
    @MethodSource("discountCases")
    void should_computeDiscount_fromGeneratedCases(CustomerTier tier, int years, int expectedPercent) {
        assertThat(calculator.discountPercent(tier, years)).isEqualTo(expectedPercent);
    }

    static Stream<Arguments> discountCases() {
        return Stream.of(
            Arguments.of(CustomerTier.SILVER, 2, 7),
            Arguments.of(CustomerTier.SILVER, 9, 10),
            Arguments.of(CustomerTier.GOLD, 1, 12));
    }
}
```

Notes:
- Rows include the cap boundaries: `SILVER,4 -> 9`, `SILVER,5 -> 10`, `SILVER,20 -> 10` and `GOLD,4 -> 18`, `GOLD,5 -> 20`, `GOLD,10 -> 20`, plus the zero case. A parameterized test earns its name by covering boundaries, not by repeating the happy path.
- `@CsvSource` converts `REGULAR` to `CustomerTier` through JUnit's built-in enum conversion. Values are trimmed by default; do not add spaces that matter.
- The `@MethodSource` factory must be `static` unless the class uses `@TestInstance(PER_CLASS)`.
- `@EnumSource` is for "every constant" without expected values, e.g. `assertThat(SomeEnum.values()).allSatisfy(...)` or a smoke test over all tiers.

## 3. Exception, message and cause assertions

```java
package com.example.config;

import org.junit.jupiter.api.Test;

import java.nio.file.Path;

import static org.assertj.core.api.Assertions.assertThatCode;
import static org.assertj.core.api.Assertions.assertThatExceptionOfType;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class ConfigException extends RuntimeException {
    ConfigException(String message, Throwable cause) {
        super(message, cause);
    }
}

class ConfigLoader {
    String formatOf(Path file) {
        String name = file.getFileName().toString();
        if (!name.endsWith(".json")) {
            throw new ConfigException("Cannot load config: " + name,
                new IllegalArgumentException("Unsupported extension: " + name));
        }
        return "json";
    }
}

class ConfigLoaderTest {

    private final ConfigLoader loader = new ConfigLoader();

    @Test
    void should_reportMessageAndCause_when_extensionIsUnsupported() {
        Path file = Path.of("settings.yaml");

        assertThatThrownBy(() -> loader.formatOf(file))
            .isInstanceOf(ConfigException.class)
            .hasMessage("Cannot load config: settings.yaml")
            .hasCauseInstanceOf(IllegalArgumentException.class)
            .hasRootCauseMessage("Unsupported extension: settings.yaml");
    }

    @Test
    void should_reportTypedException_when_extensionIsUnsupported() {
        assertThatExceptionOfType(ConfigException.class)
            .isThrownBy(() -> loader.formatOf(Path.of("settings.yaml")))
            .withMessageContaining("settings.yaml")
            .withCauseInstanceOf(IllegalArgumentException.class);
    }

    @Test
    void should_acceptJsonFile() {
        assertThatCode(() -> loader.formatOf(Path.of("settings.json")))
            .doesNotThrowAnyException();
    }
}
```

Notes:
- `assertThatThrownBy` asserts the type first; `hasCauseInstanceOf` and `hasRootCauseMessage` pin the chain that operators rely on.
- `assertThatExceptionOfType(X.class).isThrownBy(...)` is the readable alternative when the expected type is the headline; both work.
- `assertThatCode(...).doesNotThrowAnyException()` is the "no exception" case. Do not call the method outside an assertion in a test that is about not throwing: a thrown exception then fails the test with a raw stack trace instead of a clear assertion.
- Never assert on the full stack trace or file/line numbers.

BAD:

```java
try {
    loader.formatOf(file);
    fail("expected ConfigException");
} catch (Exception e) {
    assertTrue(e.getMessage().contains("Unsupported extension"));
}
```

Problems: catches `Exception` (a typo or NPE with a matching message passes), swallows the type and cause, and the message check runs against the outer message which does not contain the cause text.

## 4. @TempDir file test

```java
package com.example.files;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class LineSorter {
    Path sort(Path input, Path output) throws IOException {
        List<String> lines = new ArrayList<>(Files.readAllLines(input));
        Collections.sort(lines);
        Files.write(output, lines);
        return output;
    }
}

class LineSorterTest {

    private final LineSorter sorter = new LineSorter();

    @Test
    void should_sortLinesIntoOutputFile(@TempDir Path tempDir) throws IOException {
        Path input = tempDir.resolve("input.txt");
        Path output = tempDir.resolve("sorted.txt");
        Files.writeString(input, """
            gamma
            alpha
            beta
            """);

        sorter.sort(input, output);

        assertThat(Files.readAllLines(output)).containsExactly("alpha", "beta", "gamma");
    }
}
```

Notes:
- `@TempDir` as a method parameter gives a fresh directory per test; JUnit deletes it afterward. A non-static field also gets a fresh directory per test, because under the default `PER_METHOD` lifecycle JUnit creates a new test instance for every method. A directory shared by the whole class needs a `static` field or `@TestInstance(PER_CLASS)`.
- The text block ends after `beta` with a trailing newline; `readAllLines` returns three lines and the assertion does not care about the trailing newline. If a fixture's exact bytes matter, put the closing `"""` on the last content line or trim in the test deliberately.
- Never write to a fixed path such as `Path.of("/tmp/out.txt")` or `Path.of("target/test.txt")`: parallel tests and leftover files make it flaky.
- Put binary or large fixtures in `src/test/resources` and resolve them with `getResource(...)`, not with relative paths from the working directory.

## 5. Clock and time-dependent code

Inject `java.time.Clock` into production code. In tests, fix the instant.

```java
package com.example.subscription;

import org.junit.jupiter.api.Test;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;

import static org.assertj.core.api.Assertions.assertThat;

record Subscription(long id, Instant expiresAt) {
}

class SubscriptionExpiry {
    private final Clock clock;

    SubscriptionExpiry(Clock clock) {
        this.clock = clock;
    }

    boolean isExpired(Subscription subscription) {
        return subscription.expiresAt().isBefore(clock.instant());
    }
}

class SubscriptionExpiryTest {

    private static final Instant NOW = Instant.parse("2026-01-15T10:00:00Z");
    private final Clock clock = Clock.fixed(NOW, ZoneOffset.UTC);
    private final SubscriptionExpiry expiry = new SubscriptionExpiry(clock);

    @Test
    void should_beExpired_when_expiryIsBeforeNow() {
        assertThat(expiry.isExpired(new Subscription(1L, NOW.minusSeconds(1)))).isTrue();
    }

    @Test
    void should_notBeExpired_when_expiryEqualsNow() {
        assertThat(expiry.isExpired(new Subscription(1L, NOW))).isFalse();
    }

    @Test
    void should_notBeExpired_when_expiryIsAfterNow() {
        assertThat(expiry.isExpired(new Subscription(1L, NOW.plusSeconds(1)))).isFalse();
    }
}
```

Notes:
- The test never calls `Instant.now()`. The equality case (`expiresAt == NOW`) pins the `isBefore` boundary; flipping it to `!isAfter` turns that test red.
- `Clock.fixed(instant, zone)` needs an explicit zone; use `ZoneOffset.UTC` unless the behavior depends on a local zone. For zone-sensitive logic, add a case with `ZoneId.of("Europe/Berlin")`.
- For code that only needs the instant and not a time zone, injecting `Clock` is still the uniform choice across java.time.
- Production wiring passes `Clock.systemUTC()`; tests pass `Clock.fixed(...)`. Never use `Thread.sleep` to cross a time boundary.

## 8. Test data builder

Build valid objects with defaults; override only the fields the test is about.

```java
package com.example.customer;

import org.junit.jupiter.api.Test;

import java.util.List;

import static com.example.customer.CustomerTestData.aCustomer;
import static org.assertj.core.api.Assertions.assertThat;

enum CustomerTier { REGULAR, SILVER, GOLD }

record Customer(long id, String email, String name, boolean active, CustomerTier tier, List<String> tags) {
    Customer {
        tags = List.copyOf(tags);
    }
}

class CustomerDiscounts {
    int discountPercent(Customer customer) {
        if (!customer.active()) {
            return 0;
        }
        return switch (customer.tier()) {
            case REGULAR -> 0;
            case SILVER -> 5;
            case GOLD -> 10;
        };
    }
}

final class CustomerTestData {

    private long id = 1L;
    private String email = "customer@example.com";
    private String name = "Test Customer";
    private boolean active = true;
    private CustomerTier tier = CustomerTier.REGULAR;
    private List<String> tags = List.of();

    private CustomerTestData() {
    }

    static CustomerTestData aCustomer() {
        return new CustomerTestData();
    }

    CustomerTestData withId(long id) {
        this.id = id;
        return this;
    }

    CustomerTestData withEmail(String email) {
        this.email = email;
        return this;
    }

    CustomerTestData withTier(CustomerTier tier) {
        this.tier = tier;
        return this;
    }

    CustomerTestData inactive() {
        this.active = false;
        return this;
    }

    CustomerTestData withTags(String... tags) {
        this.tags = List.of(tags);
        return this;
    }

    Customer build() {
        return new Customer(id, email, name, active, tier, tags);
    }
}

class CustomerDiscountsTest {

    private final CustomerDiscounts discounts = new CustomerDiscounts();

    @Test
    void should_notDiscount_when_customerIsInactive() {
        Customer customer = aCustomer().withTier(CustomerTier.GOLD).inactive().build();

        assertThat(discounts.discountPercent(customer)).isZero();
    }

    @Test
    void should_discountByTier_when_customerIsActive() {
        Customer customer = aCustomer().withTier(CustomerTier.SILVER).build();

        assertThat(discounts.discountPercent(customer)).isEqualTo(5);
    }
}
```

Notes:
- `aCustomer()` states the intent: every unmentioned field is valid by default. The reader sees exactly what matters (`withTier(GOLD)`, `inactive()`).
- The test class holds one public static factory (`aCustomer`), one method per meaningful variation, and `build()`.
- Put test data builders in `src/test/java` under a `testdata` package; never in `src/main/java`.
- Builders are mutable per instance, so create a new `aCustomer()` in every test. Never cache one in a `static final` field or share it between tests.
- A record with a mutable component copies it in the compact constructor (`List.copyOf(tags)`), which keeps the fixture safe from later changes.

## 9. Concurrency test with CountDownLatch

Start all worker threads together, collect their futures, and assert the invariant.

```java
package com.example.counter;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.Timeout;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

import static org.assertj.core.api.Assertions.assertThat;

class Counter {
    private final AtomicInteger value = new AtomicInteger();

    void increment() {
        value.incrementAndGet();
    }

    int value() {
        return value.get();
    }
}

class CounterConcurrencyTest {

    private static final int THREADS = 8;
    private static final int INCREMENTS_PER_THREAD = 1_000;

    @Test
    @Timeout(10)
    void should_countEveryIncrement_when_threadsIncrementConcurrently() throws Exception {
        Counter counter = new Counter();
        CountDownLatch ready = new CountDownLatch(THREADS);
        CountDownLatch start = new CountDownLatch(1);
        ExecutorService executor = Executors.newFixedThreadPool(THREADS);
        List<Future<?>> futures = new ArrayList<>();
        try {
            for (int i = 0; i < THREADS; i++) {
                futures.add(executor.submit(() -> {
                    ready.countDown();
                    start.await();
                    for (int j = 0; j < INCREMENTS_PER_THREAD; j++) {
                        counter.increment();
                    }
                    return null;
                }));
            }
            assertThat(ready.await(5, TimeUnit.SECONDS)).isTrue();
            start.countDown();
            for (Future<?> future : futures) {
                future.get(5, TimeUnit.SECONDS);
            }
        } finally {
            executor.shutdownNow();
        }

        assertThat(counter.value()).isEqualTo(THREADS * INCREMENTS_PER_THREAD);
    }
}
```

Notes:
- `ready` (size N) + `start` (size 1) is the start-gate pattern: every worker is parked on `start`, the test waits until all are ready, then releases them at once. Without it, early threads can finish before later ones start and race bugs may never appear.
- `future.get(5, TimeUnit.SECONDS)` does two jobs: it bounds the wait and rethrows a worker exception wrapped in `ExecutionException`, failing the test. An unread `executor.execute(...)` would swallow the failure and the test would only fail later on a wrong count or not at all.
- `@Timeout(10)` on the test is the outer hang guard; `future.get` and `ready.await` carry shorter inner bounds.
- The executor is shut down in `finally` with `shutdownNow()`. Do not rely on `ExecutorService` being `AutoCloseable`: that started in Java 19 and the baseline here is 17.
- Assert the invariant (`THREADS * INCREMENTS_PER_THREAD`), not timings or interleavings. Never add `Thread.sleep` or a spin loop to "let threads finish".
- To test a class that must be thread-safe, run the test repeatedly before trusting it, e.g. repeat the test class in the IDE or run a loop; a concurrency test that passes once proves little.

## Version notes

### JUnit 5 vs JUnit 6

- Jupiter API and packages are the same (`org.junit.jupiter.api.*`, `org.junit.jupiter.params.*`). The examples above compile unchanged on Jupiter 5.11.4 and 6.0.2.
- JUnit 6.0 requires Java 17+ (JUnit 5 supported Java 8+), uses one version number for all Platform/Jupiter/Vintage modules, and removes only APIs deprecated for over two years. Source: JUnit wiki "Upgrading to JUnit 6.0" and the 6.0.0 release notes.
- Spring Boot 4.0.2 manages JUnit Jupiter 6.0.2; Spring Boot 3.x manages Jupiter 5.x (read from `spring-boot-dependencies` POMs).
- JUnit 6 deprecates the `JRE.JAVA_8` to `JRE.JAVA_16` constants and changes the default for `@EnabledForJreRange` to Java 17. Do not write JRE-range conditions below 17 in new tests.
- Migrating from JUnit 4: replace `@org.junit.Test` with `@org.junit.jupiter.api.Test`, `@RunWith(MockitoJUnitRunner.class)` with `@ExtendWith(MockitoExtension.class)`, `@Before`/`@After` with `@BeforeEach`/`@AfterEach`, `@Rule ExpectedException` with `assertThatThrownBy`, and `Assert.assertEquals` with AssertJ. Never mix JUnit 4 and Jupiter in one test class.

### Testcontainers 1.x vs 2.x

- Testcontainers version notes live with the container example: see `integration-patterns.md`.

### Not verified here / ceilings

- Snippets were compiled with JDK 26 `javac --release 17`; examples 1-5, 8 and 9 were run on JUnit 5 and 6. Exact behavior of a library version newer than the ones listed is not claimed; re-check release notes before upgrading major versions.

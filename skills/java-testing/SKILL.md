---
name: java-testing
description: "Java testing with JUnit 5/6 (Jupiter), AssertJ, Mockito, Testcontainers and Awaitility. Use when asked to add tests, write tests, improve test quality, fix a flaky test or raise coverage. Framework-agnostic; Spring test slices: java-spring skill."
license: MIT
user-invocable: true
metadata:
  version: 1.0.0
  sources:
    - decebals/test-quality.md
    - jeffallan/testing-patterns.md
    - emj-SKILL.md
    - ecc-java.md
---

# Java Testing

Prove behavior through the public API; every test fails for the right reason when behavior breaks. Examples: `references/unit-patterns.md` and `references/integration-patterns.md`.

## Step 0 - Detect the test stack first

Read `pom.xml`/`build.gradle(.kts)` and 2-3 existing tests first.

| Check | Rule |
|---|---|
| JUnit 4 vs Jupiter | `org.junit.Test` or vintage engine: keep JUnit 4 in that module; else `org.junit.jupiter.api.*`. Never mix in one class |
| JUnit 5 vs 6 | Same Jupiter API and packages. Boot 4.0.x manages Jupiter 6.0.x (Java 17+); Boot 3.x manages 5.x |
| Assertions | AssertJ present: use it. JUnit `Assertions`/Hamcrest in use: match it |
| Mockito | `@ExtendWith(MockitoExtension.class)`; inline mock maker is built in since Mockito 5 |
| Testcontainers | 1.x: `postgresql`, `junit-jupiter`, `org.testcontainers.containers.PostgreSQLContainer<?>`; 2.x: `testcontainers-*` artifacts, `org.testcontainers.postgresql.PostgreSQLContainer` (no `<?>`); same for mysql/kafka. Never mix |
| Spring | Boot 3 vs 4 annotations differ: see java-spring skill |

Match existing package, naming and style. No tests yet: `src/test/java`, mirrored package, `<Type>Test`. Never add dependencies without asking.

## Core principles

- Test behavior through the public API; never private fields, reflection or call order.
- One behavior per test, one reason to fail. Arrange-Act-Assert.
- Names: `should_behavior_when_condition` or a `@DisplayName` sentence.
- Deterministic: injected `Clock`, seeded random, no sleeps, no order dependence.
- Many fast unit tests, few slice/integration tests. If you cannot name an input that makes a test red, delete it.

## JUnit 5/6 essentials

| Annotation | Use |
|---|---|
| `@Test` | one test; no attributes |
| `@ParameterizedTest` + `@ValueSource`/`@EnumSource` | literals, enum constants |
| `@CsvSource` | inline rows: strings, numbers, enums, null |
| `@MethodSource` | `static Stream<Arguments>` for objects and built cases |
| `@Nested` | group by condition; outer `@BeforeEach` runs first |
| `@DisplayName` | readable sentence |
| `@BeforeEach`/`@AfterEach` | fresh fixture and cleanup per test |
| `@BeforeAll`/`@AfterAll` | static unless `@TestInstance(PER_CLASS)` |
| `@TempDir` | fresh temp dir per test, field or parameter |
| `@Timeout` | hang guard, e.g. `@Timeout(5)` |
| `@Disabled("reason")` | temporary skip, reason required |
| `@Tag("integration")` | separate slow suites |
| `assumeTrue`/`assumingThat` | skip when a precondition is missing |

Parameterize 2+ rows sharing one logic; name rows `@ParameterizedTest(name = "{0} -> {1}")`.

## Assertions: AssertJ preferred

| Need | AssertJ |
|---|---|
| value | `assertThat(x).isEqualTo(y)`, `.isNotNull()`, `.isInstanceOf(T.class)` |
| exception | `assertThatThrownBy(() -> call()).isInstanceOf(X.class).hasMessageContaining("...")` |
| no throw | `assertThatCode(() -> call()).doesNotThrowAnyException()` |
| collection | `.hasSize(n)`, `.containsExactly(a, b)`, `.singleElement().satisfies(...)` |
| fields | `.extracting(Order::id, Order::status).containsExactly(1L, PAID)` |
| deep / soft | `.usingRecursiveComparison().ignoringFields("id").isEqualTo(e)`; `SoftAssertions` + `soft.assertAll()` |

- JUnit `assertEquals`/`assertTrue` only if the project already uses them.
- Never try/catch around the call: `assertThatThrownBy` catches `Throwable`. Assert message text only where callers depend on it. Money: `BigDecimal` `.isEqualByComparingTo(...)`.

```java
// BAD: swallows the real exception type
try { service.create(request); fail(); } catch (Exception e) { assertTrue(e.getMessage().contains("email")); }
// GOOD
assertThatThrownBy(() -> service.create(request))
    .isInstanceOf(ValidationException.class)
    .hasMessageContaining("email")
    .hasCauseInstanceOf(IllegalArgumentException.class);
```

## Mockito rules

- Mock at boundaries only: repositories, HTTP/message clients, clocks. Never DTOs, records, collections or the class under test.
- `@ExtendWith(MockitoExtension.class)` with `@Mock`/`@InjectMocks`, or construct with mocks. Strict stubs: an unused stub fails.
- `given(...).willReturn(...)` or `when(...).thenReturn(...)`: match the project, never both.
- `verify` only meaningful interactions/side effects, never getters, mappers or helper calls. `ArgumentCaptor` sparingly, for values computed inside.
- Avoid spies and partial mocks. `mockStatic` only when no seam exists; never assert internal call counts, private state or unrelated call order. `verifyNoInteractions(other)` is fine.

```java
// BAD: mocking a value object, verifying noise
when(email.value()).thenReturn("a@b.c"); service.register(email); verify(email).value();
// GOOD: real record, repository is the boundary
given(repository.findByEmail("ada@example.com")).willReturn(Optional.of(ada()));
assertThatThrownBy(() -> service.register(new EmailAddress("ada@example.com"))).isInstanceOf(DuplicateEmailException.class);
```

## Test doubles and data

- Builders/factories with defaults (`anOrder().withTotal("10.00").cancelled().build()`); override only what the test is about.
- No shared mutable static fixtures; `static final` immutable constants are fine.
- Files: `@TempDir Path dir`; never hardcoded `/tmp`, `target/` or cwd paths.
- Text blocks for JSON/XML/SQL fixtures; a closing `"""` on its own line adds a newline.
- Time: inject `Clock`; tests use `Clock.fixed(Instant.parse("2026-01-15T10:00:00Z"), ZoneOffset.UTC)`, never `Instant.now()`.
- Randomness: seeded `new Random(42)`, never unseeded in tested code.
- No `Thread.sleep`: Awaitility, `CountDownLatch` or `Future.get(timeout)`; bound every wait.

## Integration tests

- Testcontainers for real PostgreSQL, MySQL or Kafka. Do not use H2 when SQL dialects, JSONB, locking or migrations matter.
- Pin image tags (`postgres:16-alpine`), never `latest`.
- `@Testcontainers` + static `@Container`: one container per class, reused by its test methods, stopped after. Across classes: singleton container or `withReuse(true)` (`testcontainers.reuse.enable=true` in `~/.testcontainers.properties`).
- Clean state per test (truncate/rollback); never rely on order.
- Spring slices (`@SpringBootTest`, `@DataJpaTest`, `@WebMvcTest`, `@MockitoBean`): see java-spring skill.
- Tag slow tests (`@Tag("integration")` or `*IT`). No Docker: report blocked, do not switch to H2.

## Concurrency tests

| Need | Tool |
|---|---|
| all threads start together | `CountDownLatch ready` (size N) + `start` gate (size 1) |
| fixed meeting point | `CyclicBarrier` |
| results, propagated failures | `ExecutorService.submit` + `Future.get(5, TimeUnit.SECONDS)` |
| wait for a condition | `await().atMost(Duration.ofSeconds(5)).untilAsserted(...)` |

- Read every future with a timeout; a bare `execute` swallows worker exceptions and the test passes falsely.
- Shut down in `finally { executor.shutdownNow(); }`; `ExecutorService` is `AutoCloseable` only from Java 19.
- No `Thread.sleep`, `Thread.yield` or spin loops; no wall-clock assertions; assert invariants (final count, uniqueness). On interrupt call `Thread.currentThread().interrupt()`.

## Anti-patterns

| Anti-pattern | Fix |
|---|---|
| `Thread.sleep(1000)` | Awaitility, latch, `Future.get(timeout)` |
| Order-dependent tests, shared static state | fresh fixture per test |
| Asserting on logs or `System.out` | assert result or state |
| Over-mocking DTOs, mappers, collections | mock boundaries only |
| Private methods via reflection | test through the public caller |
| Magic fixtures (`new User(1, "x", null)`) | builder with defaults |
| One giant test, unrelated asserts | split it; parameterize rows |
| `@Disabled` without a reason | `@Disabled("TICKET-123: until ...")` |
| `try/catch` exception assertion | `assertThatThrownBy` / `assertThatCode` |
| `catch (Exception e)` | catch the specific type |

## Coverage

- JaCoCo via the build (`./mvnw verify`, `./gradlew test jacocoTestReport`), report in `target/site/jacoco/` or `build/reports/jacoco/`. Use a version matching the project's bytecode.
- Coverage shows unexecuted lines, not assertion quality. Never chase 100% or add assertion-less tests.
- Prioritize business logic, branches, errors, contracts; skip getters, logic-free records, generated code.
- Edges: null, empty/blank, zero/negative, min/max, overflow, duplicate, not found, invalid input, happy path.
- Mutation thinking: would a wrong constant, negated condition, removed branch or off-by-one turn the test red? If not, it is decoration.

## Verification workflow

1. Use the wrapper: `./mvnw` or `./gradlew`, else `mvn`/`gradle`.
2. Targeted run: `./mvnw -q -Dtest=UserServiceTest test` (`#method` selects one method), or `./gradlew test --tests "com.example.UserServiceTest"` (append `.method`).
3. Read the exact failure: line, expected, actual. Decide whether code or test is wrong. Never weaken an assertion or delete a test to get green; call out obsolete expectations.
4. Full build: `./mvnw verify` / `./gradlew check`.
5. Report exact commands and outcomes. If Java, Docker or network is missing, name tests that did not run; never claim green without running.

## Checklist

- [ ] One behavior per test; fails for the right reason; public API only; explicit exception type/message/cause.
- [ ] Deterministic: `Clock`, seeded random, no sleeps, fresh fixture per test, files in `@TempDir`.
- [ ] Mocks at boundaries only; no unused stubs; no spies of value objects.
- [ ] Targeted test and full build ran; failures quoted exactly.

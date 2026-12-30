# Spring Boot setup - build files, config, vertical slice
Pick the Boot major first, then copy only that block. Coordinates were checked against Maven Central and the Boot 4.0.2 / 3.5.16 BOMs (Dec 2026). Newer 4.x lines exist (4.1, 4.2); keep whatever the project already declares.

## Project structure
```
src/main/java/com/example/orders/
  OrdersApplication.java
  config/    @Configuration classes, @ConfigurationProperties records
  order/     Order, OrderRepository, OrderService, OrderController, DTO records
  error/     OrderNotFoundException, ApiExceptionHandler (@RestControllerAdvice)
src/main/resources/  application.yml, db/migration/V1__create_orders.sql
src/test/java/com/example/orders/  mirrors main
```

Package by layer for small services, by feature when a package would exceed about 10 classes. One public top-level type per file; no `service/impl` split without a second implementation. Domain classes never import `org.springframework.web.*`.

## pom.xml - Spring Boot 4.0.2 (Java 17)
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.0.2</version>
    <relativePath/>
  </parent>
  <groupId>com.example</groupId>
  <artifactId>orders</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <properties><java.version>17</java.version></properties> <!-- raise to 21 or 25 only when the project targets it -->
  <dependencies>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-webmvc</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-flyway</artifactId></dependency>
    <dependency><groupId>org.flywaydb</groupId><artifactId>flyway-database-postgresql</artifactId></dependency>
    <dependency><groupId>org.postgresql</groupId><artifactId>postgresql</artifactId><scope>runtime</scope></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-webmvc-test</artifactId><scope>test</scope></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa-test</artifactId><scope>test</scope></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-testcontainers</artifactId><scope>test</scope></dependency>
    <dependency><groupId>org.testcontainers</groupId><artifactId>testcontainers-postgresql</artifactId><scope>test</scope></dependency>
    <dependency><groupId>org.testcontainers</groupId><artifactId>testcontainers-junit-jupiter</artifactId><scope>test</scope></dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin><groupId>org.springframework.boot</groupId><artifactId>spring-boot-maven-plugin</artifactId></plugin>
    </plugins>
  </build>
</project>
```

Boot 4 no longer infers auto-configuration from a bare library: Flyway needs `spring-boot-starter-flyway`, Liquibase `spring-boot-starter-liquibase`. Add `spring-boot-starter-security-test` and `spring-boot-starter-oauth2-resource-server` / `spring-boot-starter-oauth2-client` when security is used. `spring-boot-starter-classic` and `spring-boot-starter-test-classic` are migration aids, not the target state.

## pom.xml - Spring Boot 3.5.16 (Java 17 or 21)
Same POM with these coordinates; versions come from the parent BOM.

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.5.16</version>
  <relativePath/>
</parent>
```

| Boot 3.5.16 dependency | Replaces in the Boot 4 POM |
|---|---|
| `org.springframework.boot:spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| `org.flywaydb:flyway-core` + `flyway-database-postgresql` | `spring-boot-starter-flyway` + `flyway-database-postgresql` |
| `org.springframework.boot:spring-boot-starter-test` | `spring-boot-starter-webmvc-test` and `spring-boot-starter-data-jpa-test` |
| `org.springframework.security:spring-security-test` (test) | `spring-boot-starter-security-test` |
| `org.testcontainers:postgresql`, `org.testcontainers:junit-jupiter` | `testcontainers-postgresql`, `testcontainers-junit-jupiter` |

Boot 3 `spring-boot-starter-test` already brings JUnit 5, AssertJ, Mockito and the test slices. Boot 4 splits slices into `-test` starters and uses Testcontainers 2.x. `flyway-database-postgresql` is required for PostgreSQL on Flyway 10+ in both lines.

Boot 4 / Framework 7 extras:
- API versioning: `@GetMapping(path = "/{id}", version = "1.0")` with `spring.mvc.apiversion.use.header=API-Version` (or `use.path-segment`, `use.query-parameter`, `use.media-type-parameter`, plus `supported` and `default`). Unversioned mappings keep matching as the lowest priority. Boot 3 has no built-in versioning: prefix paths (`/api/v1/...`).
- HTTP Service Clients: `@HttpExchange` interfaces registered with `@ImportHttpServices(group = "catalog", types = BookClient.class)`; configure `spring.http.serviceclient.catalog.base-url`, `connect-timeout`, `read-timeout`. Needs `spring-boot-starter-restclient` (or `spring-boot-starter-webclient` for reactive). Spring 6 has `@HttpExchange` but you build proxies with `HttpServiceProxyFactory` yourself.
- Null-safety: Boot 4 / Framework 7 APIs use JSpecify (`org.jspecify.annotations.Nullable`); Boot 3 uses `org.springframework.lang.Nullable`.

## build.gradle - Spring Boot 4.0.2
```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.2'
}
java { toolchain { languageVersion = JavaLanguageVersion.of(17) } }
repositories { mavenCentral() }
dependencies {
    implementation platform(org.springframework.boot.gradle.plugin.SpringBootPlugin.BOM_COORDINATES)
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-flyway'
    runtimeOnly 'org.flywaydb:flyway-database-postgresql'
    runtimeOnly 'org.postgresql:postgresql'
    testImplementation 'org.springframework.boot:spring-boot-starter-webmvc-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-data-jpa-test'
    testImplementation 'org.springframework.boot:spring-boot-testcontainers'
    testImplementation 'org.testcontainers:testcontainers-postgresql'
    // plus testcontainers-junit-jupiter and junit-platform-launcher as in the POM
}
```

- `platform(SpringBootPlugin.BOM_COORDINATES)` replaces the `io.spring.dependency-management` plugin: BOM matches the plugin version. Boot 3.5.16: plugin `3.5.16`, `spring-boot-starter-web`, `spring-boot-starter-test`, `org.testcontainers:postgresql`, `org.testcontainers:junit-jupiter`.
- Java level: build `release`/toolchain > user-named version > 17. Both Boot 3.5 and 4.0 baseline is Java 17; examples use 17 and raise it only when the project or user asks.

## Main class and configuration properties
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationPropertiesScan;

@SpringBootApplication
@ConfigurationPropertiesScan
public class OrdersApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrdersApplication.class, args);
    }
}
```

```java
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import java.time.Duration;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

@ConfigurationProperties(prefix = "app")
@Validated
public record AppProperties(
        @NotBlank String publicBaseUrl,
        @Min(1) @Max(500) int maxPageSize,
        @NotNull Duration inventoryTimeout) { }
```

- Records give constructor binding and immutability; never `@Value` fields for three related keys. `@ConfigurationPropertiesScan` scans from the application package down; else `@EnableConfigurationProperties(AppProperties.class)`. YAML: `app.public-base-url`, `app.max-page-size`, `app.inventory-timeout: 2s`.
- Kebab-case YAML (`max-page-size`) binds to camelCase (`maxPageSize`); renaming a component renames the external key. `@Validated` fails startup on missing or invalid config.
- `@Configuration(proxyBeanMethods = false)` only for `@Bean` factories and third-party wiring. Example: `@Bean Clock clock() { return Clock.systemUTC(); }`; inject `Clock` instead of calling `Instant.now()` in services.

## application.yml - web, JPA, Flyway, Actuator, logging
```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/orders}
    username: ${DB_USER:orders}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 10        # size to DB capacity, not to virtual threads
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate           # never update or create in production
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true
        query:
          fail_on_pagination_over_collection_fetch: true
  threads:
    virtual:
      enabled: false               # set true only on Java 21+
server:
  shutdown: graceful  # port defaults to 8080
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
logging:
  structured:
    format:
      console: ecs                 # Boot 3.4+ and 4: ecs, logstash, gelf
```

- `spring.threads.virtual.enabled=true` (Boot 3.2+, Java 21+): Tomcat serves requests on virtual threads. It does not remove the need for a bounded DB pool and WebFlux ignores it.
- `server.shutdown=graceful` stops accepting requests and waits up to `spring.lifecycle.timeout-per-shutdown-phase` (default 30s) for in-flight work. Flyway reads `classpath:db/migration` by default.
- Actuator: only health, info, metrics, prometheus. `env`, `configprops`, `heapdump`, `threaddump` stay closed unless secured on a separate management port. No `show-sql=true` in production; use DEBUG on `org.hibernate.SQL` locally.
- `logging.structured.format.console` switches the console to JSON; a profile override cannot remove base keys, so set `logging.structured.format.console: ""` in a local profile for human-readable logs (or keep structured logging only in the production profile).

## Profiles
```yaml
# application-local.yml, activated with SPRING_PROFILES_ACTIVE=local
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders
logging:
  structured.format.console: ""    # back to the plain pattern
  level:
    org.hibernate.SQL: DEBUG
```

Common config in `application.yml`; per-environment overrides in `application-<profile>.yml`; no production secrets in either. Activate with `SPRING_PROFILES_ACTIVE` or `--spring.profiles.active`.

## Request validation
```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;
import java.util.List;

public record CreateOrderRequest(
        @NotBlank @Size(max = 64) String customerId,
        @NotEmpty @Valid List<Line> lines) {
    public record Line(@NotBlank String sku, @Positive int quantity) { }
}
```

- Annotate record components; nested records and collections need `@Valid`. In the controller: `@Valid @RequestBody CreateOrderRequest request`; without `@Valid` nothing is checked. Failure raises `MethodArgumentNotValidException` -> 400 `ProblemDetail` from the advice. Messages are user-facing: no internal details or raw input echo.

## Exception handling with RFC 9457 ProblemDetail
```java
import java.util.List;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

@RestControllerAdvice
class ApiExceptionHandler extends ResponseEntityExceptionHandler {
    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail handleNotFound(OrderNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setTitle("Order not found");
        problem.setProperty("code", "order_not_found");
        return problem;
    }

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        List<String> errors = ex.getBindingResult().getFieldErrors().stream()
                .map(error -> error.getField() + ": " + error.getDefaultMessage())
                .toList();
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        problem.setProperty("errors", errors);
        return handleExceptionInternal(ex, problem, headers, status, request);
    }

    @Override
    protected ResponseEntity<Object> handleExceptionInternal(
            Exception ex, Object body, HttpHeaders headers, HttpStatusCode statusCode, WebRequest request) {
        if (statusCode.is5xxServerError()) {
            log.error("Request failed with status {}", statusCode.value(), ex);
        }
        return super.handleExceptionInternal(ex, body, headers, statusCode, request);
    }
}
```

- Domain exceptions extend `RuntimeException`, carry a public-safe message, map to one status. `ProblemDetail.forStatusAndDetail` sets `status`, `title`, `detail` (`type` defaults to `about:blank`); add stable machine fields with `setProperty`.
- No stack traces, SQL state or exception class names in the body. Extending `ResponseEntityExceptionHandler` keeps Spring MVC statuses for 404/405/415, `ErrorResponseException`/`ResponseStatusException` and validation 400; `handleExceptionInternal` logs 5xx once and never turns MVC exceptions into 500. Map `OptimisticLockingFailureException` to 409 (`jpa.md`).

## Verification
```bash
./mvnw -q verify                 # or: ./gradlew build
./mvnw -q dependency:tree -Dincludes=org.springframework.boot
```

Startup logs: resolved profile, no `open-in-view` warning, Flyway migrating before Hibernate validates, Tomcat started. `curl -i localhost:8080/actuator/health` returns 200; `curl -i localhost:8080/api/v1/orders/1` returns 404 with `Content-Type: application/problem+json`.

## Common mistakes
| Mistake | Fix |
|---|---|
| `ddl-auto: update` in production | Flyway/Liquibase migration; `validate` everywhere persistent |
| Boot 4 app with `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| `spring.threads.virtual.enabled=true` on Java 17 | remove, or move to Java 21 |

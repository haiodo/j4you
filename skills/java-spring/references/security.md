# Spring Security - Boot 3 (Security 6.5) and Boot 4 (Security 7)
Packages stay `org.springframework.security.*` in both lines. Differences that break builds:

| Concern | Boot 3.5 / Security 6.5 | Boot 4.0 / Security 7 |
|---|---|---|
| Main starter | `spring-boot-starter-security` | same |
| JWT resource server | `spring-boot-starter-oauth2-resource-server` | same |
| OAuth2 login / client | `spring-boot-starter-oauth2-client` | same |
| Security tests | `org.springframework.security:spring-security-test` (test scope) | `spring-boot-starter-security-test` (test scope) |
| DSL | Lambda DSL preferred; non-lambda deprecated | Lambda DSL only; `WebSecurityConfigurerAdapter` and non-lambda `http.csrf().disable()` are gone |
| `DaoAuthenticationProvider` | No-arg constructor deprecated | Only `new DaoAuthenticationProvider(userDetailsService)`; then `setPasswordEncoder(...)` |
| Test imports | `@WebMvcTest` from `org.springframework.boot.test.autoconfigure.web.servlet`; `@SpringBootTest` + MockMvc needs `@AutoConfigureMockMvc` from the same package | `@WebMvcTest` from `org.springframework.boot.webmvc.test.autoconfigure`; `@SpringBootTest` + MockMvc needs `@AutoConfigureMockMvc` from the same package |

## Stateless JWT API - resource server (default choice)
The application validates bearer tokens issued by an identity provider. Spring's resource server handles parsing, signature, expiry and the 401 challenge. Never hand-roll this with a custom filter and a JWT library when the token is a standard JWT.

```java
import java.util.List;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.web.SecurityFilterChain;
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
        http
                .csrf(csrf -> csrf.disable())
                .cors(Customizer.withDefaults())
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health", "/actuator/info").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
                        .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthenticationConverter())));
        return http.build();
    }
    @Bean
    JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            List<String> roles = jwt.getClaimAsStringList("roles");
            if (roles == null) {
                return List.of();
            }
            return roles.stream()
                    .map(role -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + role))
                    .toList();
        });
        return converter;
    }
}
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/shop
          audiences: orders-api
```

- `issuer-uri` discovers the JWK set from `/.well-known/openid-configuration` lazily: Boot returns a `SupplierJwtDecoder` and startup succeeds even when the identity provider is unreachable. Discovery runs on the first `decode()`, so that first authenticated request fails with `JwtDecoderInitializationException` until the IdP is reachable; use `jwk-set-uri` when discovery is unavailable. To catch a broken IdP before traffic, call `jwtDecoder.decode(...)` in a warmup or expose it through a health indicator.
- `hasRole("ADMIN")` checks authority `ROLE_ADMIN`. `hasAuthority("SCOPE_read")` checks the default `scope`/`scp` conversion. Tokens whose roles sit in a nested claim (Keycloak `realm_access.roles`) need a custom `Converter<Jwt, Collection<GrantedAuthority>>` reading that claim.
- Set `spring.security.oauth2.resourceserver.jwt.audiences` (YAML above) when tokens for other APIs share the issuer. For a hand-built `NimbusJwtDecoder`, call `setJwtValidator(new DelegatingOAuth2TokenValidator<>(JwtValidators.createDefaultWithIssuer(issuer), new JwtAudienceValidator("orders-api")))`; the decoder has no `.audiences(...)` method.
- `csrf(csrf -> csrf.disable())` is correct only because this chain is stateless and tokens travel in the `Authorization` header. If the same app also uses sessions or cookies, keep CSRF on for those paths (see below) or use separate security filter chains with `securityMatcher("/api/**")` and a session chain for the rest.
- `cors(Customizer.withDefaults())` picks up the `CorsConfigurationSource` bean below. Without that bean, browser calls fail preflight.

## Symmetric key JWT (HS256) without an identity provider
Prefer asymmetric tokens from an IdP. For a legacy shared secret keep the resource server and declare a `JwtDecoder` bean instead of writing a filter: `SecretKey key = new SecretKeySpec(Base64.getDecoder().decode(secret), "HmacSHA256"); return NimbusJwtDecoder.withSecretKey(key).build();`.

- The secret comes from the environment (`APP_JWT_SECRET`), at least 256 bits for HS256, never from committed YAML. Rotate with a key id (`kid`) and a JWK set when tokens outlive a deploy.
- `NimbusJwtDecoder.withSecretKey` validates signature and expiry. Add issuer/audience validators when the issuer is shared.
- Any user-defined `JwtDecoder` bean replaces the auto-configured one: `JwtDecoderConfiguration` backs off via `@ConditionalOnMissingBean(JwtDecoder.class)` even when `issuer-uri`/`jwk-set-uri` are set.

## Login with username and password (session or SPA)
```java
@Bean
PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
@Bean
DaoAuthenticationProvider authenticationProvider(UserDetailsService users, PasswordEncoder passwordEncoder) {
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider(users);
    provider.setPasswordEncoder(passwordEncoder);
    return provider;
}
```

- `PasswordEncoderFactories.createDelegatingPasswordEncoder()` stores `{bcrypt}$2a$...` and verifies any configured algorithm. For new hashes use `BCryptPasswordEncoder` (default strength 10) or `Argon2PasswordEncoder` when the platform supports it. NEVER MD5, SHA-1/SHA-256, plain text or `NoOpPasswordEncoder`.
- Migrating existing hashes: implement `UserDetailsPasswordService`; Spring re-hashes on successful login when the stored value uses an older encoder.
- `UserDetailsService` loads by username; return `org.springframework.security.core.userdetails.User.withUsername(...)` or your own `UserDetails`. Throw `UsernameNotFoundException` for unknown users. Do not reveal whether the username or the password was wrong.

Session login for a server-rendered app (CSRF stays enabled):

```java
http
        .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login", "/css/**").permitAll()
                .anyRequest().authenticated())
        .formLogin(form -> form.loginPage("/login").permitAll())
        .logout(logout -> logout.logoutSuccessUrl("/"));
```

SPA with cookies: keep CSRF on, use a readable cookie, and accept the raw token.

Boot 3 (Security 6.x):
```java
http.csrf(csrf -> csrf
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler()));
```
Boot 4 (Security 7):
```java
http.csrf(csrf -> csrf
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
        .spa());
```

- The SPA reads `XSRF-TOKEN` and sends it back as `X-XSRF-TOKEN`. With `HttpSessionCsrfTokenRepository` (default) JavaScript cannot read the token, so the SPA fails with 403.
- Security 6/7 default XOR handler rejects the raw cookie value in `X-XSRF-TOKEN`, and a deferred token is not written until accessed. Boot 4 `.spa()` accepts a header token as-is. Materialize the token on a safe GET with a permitted endpoint:
```java
@GetMapping("/csrf")
Map<String, String> csrf(CsrfToken token) {
    return Map.of("token", token.getToken(), "header", token.getHeaderName());
}
```
- Test a CSRF-enabled POST with the post-processor:
```java
mockMvc.perform(post("/api/orders")
                .with(csrf())
                .contentType(MediaType.APPLICATION_JSON)
                .content("{}"))
        .andExpect(status().isCreated());
```
- Do not disable CSRF for cookie-authenticated endpoints; an attacker's page can trigger state-changing requests with the victim's cookie.

## CORS
```java
import java.time.Duration;
import java.util.List;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
@ConfigurationProperties("app.cors")
record CorsProperties(List<String> allowedOrigins) {
}
@Configuration(proxyBeanMethods = false)
class CorsConfig {
    @Bean
    CorsConfigurationSource corsConfigurationSource(CorsProperties properties) {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(properties.allowedOrigins());
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setMaxAge(Duration.ofMinutes(10));
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

- `allowed-origins` is an explicit list from config. `*` is allowed only without credentials; `allowCredentials(true)` combined with `*` is rejected at runtime.
- `Authorization` must be in allowed headers for bearer-token SPAs. Add custom headers only when needed.

## Method security
On a service bean (bodies illustrative): `@EnableMethodSecurity` enables the annotations, SpEL sees method parameters and the `authentication` object.

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteAll() { }

@PreAuthorize("hasRole('ADMIN') or #customerId == authentication.name")
public OrderResponse orderFor(@P("customerId") String customerId) { ... }

@PostAuthorize("returnObject.customerId() == authentication.name or hasRole('ADMIN')")
public OrderResponse load(Long id) { ... }
```

`@EnableMethodSecurity` turns on `@PreAuthorize`, `@PostAuthorize`, `@PreFilter`, `@PostFilter`; `@Secured` and JSR-250 `@RolesAllowed` need explicit enabling and are not the default style.
- Parameter names in SpEL (`#customerId`) work because Boot's build plugins compile with `-parameters`. Renaming a parameter changes the expression; annotate the parameter with `@P("customerId")` (`org.springframework.security.core.parameters.P`) to pin the name, not inside the expression.
- Prefer authorization on the service method that returns or mutates the resource, not only on the URL pattern. URL rules break when routes are added; object ownership (`customerId == authentication.name`) can only be checked with the data at hand.
- Current principal in controllers: `@AuthenticationPrincipal Jwt jwt` (resource server) or `@AuthenticationPrincipal UserDetails user` (session login). Avoid `SecurityContextHolder` in business logic; pass the identity you need as an argument.
- Never trust client-supplied user or role fields (`userId`, `isAdmin`) in request DTOs; take them from the principal.

## Custom filter (API keys, opaque tokens, legacy tokens)
Only when the token is not a JWT resource server case. Implement `OncePerRequestFilter`, do not annotate it with `@Component` (Boot would also register it as a plain servlet filter and it would run twice), and add it inside the chain.

```java
import jakarta.servlet.*;
import jakarta.servlet.http.*;
import java.io.IOException;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;

class ApiKeyAuthFilter extends OncePerRequestFilter {
    private final ApiKeyService apiKeys;
    ApiKeyAuthFilter(ApiKeyService apiKeys) { this.apiKeys = apiKeys; }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String apiKey = request.getHeader("X-API-Key");
        if (apiKey != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            apiKeys.authenticate(apiKey).ifPresent(SecurityContextHolder.getContext()::setAuthentication);
        }
        chain.doFilter(request, response);
    }
}
```

```java
http.addFilterBefore(new ApiKeyAuthFilter(apiKeys), UsernamePasswordAuthenticationFilter.class);
```

- Look up the API key by hash (store only a hash, compare in constant time), attach a principal with only the needed authorities, and return 401 from the entry point when unauthenticated.
- The filter sets the `SecurityContext` for this request only; `SecurityContextHolderFilter` clears it afterwards. Do not keep per-request state in fields.
- Never log the `Authorization`, `X-API-Key`, `Cookie` header or the raw token. Log the subject or a request id after authentication.

## Secrets, errors and test support
- Secrets live in environment variables or a secret manager: `APP_JWT_SECRET`, `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI`. Spring Boot relaxed binding maps environment variables to properties without extra code.
- Return 401 for missing or invalid credentials, 403 for an authenticated user without permission. The resource server does this; with method security the exception surfaces as `AccessDeniedException` and the chain maps it to 403.
- `spring-security-test` brings `@WithMockUser`, `@WithUserDetails`, `SecurityMockMvcRequestPostProcessors.jwt()` and `csrf()`; Boot 4 requires `spring-boot-starter-security-test`.

Test cases that must exist for a secured endpoint:

```java
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
@WebMvcTest(OrderController.class) // Boot 3: org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest
@Import(SecurityConfig.class)
class OrderControllerSecurityTest {
    @Autowired
    MockMvc mockMvc;
    @MockitoBean
    OrderService orders;
    @MockitoBean
    JwtDecoder jwtDecoder;
    @Test
    void anonymousGets401() throws Exception {
        mockMvc.perform(get("/api/v1/orders/1"))
                .andExpect(status().isUnauthorized());
    }
    @Test
    void jwtWithRoleGets200() throws Exception {
        mockMvc.perform(get("/api/v1/admin/orders/1")
                        .with(jwt()
                                .jwt(token -> token.subject("u-1").claim("roles", List.of("ADMIN")))
                                .authorities(new SimpleGrantedAuthority("ROLE_ADMIN"))))
                .andExpect(status().isOk());
    }
}
```

- `@WithMockUser(roles = "ADMIN")` (slice context) creates a `ROLE_ADMIN` user without touching the token decoder; use it for role-rule tests alongside the `jwt()` case.
- `jwt()` builds a `JwtAuthenticationToken`; `authorities(...)` overrides what the converter would produce. Use it to test claim-to-role rules against the real `JwtAuthenticationConverter` when the slice loads it.
- Boot 4: `@WebMvcTest` comes from `org.springframework.boot.webmvc.test.autoconfigure`; Boot 3: from `org.springframework.boot.test.autoconfigure.web.servlet`. With `@SpringBootTest` + MockMvc add `@AutoConfigureMockMvc` on both lines (`org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc` on Boot 3; `org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc` on Boot 4).
- For `@SpringBootTest` with a real resource server, provide `jwk-set-uri` pointing at a stub or `@MockitoBean JwtDecoder`; never call the real identity provider from tests.
- CSRF-enabled endpoint tests: add `.with(csrf())` to POST/PUT/DELETE, or `.with(csrf().asHeader())` for header-based tokens.

## Checklist for a security change
- [ ] `SecurityFilterChain` bean, lambda DSL, no `WebSecurityConfigurerAdapter`.
- [ ] Stateless API: `SessionCreationPolicy.STATELESS`, CSRF disabled only there; cookie/session paths keep CSRF.
- [ ] Endpoints authorized by explicit rules; `anyRequest().authenticated()` (or `denyAll()`) closes the rest.
- [ ] Resource server for JWT; custom filter only for non-JWT tokens, registered via `addFilterBefore`, not `@Component`.
- [ ] Roles mapped deliberately (`hasRole` needs `ROLE_`); object ownership checked with `@PreAuthorize`.
- [ ] CORS origin list from config (no `*` with credentials); passwords hashed with a delegating encoder; no secret in code or YAML; tokens never logged.
- [ ] Tests: unauthenticated 401, wrong role 403, right role or JWT 2xx.

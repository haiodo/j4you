---
name: java-architecture
description: Java 17+ architecture and design. Use for architecture, package structure (by-feature, by-layer), layering, hexagonal or clean architecture, DDD, SOLID, design patterns, API design, refactoring design, and code smells - reviews of package layout, dependency direction, and abstraction value.
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  baseline: "Java 17 (21/25 marked)"
  sources: "jeffallan/java-architect; decebals/architecture-review, solid-principles, clean-code, design-patterns, api-contract-review; emj/effective-modern-java"
---

# Java Architecture

Baseline: Java 17; 21/25 features are marked.

## Core stance

- Smallest design that fits a concrete force; no layer, interface, or pattern without a named reason.
- Follow existing conventions: packages, names, error style.
- Never rewrite working code for style; refactors are small, behavior-preserving, tested.
- Make common changes local; make dangerous changes fail at compile time.
- Report file:line, consequence, fix. No unsolicited redesign.
- KISS, YAGNI, DRY (real duplication only).

## 1. Read before you design

| Look at | Tells you |
|---|---|
| build modules (pom.xml, settings.gradle) | single app vs multi-module boundaries |
| module-info.java | JPMS in use; respect exports |
| top two package levels | package-by-layer, feature, or hexagonal |
| imports in domain packages | pure domain or JPA-coupled |
| maven.compiler.release, toolchain | language level; never exceed it |

State the detected style in one line; if mixed, follow the package you touch.

| Existing style | Signals | New code goes |
|---|---|---|
| Layered MVC | controller/, service/, repository/ | same layer packages |
| Feature packages | order/, customer/, billing/ | new feature = new package; public types only |
| Hexagonal | domain/, application/, adapter/ | use case in application, IO in adapter, port near domain |
| Modular monolith | Gradle modules or JPMS | narrow module API; no internals across modules |
| Small app (under 15 classes) | flat or simple layers | keep it flat |

## 2. Packages and boundaries

```
web/cli --> application --> domain <-- adapter/out (implements ports)
```

- Dependencies point inward. Domain MUST NOT import framework, persistence, HTTP, JSON, or logging types.
- Application orchestrates use cases and owns transactions; adapters implement ports; web, CLI, listeners parse input, call one use case, map response.
- Package-by-feature for new non-trivial apps; layer packages for small apps; do not mix both in one module.
- Package-private by default; public only across a package or module boundary.
- No cyclic package dependencies; break cycles by moving shared types down or inverting with a port.
- No util/ dumping ground; JPMS only if the project already uses it.
- Other features MUST NOT import a feature's internals; expose a public API.

## 3. Domain modeling (Java 17)

| Need | Use |
|---|---|
| Value with invariants (Email, OrderId, Money) | record + validation in compact constructor |
| Closed alternatives (Payment: Card, Transfer) | sealed interface + records; 17: abstract method; 21+: exhaustive switch |
| Fixed constants with behavior | enum with fields and methods; never ordinal(); EnumMap, EnumSet |
| Identity and mutable lifecycle | class, not record; separate from persistence entity |
| Boundary data, persistence row | record DTO for input; separate entity class; never leaves the adapter |

- Illegal states unrepresentable: validate in the constructor, fields final, no setters.
- Value objects beat primitives (`OrderId`, `Money`); mixed-up arguments stop compiling.
- Money: BigDecimal from String or valueOf, explicit RoundingMode, normalized scale; never double.
- Anemic is fine for DTOs and CRUD; move a calculation into the entity that owns the data.
- Domain errors: unchecked exception carrying the offending value, or sealed Result for failures the caller must branch on. One style per module.

Java 17 sealed type:

```java
import java.math.BigDecimal;

public sealed interface Payment {
    BigDecimal fee();

    record Card(BigDecimal amount) implements Payment {
        public Card {
            if (amount.signum() < 0) throw new IllegalArgumentException("negative amount: " + amount);
        }
        @Override public BigDecimal fee() { return amount.multiply(new BigDecimal("0.02")); }
    }
    record Transfer(BigDecimal amount) implements Payment {
        public Transfer {
            if (amount == null || amount.signum() < 0) throw new IllegalArgumentException("invalid amount: " + amount);
        }
        @Override public BigDecimal fee() { return BigDecimal.ZERO; }
    }
}
```

On 21+, use an exhaustive switch over sealed types, no default.

Value objects:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Currency;

public record Money(BigDecimal amount, Currency currency) {
    public Money {
        if (amount == null || currency == null) throw new IllegalArgumentException("amount and currency are required");
        int digits = currency.getDefaultFractionDigits();
        if (digits < 0) throw new IllegalArgumentException("unsupported currency: " + currency);
        amount = amount.setScale(digits, RoundingMode.UNNECESSARY);
    }
}
```

## 4. Ports, adapters, transactions

- Port = interface at an IO boundary (DB, payment, mail, queue, clock) or test seam, declared beside the caller; adapters implement it outside. No interface for a single-impl internal helper.
- Constructor injection only; no field injection, static lookups, or service locator. main() or config is the composition root.
- Transaction boundary = one use case method; repositories never open transactions, adapters never commit alone, domain has no IO.
- Map explicitly between layers (`OrderResponse.from(order)`); never leak entities into API or domain.

## 5. API design

| Rule | Detail |
|---|---|
| Parameters | 4 or fewer; more becomes a parameter record. No boolean flags |
| Null | Never return null collections or arrays. Optional only as a return type |
| Immutability | Records for DTOs and values; copy collections in the constructor |
| Validation | Fail fast at the boundary; name the offending field and value |
| Checked vs unchecked | Unchecked for bugs and domain violations; checked only when the caller must recover |
| Exceptions | What failed and with which value; attach cause; never swallow or printStackTrace |
| Leaks | No JPA entity, ResultSet, HttpServletRequest, or framework annotation in the API |
| Compatibility | Add, never change or remove. Rename: add new, deprecate old, migrate. Record component names are API |
| Names | Class = noun, method = verb, boolean = is/has/can; names say what the value holds |

## 6. SOLID pragmatically

| Principle | One-line rule | Over-applied when |
|---|---|---|
| SRP | one class, one reason to change | cohesive class split into one-method wrappers |
| OCP | add a variant without editing existing callers | interface plus factory for a set that changes yearly |
| LSP | every subtype honors the base contract | inheritance only to reuse code |
| ISP | callers depend only on methods they use | every interface split before a second caller exists |
| DIP | high-level code depends on abstractions it owns | every class gets an interface |

- Composition over inheritance; inherit only for a true is-a with an unchanged contract.
- Final by default; non-final only for designed extension or framework proxies (JPA, proxied beans). Sealed when alternatives are closed.
- SOLID is a diagnostic, not a target.

## 7. Patterns

| Force | Pattern | Do not use when |
|---|---|---|
| Many optional fields | builder | 4 or fewer fields; a record reads better |
| Named construction with rules | static factory | a constructor says enough |
| Swappable algorithm | strategy via lambda | two branches that will not grow |
| Behavior around an existing type | decorator | one fixed combination; a method is simpler |
| Foreign API behind your port | adapter | types already match |
| Many listeners for one event | observer / listener | one callee returns a value |
| Fixed skeleton, varying steps | template method | one step varies; pass a function |
| Stored or undoable request | command | a direct call is enough |
| Tree of leaf and group | composite | the tree is one level deep |
| Multi-step subsystem | facade | wrapping a single class |
| Lifecycle transitions | state via sealed types | a boolean or enum flag covers it |

Anti-patterns: static mutable singleton, service locator, god class, boolean parameter, primitive obsession, DTO per layer, inheritance for reuse, reflection magic.

## 8. Refactoring workflow

1. Characterization tests first if none exist: pin current behavior; keep them green.
2. One behavior-preserving step at a time; compile and test after each.
3. Extract only for real duplication or a unit too large to understand; no single-use helpers.
4. Move behavior into the domain when a service method mostly reads one entity.
5. Invert dependencies before crossing layers; add a port only at an IO or test seam.
6. Keep public APIs source-compatible unless asked: record component names, framework-bound parameter names, sealed variants are API.
7. List behavior changes separately; fix real bugs and name them. Do not reformat or modernize unrelated code.

## 9. Architecture review checklist

- [ ] Dependencies point inward; domain has no framework or IO imports.
- [ ] No package or module cycles; cross-feature access via public API only.
- [ ] Data mapped explicitly between layers; no entity or request object leaks.
- [ ] State ownership clear; no shared static mutable state.
- [ ] One error model with context and causes; transactions at the use case boundary.
- [ ] Test seams at IO boundaries; domain tested without container or database.
- [ ] Domain vocabulary in names; no util dumping ground or dead abstraction.
- [ ] Every pattern and interface has a named force.

## References

| File | Read when |
|---|---|
| references/solid.md | SOLID BAD/GOOD, clean code, naming, code smells |
| references/patterns.md | pattern selection, Java 17 examples, anti-patterns |

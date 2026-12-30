# SOLID and clean code

Java 17 examples. BAD blocks are bad design, not bad syntax: they compile. Apply a rule when a concrete force exists; do not turn principles into a checklist for adding abstractions.

## S - Single Responsibility

One class, one reason to change: one stakeholder or one axis of change. Several small methods are fine when they serve one responsibility.

```java
// BAD: validation, saving, email and audit change for different reasons
public class OrderService {
    public void placeOrder(String email, String item) {
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("invalid email: " + email);
        }
        System.out.println("saved " + item + " for " + email);
        System.out.println("emailed " + email);
        System.out.println("audited " + email);
    }
}
```

```java
// GOOD: the rule lives in the value object; each collaborator has one job
public record Order(String email, String item) {
    public Order {
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("invalid email: " + email);
        }
    }
}
interface OrderRepository { void save(Order order); }
public class OrderService {
    private final OrderRepository repository;
    public OrderService(OrderRepository repository) { this.repository = repository; }
    public Order save(String email, String item) {
        Order order = new Order(email, item);
        repository.save(order);
        return order;
    }
}
```

Review: name the class's job in one sentence without "and". Do different stakeholders change different methods? Do methods use almost none of the fields? Refactor: Extract Class, Move Method.

## O - Open/Closed

Open for extension, closed for modification: a new variant must not edit callers that dispatch on it. Editing a registry or composition root once is normal.

```java
// BAD: every new discount type edits this method and every similar switch
import java.math.BigDecimal;
public class DiscountPolicy {
    public BigDecimal discountFor(String type, BigDecimal total) {
        if (type.equals("PERCENTAGE")) return total.multiply(new BigDecimal("0.10"));
        if (type.equals("FIXED")) return new BigDecimal("5.00").min(total);
        return BigDecimal.ZERO;
    }
}
```

```java
// GOOD: a new discount is a new implementation; callers depend on the type only
import java.math.BigDecimal;
public interface Discount {
    BigDecimal amountOff(BigDecimal total);
    record Percentage(BigDecimal rate) implements Discount {
        @Override public BigDecimal amountOff(BigDecimal total) { return total.multiply(rate); }
    }
    record Fixed(BigDecimal amount) implements Discount {
        @Override public BigDecimal amountOff(BigDecimal total) { return amount.min(total); }
    }
}
```

Review: which new variant forces edits in several classes? Is the set closed? Then sealed types plus exhaustive switch beat an open interface. Is a second implementation real or hypothetical? Refactor: Replace Conditional with Polymorphism, Strategy.

## L - Liskov Substitution

A subtype must honor the base contract: no stronger preconditions, no weaker postconditions, no unexpected exceptions.

```java
// BAD: the subtype throws where the base contract promised a working withdraw
import java.math.BigDecimal;
public class Account {
    public void withdraw(BigDecimal amount) {
        if (amount.signum() <= 0) throw new IllegalArgumentException("amount must be positive: " + amount);
    }
}
final class FixedDepositAccount extends Account {
    @Override public void withdraw(BigDecimal amount) { throw new UnsupportedOperationException("withdraw not allowed"); }
}
```

```java
// GOOD: capabilities are separate types; callers ask for what they need
import java.math.BigDecimal;
public interface Depositable { void deposit(BigDecimal amount); }
public interface Withdrawable { void withdraw(BigDecimal amount); }
final class CurrentAccount implements Depositable, Withdrawable {
    private BigDecimal balance = BigDecimal.ZERO;
    @Override public void deposit(BigDecimal amount) { balance = balance.add(amount); }
    @Override public void withdraw(BigDecimal amount) { balance = balance.subtract(amount); }
}
final class FixedDeposit implements Depositable {
    private BigDecimal balance = BigDecimal.ZERO;
    @Override public void deposit(BigDecimal amount) { balance = balance.add(amount); }
}
```

Review: would a test written against the base type fail for this subtype? Does the subtype throw for a method the base declares as supported? Is there an instanceof check before calling a base method? Refactor: Replace Inheritance with Composition, split interfaces.

## I - Interface Segregation

Clients must not depend on methods they do not use. Split when clients use disjoint subsets, not for every theoretical role.

```java
// BAD: Robot is forced to implement methods it cannot support
public interface Worker { void work(); void eat(); void sleep(); }
public class Robot implements Worker {
    @Override public void work() {}
    @Override public void eat() { throw new UnsupportedOperationException(); }
    @Override public void sleep() { throw new UnsupportedOperationException(); }
}
```

```java
// GOOD: role interfaces; each class implements only what it supports
public interface Workable { void work(); }
public interface Feedable { void eat(); void sleep(); }
public final class Robot implements Workable {
    @Override public void work() {}
}
```

Review: does any implementation throw UnsupportedOperationException or leave a method empty? Do callers use different halves? Is a test fake forced to stub unused methods? Refactor: Split Interface. A wide repository interface is fine when one client uses all of it.

## D - Dependency Inversion

High-level policy depends on abstractions it owns; low-level details implement them. The abstraction belongs to the caller, not the library.

```java
// BAD: policy constructs its own database adapter; untestable without MySQL
public class OrderService {
    private final MySqlOrderRepository repository = new MySqlOrderRepository();
    public void placeOrder(String id) { repository.save(id); }
}
final class MySqlOrderRepository {
    void save(String id) {}
}
```

```java
// GOOD: service owns the port; the adapter in an outer package implements it
public class OrderService {
    private final OrderRepository repository;
    public OrderService(OrderRepository repository) { this.repository = repository; }
    public void placeOrder(String id) { repository.save(id); }
}
interface OrderRepository { void save(String id); }
```

Review: does business logic call new on a client, gateway, or repository? Does the interface live beside its caller instead of in the adapter package? Can the use case run with an in-memory adapter and no container? Refactor: Extract Interface at the IO boundary, Constructor Injection.

## DRY, KISS, YAGNI

| Rule | Apply | Stop |
|---|---|---|
| DRY | one owner per business rule | code looks alike but changes for different reasons |
| KISS | guard clauses, standard library, plain code | Optional chains or patterns for a null check |
| YAGNI | build for current callers only | a second implementation or real seam exists now |

```java
// GOOD (DRY): one owner for the rule
public record Email(String value) {
    public Email {
        if (value == null || !value.contains("@")) {
            throw new IllegalArgumentException("invalid email: " + value);
        }
    }
}
```

```java
public class TextChecks {
    // BAD: Optional as a null check
    public static boolean isBlankViaOptional(String value) {
        return java.util.Optional.ofNullable(value).map(String::isBlank).orElse(true);
    }
    // GOOD: direct
    public static boolean isBlank(String value) {
        return value == null || value.isBlank();
    }
}
```

YAGNI in one rule: an interface, factory, or generic base class with one implementation and no test seam is speculation. A concrete final class can gain an interface when the second force appears.

## Naming

| Element | Convention | Example |
|---|---|---|
| Class, record, interface | PascalCase noun; no Manager, Helper, Util, Data | OrderService, PaymentGateway |
| Method | camelCase verb phrase | applyDiscount, findByEmail |
| Boolean | is, has, can, should prefix | isPaid, hasPermission |
| Constant | UPPER_SNAKE_CASE | MAX_RETRY_COUNT |
| Package | lowercase domain noun | com.example.billing |
| Variable, lambda parameter | says what it holds | order -> order.isPaid() |

- No single letters except loop indexes, caught exceptions, type parameters, and domain coordinates (x, y) where the domain names them that way. No placeholders: tmp, res, data, list, obj, val.
- One term per concept across the codebase; do not rotate order, booking, purchase for the same thing.
- Booleans never named flag, status, check. Methods never process, handle, doIt without an object.

## Method design

- One screen or less; one level of abstraction per method.
- 4 parameters or fewer; more becomes a record parameter. No boolean flag parameters.
- Guard clauses first, main path unindented; nesting depth 3 or less.
- No magic numbers or strings. Return empty collections, never null. Fail fast on invalid arguments.
- Command-query separation: change state or answer a question, not both.


## Comments

- Comment why, never what. If code needs a what-comment, rename or extract.
- One or two lines; longer means the code needs reshaping.
- No commented-out code, banners, or tool tags. No TODO without a ticket or owner.
- Never delete an existing comment about unchanged code; never align other people's style to yours.

## Code smells

| Smell | Sign | Fix |
|---|---|---|
| Long method | over ~40 lines or several abstraction levels | Extract Method |
| God class | many fields, unrelated methods, Manager in name | Extract Class, Move Method |
| Feature envy | method mostly calls another object's getters | Move Method |
| Primitive obsession | bare String or double for Email, Money, Id | value object record |
| Flag argument | boolean switches behavior inside | two methods |
| Shotgun surgery | one change touches many classes | move related logic together |
| Divergent change | one class changes for unrelated reasons | split by reason to change |
| Dead code | unused classes, methods, parameters | delete; git keeps history |
| Speculative generality | abstraction with one user | inline until a real second use |

## Clean code checklist

- [ ] Names say what the value is; no placeholders or synonyms.
- [ ] Methods are short, flat, and have 4 or fewer parameters.
- [ ] Every rule has exactly one owner.
- [ ] No magic numbers, dead code, or commented-out blocks.
- [ ] Comments explain why only.
- [ ] No abstraction without a current user or named force.

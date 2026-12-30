# Design patterns in Java 17

Patterns name recurring forces, they are not goals. Write the plain version first; introduce a pattern when the listed force exists. All examples compile on Java 17 and use records, sealed types, enums, and lambdas where they fit.

## Selection guide

| Pattern | Use when | Do not use when |
|---|---|---|
| Static factory | construction has a meaningful name or rule | a public constructor already reads clearly |
| Builder | many optional fields, or construction in steps | 4 or fewer fields; a record constructor is clearer |
| Factory method | callers know a key and must get the right subtype | one concrete type; just call new |
| Dependency injection | collaborators do IO or vary in tests | a pure value or utility with no collaborators |
| Adapter | a foreign API must satisfy your port | the interfaces already match |
| Decorator | behavior is composed from independent wrappers | one fixed combination; a private method is simpler |
| Facade | callers repeat the same multi-step orchestration | wrapping a single class |
| Composite | leaf and container are treated uniformly, depth varies | the structure is a flat list |
| Strategy | an algorithm is selected at runtime or by config | two fixed branches that will not grow |
| Observer / listener | one event has several independent reactions | one callee whose result the caller needs |
| Template method | fixed skeleton, steps vary by subclass | one step varies; pass a function |
| Command | requests must be stored, queued, undone, or logged | a direct method call is enough |
| State | behavior and transitions depend on lifecycle state | a boolean or enum flag expresses it fully |

## Creational

### Static factory

```java
import java.time.Duration;

// Named construction centralizes defaults and rules.
public record RetryPolicy(int maxAttempts, Duration backoff) {
    public RetryPolicy {
        if (maxAttempts < 1) throw new IllegalArgumentException("maxAttempts must be at least 1");
    }
    public static RetryPolicy exponential(int maxAttempts) {
        return new RetryPolicy(maxAttempts, Duration.ofMillis(200));
    }
}
```

### Builder

```java
// Only when optional fields outnumber required ones and defaults matter.
public record Customer(String name, String email, String phone) {
    public static Builder builder(String name, String email) { return new Builder(name, email); }
    public static final class Builder {
        private final String name;
        private final String email;
        private String phone = "";
        private Builder(String name, String email) { this.name = name; this.email = email; }
        public Builder phone(String phone) { this.phone = phone; return this; }
        public Customer build() { return new Customer(name, email, phone); }
    }
}
```

Put validation in Customer's compact constructor, not only in build(), so every construction path is covered. Do not generate getters, toBuilder, or copy methods nobody calls.

### Factory method

```java
// Creation by discriminant lives in one place; callers never switch on strings.
public sealed interface Notification {
    void send(String message);
    static Notification forChannel(String channel) {
        return switch (channel) {
            case "email" -> new Email();
            case "sms" -> new Sms();
            default -> throw new IllegalArgumentException("unknown channel: " + channel);
        };
    }
    record Email() implements Notification {
        @Override public void send(String message) { System.out.println("email: " + message); }
    }
    record Sms() implements Notification {
        @Override public void send(String message) { System.out.println("sms: " + message); }
    }
}
```

A hand-written switch fits 2 to 5 subtypes. Use a Map of factories only when subtypes are discovered at runtime or come from plugins.

### Dependency injection

```java
// Collaborators arrive through the constructor; the composition root wires them.
public record PlaceOrder(OrderRepository orders, PaymentGateway payments) {
    public void execute(Order order) {
        payments.charge(order.total());
        orders.save(order);
    }
}
interface OrderRepository { void save(Order order); }
interface PaymentGateway { void charge(java.math.BigDecimal amount); }
record Order(String id, java.math.BigDecimal total) {}
```

No field injection, no static getInstance, no registry lookup inside the class. A framework container is optional; main() or a configuration class is a valid root.

## Structural

### Adapter

```java
// The adapter maps the vendor API to the port the domain owns.
public interface SmsSender { void send(String phone, String text); }
final class TwilioClient { void post(String to, String body, String from) {} }
public record TwilioSmsAdapter(TwilioClient client, String fromNumber) implements SmsSender {
    @Override public void send(String phone, String text) {
        client.post("+" + phone, text, fromNumber);
    }
}
```

Keep adapters thin: translate types, names, and errors. No business rules in an adapter.

### Decorator

```java
// Wrappers compose at construction; adding one adds no subclass combinations.
public interface Text { String render(); }
public record Plain(String value) implements Text {
    @Override public String render() { return value; }
}
public record Uppercase(Text inner) implements Text {
    @Override public String render() { return inner.render().toUpperCase(); }
}
public record Quoted(Text inner) implements Text {
    @Override public String render() { return "\"" + inner.render() + "\""; }
}
// Usage: new Quoted(new Uppercase(new Plain("hello"))).render()
```

Keep chains short (2 to 3 wrappers). If wrapper order matters, fix it in one factory method with a named sequence.

### Facade

```java
// One entry point fixes the call order across three subsystems.
public record OrderFacade(Inventory inventory, Billing billing, Shipping shipping) {
    public void placeOrder(String orderId) {
        inventory.reserve(orderId);
        billing.charge(orderId);
        shipping.schedule(orderId);
    }
}
interface Inventory { void reserve(String orderId); }
interface Billing { void charge(String orderId); }
interface Shipping { void schedule(String orderId); }
```

If the facade starts branching per client, it is several facades or a god class.

### Composite

```java
// Leaf and container share one type; a directory sums its children.
public sealed interface FileSystemItem {
    long sizeBytes();
    record File(long bytes) implements FileSystemItem {
        @Override public long sizeBytes() { return bytes; }
    }
    record Directory(java.util.List<FileSystemItem> children) implements FileSystemItem {
        public Directory { children = java.util.List.copyOf(children); }
        @Override public long sizeBytes() {
            return children.stream().mapToLong(FileSystemItem::sizeBytes).sum();
        }
    }
}
```

Use for genuine trees: menus, expression trees, file systems, org charts.

## Behavioral

### Strategy

```java
import java.math.BigDecimal;

// The algorithm is a value the caller supplies; no type switch inside Pricing.
public class Pricing {
    @FunctionalInterface
    public interface Discount { BigDecimal apply(BigDecimal total); }
    private final Discount discount;
    public Pricing(Discount discount) { this.discount = discount; }
    public BigDecimal afterDiscount(BigDecimal total) { return discount.apply(total); }
}
// Usage: new Pricing(total -> total.multiply(new BigDecimal("0.90")))
```

A lambda or method reference is enough for stateless algorithms. Use a class only when the algorithm has state or several methods.

### Observer / listener

```java
import java.util.List;

// The publisher holds a typed listener list; reactions stay outside the use case.
public record Orders(List<Listener> listeners) {
    public Orders { listeners = List.copyOf(listeners); }
    public record Placed(String orderId) {}
    @FunctionalInterface
    public interface Listener { void onOrderPlaced(Placed event); }
    public void place(String orderId) {
        Placed event = new Placed(orderId);
        listeners.forEach(listener -> listener.onOrderPlaced(event));
    }
}
```

Keep listeners synchronous and cheap in the request path. If a reaction failing should roll back or retry the call, make it an explicit use-case step or an outbox event. Do not add addListener or removeListener unless something removes listeners.

### Template method

```java
import java.util.List;

// The final method fixes the order of steps; subclasses supply the varying ones.
public abstract class ImportJob {
    public final void run() {
        open();
        try {
            for (String record : read()) write(record);
        } finally {
            close();
        }
    }
    protected abstract void open();
    protected abstract List<String> read();
    protected abstract void write(String record);
    protected abstract void close();
}
```

If one step varies, pass a function instead of creating a subclass hierarchy. Keep hooks to 3 or 4; more means the hierarchy hides a strategy.

### Command

```java
import java.util.ArrayDeque;
import java.util.Deque;

// Each executed action is stored as an object, so undo is a stack of commands.
public class Editor {
    private final StringBuilder text = new StringBuilder();
    private final Deque<Runnable> undoStack = new ArrayDeque<>();
    public void type(String addition) {
        text.append(addition);
        undoStack.push(() -> text.delete(text.length() - addition.length(), text.length()));
    }
    public void undo() {
        if (!undoStack.isEmpty()) undoStack.pop().run();
    }
    public String text() { return text.toString(); }
}
```

A stored request with one method is a command; Runnable or a named one-method interface is enough. Add a Command interface with several implementations only when requests carry different data or need more than execute and undo.

### State

```java
// Each state is a type; transitions are explicit and compile-time checked.
public sealed interface DoorState {
    DoorState open();
    DoorState close();
    record Closed() implements DoorState {
        @Override public DoorState open() { return new Open(); }
        @Override public DoorState close() { return this; }
    }
    record Open() implements DoorState {
        @Override public DoorState open() { return this; }
        @Override public DoorState close() { return new Closed(); }
    }
}
```

A single enum with one switch is simpler when there is no per-state data or transition logic. On 21+, consume the sealed state with an exhaustive switch.

## Anti-patterns

| Anti-pattern | Symptom | Fix |
|---|---|---|
| Static mutable singleton | global state, hidden dependencies, test order coupling | constructor injection, one instance in the root |
| Service locator | classes call a registry to find collaborators | pass dependencies explicitly |
| God class | many fields, unrelated methods, Manager suffix | extract collaborators by reason to change |
| Boolean parameter | flag switches behavior inside a method | two named methods or a parameter object |
| Primitive obsession | String email, double money, long id everywhere | value object records |
| DTO sprawl | Request, Command, ServiceDto, Response for one trivial shape | one record per real boundary |
| Inheritance for reuse | subclass borrows methods, overrides to disable behavior | composition or a shared function |
| Reflection magic | class names in config, annotation scanning in domain logic | explicit wiring and typed factories |
| Pattern theater | factory for one type, strategy for two fixed branches, interface for one impl | plain code until a second force appears |

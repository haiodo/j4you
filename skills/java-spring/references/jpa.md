# Spring Data JPA and Hibernate
Context: Boot 3.5.x ships Jakarta Persistence 3.1 and Hibernate ORM 6.6 (Jakarta EE 9/10); Boot 4.0.x ships Jakarta Persistence 3.2 (Jakarta EE 11) and Hibernate ORM 7.1 in 4.0.0, 7.2 from 4.0.1 (4.0.2 ships 7.2.1.Final). Annotations and Spring Data API below are the same in both lines; starters and test imports are in `SKILL.md` and `testing.md`.

## Entity design
- Class, not record, not `final`; `protected` no-arg constructor (Hibernate proxies it); private fields, state changed through methods.
- NEVER Lombok `@Data`, `@ToString`, `@EqualsAndHashCode` or `@Builder` on an entity: generated methods walk lazy associations (loads, recursion, `LazyInitializationException`).
- `equals`/`hashCode`: business key, or `id` with constant `hashCode`; never a generated id before persist, never a lazy association.
- `toString`: scalar fields and `id` only. Collections initialized (`new ArrayList<>()`); `cascade = ALL, orphanRemoval = true` only for true composition with helper methods on both sides; NEVER cascade on `@ManyToOne`/`@OneToOne`.
- `@Enumerated(EnumType.STRING)` plus a length, never ordinal. `@Version` on every entity that concurrent requests can update.
- `@ManyToOne`/`@OneToOne` default to `EAGER`: always write `fetch = FetchType.LAZY`.

```java
import jakarta.persistence.*;
import java.util.ArrayList;
import java.util.List;

enum OrderStatus { NEW, PAID, SHIPPED }

@Entity
@Table(name = "orders", indexes = @Index(name = "idx_orders_customer", columnList = "customer_id"))
class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_seq")
    @SequenceGenerator(name = "order_seq", sequenceName = "orders_seq", allocationSize = 50)
    private Long id;
    @Column(name = "customer_id", nullable = false, updatable = false)
    private String customerId;
    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private OrderStatus status = OrderStatus.NEW;
    @Version
    private long version;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderLine> lines = new ArrayList<>(); // OrderLine entity omitted

    protected Order() { }
    Order(String customerId) { this.customerId = customerId; }
    void changeCustomer(String customerId) { this.customerId = customerId; }
    void addLine(OrderLine line) { lines.add(line); line.attachTo(this); }
    // toString(): id and status only; never lazy associations
}
```

## ID generation
- Default: `GenerationType.SEQUENCE` with `allocationSize = 50` and a DB sequence that has `increment by 50`. One sequence call per 50 rows; JDBC batching works.
- `GenerationType.IDENTITY` (MySQL, legacy auto_increment): one round trip per insert, batching disabled.
- `GenerationType.UUID`: app-generated, safe to expose, larger keys and more index fragmentation. Assigned ids only for natural keys.
`allocationSize` must equal the DB sequence increment; otherwise two instances allocate overlapping ids. Create the sequence in the migration.

## Fetching and N+1
N+1: one query loads N parents, then one query per parent when code touches a lazy association.

BAD: `List<Order> orders = orderRepository.findByStatus(NEW); for (Order o : orders) { count += o.getLines().size(); }` runs 1 query for orders plus N queries for lines.

| Fix | Use when | Notes |
|---|---|---|
| `JOIN FETCH` | One collection or to-one per query, not paginated | `distinct` for collections |
| `@EntityGraph(attributePaths = ...)` | Declarative fetch on a repository method | Same SQL as fetch join |
| `hibernate.default_batch_fetch_size: 25` | Collections/to-one reached in a loop, or pages | One `IN` query per 25 parents; the best default |
| `@BatchSize(size = 25)` | Per-association override | Hibernate-specific |
| DTO or interface projection | Read-only endpoints | Fastest; no managed entities, no lazy traps |
| `EAGER` | Never as a fix | Silent joins everywhere |

```java
import java.util.List;
import java.util.Optional;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = "lines")
    Optional<Order> findWithLinesById(Long id);
    @Query("select distinct o from Order o join fetch o.lines where o.customerId = :customerId")
    List<Order> findWithLinesByCustomerId(@Param("customerId") String customerId);
    List<Order> findByStatus(OrderStatus status);
}
```

- `findWithLinesById`: `WithLines` is free text, the derived predicate is `id`; `@EntityGraph` adds the fetch.
- Two collections in one `JOIN FETCH` raise `MultipleBagFetchException`: fetch one, batch-fetch the other, or use `Set`.
- Detect N+1 in a test: `hibernate.generate_statistics=true` and assert `SessionFactory.getStatistics().getPrepareStatementCount()`, or count SQL with a `StatementInspector`. Do not rely on eyeballing logs.
- Batch fetching only helps while entities are managed (inside the transaction).

## Pagination
- Page in the database. Accept `Pageable`, return `Page<T>` or `Slice<T>`. Cap page size (`spring.data.web.pageable.max-page-size`).
- NEVER collection `JOIN FETCH` or a collection `@EntityGraph` with `Pageable`: Hibernate cannot limit it in SQL and paginates in memory (`HHH90003004`). Set `hibernate.query.fail_on_pagination_over_collection_fetch=true` so it fails in tests.
- Pattern 1: page the parents (`Page<Order> findByStatus(OrderStatus status, Pageable pageable)`); `default_batch_fetch_size` loads each page's children in one extra query, with `@Transactional(readOnly = true)` on the service method.




- Pattern 2: page ids first (`select o.id ...` returning `Page<Long>`), then one `join fetch` for those ids (`where o.id in :ids`). Derived queries get a count query automatically; complex `@Query` pages need `countQuery` or `Slice<T>`.
- Whitelist or map client sort properties to entity fields; an invalid sort property causes `PropertyReferenceException` (500).

## Projections
```java
import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
interface OrderSummary {
    Long getId();
    String getCustomerId();
    OrderStatus getStatus();
    long getLineCount();
}
interface OrderSummaryRepository extends JpaRepository<Order, Long> {
    @Query("""
            select o.id as id, o.customerId as customerId, o.status as status, count(l) as lineCount
            from Order o left join o.lines l
            where o.status = :status
            group by o.id, o.customerId, o.status
            """)
    List<OrderSummary> summarizeByStatus(@Param("status") OrderStatus status);
}
```

- Aliases must match getter property names (`customerId` for `getCustomerId`). Closed projections select only used columns; open ones (SpEL) select all.
- Class-based DTO: `select new com.example.orders.OrderSummary(o.id, o.customerId, o.status, count(l)) ...` with `record OrderSummary(Long id, String customerId, OrderStatus status, long lineCount) {}` in that package. Argument order and types must match; `count` is `long`.
- Projections are detached and read-only; never call `save()` on them.

## Transactions
- Boundary at the service layer: `@Transactional` on a public method of a Spring bean. Class-level `readOnly = true` with write methods overriding to `@Transactional`.
- No controller `@Transactional`; no HTTP, messaging, file IO or sleep inside a transaction. Repository calls join the caller's transaction.
- Rollback: unchecked only. Checked needs `rollbackFor = Exception.class`; `noRollbackFor` for outcomes that must persist.
- A caught exception does not roll back: the interceptor only sees what leaves the method. Rethrow or mark rollback-only.
- Self-invocation, `private`, `final` and `static` methods bypass the proxy.
- `readOnly = true`: Hibernate skips dirty checking, JDBC connection set read-only where supported. Not authorization.

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

// BAD: this.save() is a plain call on this, no proxy, no transaction
@Service
class BadOrderService {
    private final OrderRepository orders;
    BadOrderService(OrderRepository orders) { this.orders = orders; }
    @Transactional
    public void save(Long id) { orders.findById(id).orElseThrow().changeCustomer("c-2"); }
    void place(Long id) { save(id); }
}

// GOOD: transactional method on another bean, called through its proxy
@Service
class OrderWriter {
    private final OrderRepository orders;
    OrderWriter(OrderRepository orders) { this.orders = orders; }
    @Transactional
    public void rename(Long id, String customerId) {
        orders.findById(id).orElseThrow().changeCustomer(customerId);
    }
}
```

A caller in another bean invokes `orderWriter.rename(id, ...)` through the proxy; the method is public, and the bean class must also be public when the caller lives in another package. `TransactionTemplate` (constructed with `PlatformTransactionManager`) does the same programmatically for a narrower boundary or retries (`executeWithoutResult`, rolls back on unchecked exceptions). `@Transactional` on a test rolls back and shares one persistence context: `flush()`/`clear()` before asserting SQL.

| Propagation | Behaviour | Use when |
|---|---|---|
| `REQUIRED` (default) | Join existing or start one | Normal calls |
| `REQUIRES_NEW` | Suspend outer, own commit/rollback | Audit log must survive outer rollback; holds a second connection |
| `NESTED` | Savepoint in the current transaction | Partial rollback; JDBC only |
| `MANDATORY` | Must already be in a transaction | Helper that never runs alone |
| `SUPPORTS` | Join if present, else none | Read helper usable both ways |
| `NOT_SUPPORTED` / `NEVER` | Suspend / forbid a transaction | Long non-DB work; assertions |

- `REQUIRES_NEW` with a small pool can deadlock: the outer transaction holds a connection while the inner waits for a second.

## Optimistic locking
- `@Version` (long/Long/Integer/Timestamp) adds `where id = ? and version = ?` and increments the version.
- A stale update throws `OptimisticLockException`, translated by Spring Data to `ObjectOptimisticLockingFailureException` (a `OptimisticLockingFailureException`). It usually surfaces at flush/commit, so catch it at the request boundary and return 409.

Map it in `@RestControllerAdvice` to `ProblemDetail` with status 409 (handler shown in `setup.md`).

- Retry only idempotent operations: reload fresh state, re-apply inside a new transaction, 2-3 attempts, then 409. Never retry with the stale managed entity.
- High-contention counters or stock: pessimistic lock (`@Lock(LockModeType.PESSIMISTIC_WRITE)`) or atomic `@Modifying` update (`set stock = stock - :n where stock >= :n`).

## Batch and bulk
```java
import jakarta.persistence.EntityManager;
import java.util.List;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
class OrderImportService {
    private static final int BATCH = 50;
    private final EntityManager entityManager;
    OrderImportService(EntityManager entityManager) { this.entityManager = entityManager; }
    @Transactional
    public void importOrders(List<String> customerIds) {
        for (int i = 0; i < customerIds.size(); i++) {
            entityManager.persist(new Order(customerIds.get(i)));
            if ((i + 1) % BATCH == 0) {
                entityManager.flush();
                entityManager.clear();
            }
        }
    }
}
```

- Batching needs: SEQUENCE ids, `hibernate.jdbc.batch_size: 50`, `order_inserts: true`, `order_updates: true`, and `flush()`/`clear()` per chunk. `IDENTITY` disables it.
- `JpaRepository.saveAll()` batches only on flush/commit; for large imports use the chunked loop above.
- Bulk JPQL update/delete bypasses the persistence context, entity listeners and `@Version` (unless the query increments it): `@Modifying(clearAutomatically = true, flushAutomatically = true) @Query("update Order o set o.status = :next where o.status = :current") int transitionStatuses(...)`. Needs a transaction; `clearAutomatically` avoids stale managed entities. Bulk delete does not cascade in JPA: use `on delete cascade` in the schema or delete children first.

## Migrations
- Flyway files: `src/main/resources/db/migration/V1__create_orders.sql`, `V2__add_order_status.sql`. Two underscores after the version. Never edit or rename an applied migration (checksum validation fails).
- Boot 3.5: `flyway-core` + `flyway-database-postgresql`. Boot 4.0: `spring-boot-starter-flyway` + `flyway-database-postgresql` (starter required for auto-configuration).
- `spring.jpa.hibernate.ddl-auto: validate` (or `none`) everywhere persistent; never `update`/`create` in production. `spring.jpa.open-in-view: false`.
- Lazy access in the view layer means the service returned a half-loaded entity: fetch or project inside the service.

```sql
-- V1__create_orders.sql (PostgreSQL)
create sequence orders_seq increment by 50;
create table orders (
    id bigint primary key,
    customer_id varchar(64) not null,
    status varchar(20) not null,
    version bigint not null,
    created_at timestamptz not null default now()
);
create table order_lines (
    id bigint generated by default as identity primary key,
    order_id bigint not null references orders (id),
    sku varchar(64) not null,
    quantity integer not null
);
create index idx_orders_customer on orders (customer_id);
create index idx_order_lines_order on order_lines (order_id);
```

- Index every FK used in joins and columns in frequent `where`/`order by` clauses.
- New non-null column on a large table: add nullable, backfill in batches, set not null in a later migration.
- Verify migrations with Testcontainers context start (`testing.md`) or `flyway:migrate` against the production PostgreSQL version. Seed data stays out of migrations unless required reference data.

## Common mistakes
| Symptom | Cause | Fix |
|---|---|---|
| 1 + N queries on a list | Lazy association touched in a loop | `@EntityGraph`, `JOIN FETCH`, batch size, or DTO |
| `LazyInitializationException` | Lazy access after the session closed | Load in the transactional service; fetch join or project |
| Wrong page contents or count | Collection `JOIN FETCH` with `Pageable` | Page parents and batch-fetch, or two-query ids + fetch join |
| Transaction not rolling back | Checked exception, or self-invocation | `rollbackFor = Exception.class`; call through another bean |
| `MultipleBagFetchException` | Two `List` collections in one fetch | Fetch one, batch-fetch the other, or use `Set` |
| Stale data after bulk update | `@Modifying` bypassed the persistence context | `clearAutomatically = true` or `entityManager.clear()` |
| Slow batch insert | `IDENTITY` ids or no `batch_size` | SEQUENCE with matching increment, `batch_size`, `order_inserts` |
| Lost updates | No `@Version` | Add `@Version`, map `OptimisticLockingFailureException` to 409 |
| `StackOverflowError`, lazy loads in logs | Lombok `@ToString`/`@Data` on entities | Explicit `toString` on scalar fields |
| Slow `like '%term%'` search | Leading wildcard cannot use a B-tree index | `pg_trgm` GIN index or a different search design |

## Checklist for a JPA change
- [ ] Entity: class, no-arg constructor, no Lombok `@Data`/`@ToString`; associations LAZY; helpers update both sides.
- [ ] Query: explicit fetch plan; no N+1; no collection fetch join with `Pageable`; page size capped.
- [ ] `@Transactional` on the public service method, `readOnly` for reads, no remote call inside.
- [ ] `@Version` where concurrent updates are possible; 409 mapping exists.
- [ ] Mapping change has a Flyway migration; `ddl-auto` stays `validate`/`none`; new FKs and filters indexed.

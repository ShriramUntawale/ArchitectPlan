# Lesson 3 - Abstraction

## Interview-ready definition

Abstraction exposes essential functionality while hiding unnecessary implementation details. Consumers depend on what an operation promises rather than how it is implemented. A good abstraction reduces coupling and manages complexity without hiding guarantees that matter to correctness.

Encapsulation protects internal state through controlled behaviour and preserves invariants. Abstraction defines what consumers need to know. Both can exist in the same class. Neither requires multiple implementations.

## Mental model

```text
Consumer
    |
    v
Public contract: pay(amount)
----------------------------- abstraction boundary
    |           |          |
 Card          UPI       Wallet
```

| Keyword | Meaning |
|---|---|
| Essential behaviour | Functionality relevant to the caller |
| Implementation hiding | Conceal unnecessary technical details |
| Contract | What callers can rely on |
| Loose coupling | Reduce dependency on implementation details |
| Substitutability | Replace implementations without breaking promises |

## Supporting Java example

```java
interface PaymentProcessor {
    PaymentResult pay(long amount);
}
class CheckoutService {
    private final PaymentProcessor processor;
    CheckoutService(PaymentProcessor processor) {
        this.processor = processor;
    }
    PaymentResult checkout(long amount) {
        return processor.pay(amount);
    }
}
```

A separate component selects the processor. A concrete class also provides abstraction through its public methods, such as `ArrayList.add()`. Interfaces are not mandatory.

## Identifying the right abstraction

A notification interface containing `sendEmail`, `sendSms` and `sendPush` forces individual channel implementations to implement irrelevant methods. Segregate the contracts when callers need channel-specific operations.

```java
interface EmailService {
    void send(String email, String subject, String body);
}
interface SmsService {
    void send(String phone, String message);
}
interface PushService {
    void send(String token, String message);
}
```

If business services need channel-independent delivery, add a higher-level facade that resolves customer preferences and delegates to the focused services.

```text
OrderService / PaymentService / DeliveryService
                     |
             notifyCustomer(id, message)
                     |
          Notification orchestrator
           /         |          \
       Email        SMS        Push
```

Avoid forcing unrelated fields into one nullable request object. The facade is justified by actual channel-selection requirements, not hypothetical expansion.

## Behavioural contracts and LSP

A signature defines syntax. A behavioural contract defines preconditions, postconditions, invariants, failure semantics and completion guarantees. Subtypes must not strengthen preconditions or weaken postconditions.

If `send()` promises provider acceptance before returning, an implementation that only queues a message violates the Liskov Substitution Principle (LSP). The problem is not asynchronous execution itself, but the weaker guarantee.

| Contract | Successful completion means |
|---|---|
| Synchronous send | Provider accepted before return |
| Asynchronous enqueue | Queue accepted before return |
| CompletionStage | Provider accepted before stage completes |
| Durable submission | Work persisted for later processing |

```java
interface NotificationService {
    CompletionStage<NotificationResult> send(String recipient, String message);
}
```

A synchronous implementation may return a completed future. An asynchronous implementation completes its future after provider acceptance. Both must communicate failures according to the contract. A future does not guarantee non-blocking invocation or actual delivery. An in-memory queue is not durable.

## Durability versus consistency

Assume database storage provides immediate read-after-write visibility, while a hypothetical cloud read path can be stale for up to five seconds. Both persist the data, but only the database satisfies the original immediate visibility contract.

```text
Database: save -> persist -> visible -> return
Cloud:    save -> persist -> return -> ... -> visible
```

Preserve the original contract by using a consistent read path or waiting for guaranteed visibility. Alternatively, with consumer agreement, redesign the contract:

```java
interface DocumentStorage {
    CompletionStage<Void> save(String id, byte[] content);
    byte[] retrieve(String id);
}
```

```java
storage.save(id, content)
    .thenApply(ignored -> storage.retrieve(id));
```

Complete the stage only when durability and visibility are established. Use a reliable version-aware read or provider guarantee, and fail exceptionally on timeout. A future alone cannot make data consistent. Cloud storage is not inherently eventually consistent, and databases are not inherently strongly consistent.

## Interfaces versus abstract classes (Java 17+)

| Feature | Interface | Abstract class |
|---|---|---|
| Instance state | No | Yes |
| Constructor | No | Yes |
| Concrete methods | Default, static, private | Yes |
| Multiple type inheritance | Yes | One superclass |
| Final instance methods | No | Yes |
| Protected methods | No | Yes |
| Direct instantiation | No | No |

Interfaces express capabilities and contracts. Abstract classes can provide shared state, initialization and a controlled workflow. Both may contain implementation. An abstract class need not declare abstract methods.

## Template Method pattern

The export workflow must validate, generate and audit in order. Only generation varies.

```java
abstract class DocumentExporter {
    private final AuditService audit;
    protected DocumentExporter(AuditService audit) {
        this.audit = Objects.requireNonNull(audit);
    }
    public final byte[] export(Document document) {
        validate(document);
        byte[] content = generateFile(document);
        audit.record(document);
        return content;
    }
    private void validate(Document document) {
        Objects.requireNonNull(document);
    }
    protected abstract byte[] generateFile(Document document);
}
```

```text
final export()
    -> private validate()
    -> protected abstract generateFile()
    -> audit.record()
    -> return content
```

The final method prevents overriding the workflow. Private mandatory steps cannot be overridden. Abstract generation requires a concrete implementation. The example audits successful exports only; auditing failed attempts requires an explicit failure policy. Inheritance is not a security boundary. An independent `Exporter` interface can define the public contract, but does not force all implementations to extend the base class. Composition is another option.

## Modern interface methods and diamond conflicts

Java 8 introduced default and static interface methods. Java 9 introduced private interface methods. Java 17 supports sealed interfaces. Interface fields are implicitly public, static and final. Default methods cannot be final. Static interface methods are not inherited by implementing classes.

```java
interface Auditable {
    default void log() { System.out.println("Audit log"); }
}
interface Monitorable {
    default void log() { System.out.println("Monitoring log"); }
}
class PaymentService implements Auditable, Monitorable {
    @Override public void log() {
        Auditable.super.log();
        Monitorable.super.log();
    }
}
```

Without the override, unrelated defaults conflict at compile time. An inherited compatible concrete class method takes precedence over an interface default. A more specific interface default takes precedence over its ancestor. An abstract superclass method can also prevent inheriting a default, requiring a concrete implementation.

## Leaky abstractions

A repository that forces callers to catch JPA-specific and Mongo-specific exceptions leaks implementation details. Translate them into meaningful repository-level failures while retaining causes for diagnostics. Spring provides persistence exception translation in supported configurations. Do not collapse distinct failures that require different consumer responses.

```text
CustomerService -> CustomerRepository
                        |
              implementation boundary
               /                 \
          JPA adapter         Mongo adapter
          translate errors    translate errors
```

Hibernate N+1 queries, HTTP connection pools, Kafka acknowledgement and cache consistency illustrate why architects must understand underlying mechanisms.

## Local versus shared cache

```text
Local:  Pod A -> local cache A (ACTIVE)
        Pod B -> local cache B (MISS)
Shared: Pod A ----> Redis <---- Pod B
```

Identical signatures do not guarantee identical visibility. Redis can provide shared visibility if pods use the same authoritative read path and the entry has not expired or been evicted. Network communication itself does not violate abstraction. Hide serialization and connection details, but expose relevant visibility, consistency, expiration, latency and failure guarantees. A network failure is not a cache miss.

```java
interface Cache {
    void put(String key, String value);
    Optional<String> get(String key);
}
interface LocalCache extends Cache {}
interface SharedCache extends Cache {}
```

Document and test the stronger shared contract. A session service can depend on `SharedCache` when cross-instance visibility is required. A name alone cannot enforce semantics.

## Over-abstraction, YAGNI and DIP

For a controller calling one internal customer service with no meaningful extension or module boundary, a concrete service is sufficient. Mockito can mock ordinary concrete classes. Remove a redundant interface if it adds no useful separation, subject to checking framework proxy and injection configuration.

```text
Controller -> CustomerService -> CustomerRepository
                                      ^
                                      |
                               Persistence adapter
```

Dependency Inversion Principle (DIP) concerns the direction of dependencies between high-level policy and low-level details. It does not require an interface for every class. Keep the business service independent of infrastructure details through an appropriate repository contract. A single implementation may still justify an interface at a meaningful boundary, such as a third-party payment gateway.

YAGNI means You Aren't Gonna Need It. KISS means Keep It Simple, Stupid. Avoid speculative implementation, but consider credible future constraints and preserve reasonable options. DRY means Don't Repeat Yourself: avoid duplicated knowledge rather than mechanically merging similar code.

## When to introduce an interface: architectural decision guide

The number of implementations is not the deciding factor. Ask what dependency the interface protects the consumer from and what benefit it provides today. A concrete class can also provide abstraction and hide implementation details.

### Decision table: interface or concrete class?

| Situation | Preferred starting point | Reason | Example |
|---|---|---|---|
| Internal business validation | Concrete class | No independent boundary or variation | `OrderValidator` |
| Internal calculation | Concrete class | Avoid unnecessary indirection | `PriceCalculator` |
| Fixed internal algorithm | Concrete class | No established extension requirement | `OrderNumberGenerator` |
| Business-to-infrastructure boundary | Business-owned interface | Invert source-code dependencies | `OrderRepository` |
| External SDK or provider | Consider interface and adapter | Isolate vendor types and failure semantics | `EmailSender`, `FraudDetector` |
| Multiple interchangeable behaviours | Interface | Enable polymorphism under a common contract | `PaymentProcessor` |
| Established extension mechanism | Interface | Register new behaviour without modifying core workflow | `DocumentExporter` |
| Shared state and mandatory workflow | Abstract class or composition | Reuse state and enforce execution order | `AbstractDocumentExporter` |
| Hypothetical future implementation | Concrete class | Apply YAGNI and KISS | `CustomerService` |
| Unit testing alone | Concrete class is often sufficient | Mockito supports ordinary concrete classes | `DiscountCalculator` |

This is a heuristic, not a mandatory rule. A concrete adapter can isolate an SDK at its public API. An interface adds value when an independent contract, dependency direction or substitutability matters.

### Example 1: Internal business logic without an interface

```java
class DiscountCalculator {
    long calculateDiscount(long amount) {
        return amount > 10000 ? amount / 10 : 0;
    }
}
class OrderService {
    private final DiscountCalculator calculator;
    OrderService(DiscountCalculator calculator) {
        this.calculator = calculator;
    }
}
```

```text
Order module
+----------------------------------+
| OrderService                     |
|      |                           |
|      v                           |
| DiscountCalculator (concrete)    |
+----------------------------------+
```

Both classes belong to the same module. The calculation is owned by the business and has no external dependency or established variation. Adding `DiscountCalculatorImpl` behind an interface does not solve a current design problem. Extract an interface later if a meaningful requirement emerges.

### Example 2: Architectural boundary and dependency inversion

An architectural boundary separates responsibilities and controls allowed source-code dependencies. Assume the application module must remain independent of persistence technology.

Without isolation, `OrderService` directly calls `EntityManager.persist(order)`. The application module must depend on JPA. With isolation, the application owns a repository contract and infrastructure implements it.

```java
// Application module
interface OrderRepository {
    void save(Order order);
    Optional<Order> findById(String id);
}
class OrderService {
    private final OrderRepository repository;
    OrderService(OrderRepository repository) {
        this.repository = repository;
    }
    void placeOrder(Order order) {
        order.validate();
        repository.save(order);
    }
}
```

```java
// Infrastructure module (illustrative fragment)
class JpaOrderRepository implements OrderRepository {
    private final EntityManager entityManager;
    JpaOrderRepository(EntityManager entityManager) {
        this.entityManager = entityManager;
    }
    public void save(Order order) {
        entityManager.persist(order);
    }
    public Optional<Order> findById(String id) {
        return Optional.ofNullable(entityManager.find(Order.class, id));
    }
}
```

```text
Source-code dependencies:
Application module
+--------------------------------------+
| OrderService ---> OrderRepository    |
+-------------------------^------------+
                          | implements
--------------------------|------------- boundary
Infrastructure module     |
                 JpaOrderRepository ---> JPA / PostgreSQL
```

At runtime the service calls the injected adapter. At compile time infrastructure depends on the application-owned contract, not the reverse. This is Dependency Inversion and the basis of ports and adapters. The interface provides value even if PostgreSQL is the only database forever. For full technology isolation, map domain objects to separate persistence entities inside infrastructure rather than requiring JPA annotations in the domain. The example above omits that mapping and transaction configuration for clarity.

### Example 3: Isolating an external dependency

Assume checkout integrates with Razorpay only. Direct SDK usage makes checkout responsible for vendor request formats, response types and exceptions. Instead, define the operation in application terms.

```java
interface PaymentGateway {
    PaymentOrder createPaymentOrder(PaymentRequest request);
}
class CheckoutService {
    private final PaymentGateway gateway;
    CheckoutService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
    PaymentOrder checkout(Order order) {
        return gateway.createPaymentOrder(
            new PaymentRequest(order.getAmount(), "INR"));
    }
}
```

```text
CheckoutService ---> PaymentGateway (application contract)
                           ^
                           | implements
---------------------------|---------------- boundary
                    RazorpayGateway ---> Razorpay SDK
                    maps requests, responses and errors
```

The adapter translates application-owned requests into SDK requests and translates responses and failures back into application terms. Creating a provider-side payment order does not mean payment has completed. If the SDK changes but the business contract remains stable, only the adapter needs to change. A concrete adapter is also an option if independent dependency direction is not required.

An interface that exposes vendor types fails to isolate the dependency:

```java
// Leaky contract
interface VendorEmailSender {
    SendGridResponse send(SendGridRequest request);
}
// Application-owned contract
interface EmailSender {
    EmailResult send(EmailMessage message);
}
```

The second contract uses application-owned types. A SendGrid adapter translates the SDK types and exceptions. Merely introducing the `interface` keyword does not achieve DIP.

A hypothetical telecom example is `SubscriberDirectory.findByImsi(String imsi)`, implemented by a NetDB adapter that handles REST, authentication, mapping and partner errors. This illustrates the design principle, not the verified current TESA implementation.

### Example 4: An established extension point

An extension point allows new behaviour to be registered without modifying the core workflow. Assume the document export framework must support independently registered formats, even though PDF is the only format today.

```java
interface DocumentExporter {
    String supportedFormat();
    byte[] export(Document document);
}
class ExportService {
    private final Map<String, DocumentExporter> exporters;
    ExportService(Map<String, DocumentExporter> exporters) {
        this.exporters = Map.copyOf(exporters);
    }
    byte[] export(Document document, String format) {
        DocumentExporter exporter = exporters.get(format);
        if (exporter == null) {
            throw new UnsupportedOperationException(format);
        }
        return exporter.export(document);
    }
}
```

```text
ExportService ---> DocumentExporter (extension contract)
                         ^
               +---------+---------+
               |         |         |
              PDF       CSV       Excel
           (current)   (new)      (new)
```

Register a new implementation and update the composition or registration mechanism. The core export workflow remains unchanged if the new format honours the contract. This is not speculative design because extensibility is an explicit current requirement. JDBC drivers, servlet filters and Kafka serializers are familiar extension mechanisms.

### Comparing the reasons for abstraction

| Reason | Design question | Benefit |
|---|---|---|
| Architectural boundary | Who owns the contract and which direction may dependencies flow? | Dependency inversion |
| External dependency | How do we prevent vendor technology from leaking into business logic? | Technology isolation |
| Extension point | How can new behaviour be registered without changing the core workflow? | Extensibility |

These reasons can overlap. All four examples start with one implementation, but the last three have a meaningful reason to consider an interface.

### Practical interview exercise with model answers

Assume an e-commerce application has one implementation per component and no additional extensibility requirements.

| Component | Decision | Justification |
|---|---|---|
| `OrderValidator` | Concrete class | Internal business rules |
| `EmailClient` | Application-owned interface and adapter | Isolate SendGrid SDK |
| `OrderRepository` | Application-owned interface | Separate business and persistence dependencies |
| `PriceCalculator` | Concrete class | Internal calculation |
| `FraudDetector` | Application-owned interface and adapter | Isolate external fraud provider |
| `OrderNumberGenerator` | Concrete class | Fixed internal algorithm |

```text
Application module
OrderService
  +--> OrderValidator       (concrete)
  +--> PriceCalculator      (concrete)
  +--> OrderNumberGenerator (concrete)
  +--> EmailSender          (interface) <--- SendGridAdapter
  +--> OrderRepository      (interface) <--- JpaRepository
  +--> FraudDetector        (interface) <--- FraudAdapter
                                             Infrastructure
```

The arrows from infrastructure represent implementation dependencies. The application defines the contracts. The adapters depend on them. The application does not need to import vendor SDK types.

### Interview-ready answer: when should we create an interface?

> I introduce an interface when it provides a meaningful design benefit, such as enforcing an architectural boundary, isolating an external dependency, supporting interchangeable implementations or defining an established extension point. Even a single implementation can justify an interface if it protects business logic from infrastructure dependencies. For internal business components without these requirements, I prefer concrete classes to avoid unnecessary indirection. DIP is about dependency direction, not creating an interface for every class.

Remember: hide the mechanism, not the guarantees. Introduce abstractions to solve design problems, not to satisfy coding conventions. Consider credible future requirements without implementing speculative functionality.

## Interview questions and model answers

| Question | Model answer |
|---|---|
| How does abstraction differ from encapsulation? | Abstraction exposes essential functionality. Encapsulation controls state and protects invariants. |
| Is an interface required for abstraction? | No. A concrete public API can hide implementation details. |
| How would you design notifications? | Use focused channel contracts and a facade if consumers need channel-independent routing. |
| Can synchronous and asynchronous implementations substitute? | Yes only if both satisfy the same behavioural guarantees. |
| Does a future guarantee consistency? | No. Its completion must be tied to verified visibility. |
| How do you enforce a fixed export workflow? | Use a final template method, private mandatory steps and protected abstract extension points. |
| How do you resolve unrelated default methods? | Override explicitly and invoke `InterfaceName.super.method()` as needed. |
| Can a local cache replace Redis? | Not if the contract requires shared cross-instance visibility. |
| Does DIP require every service to have an interface? | No. It requires appropriate dependency direction and abstraction boundaries. |

## Last-minute revision

- Hide the mechanism, not the guarantees.
- Design contracts from the consumer's perspective.
- Abstract common behaviour, not superficial method similarities.
- Distinguish method return, successful completion, durability and visibility.
- Choose an interface for a meaningful contract and an abstract class for shared state or controlled implementation when appropriate.
- Prefer the simplest sufficient design. Introduce abstractions for demonstrated needs or justified architectural boundaries.

Examples are illustrative Java fragments, not complete runnable applications. Source for the original learning track: [Hello Interview OOP concepts](https://www.hellointerview.com/learn/low-level-design/in-a-hurry/oop-concepts).

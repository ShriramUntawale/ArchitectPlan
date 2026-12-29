# Simple Factory Pattern

LLD Masterclass | Lesson 1 of 12 | Java and Spring Boot

## 1. Purpose and motivation

A Simple Factory is a class that decides which object to create. The calling service asks for the type it needs and uses the returned object through an interface. This separates object creation from business logic. Simple Factory is a common design approach, not one of the 23 official Gang of Four (GoF) patterns.

Consider an e-commerce system where OrderService, PaymentService and ShippingService send email, SMS or push notifications. Without a factory, each service repeats the following logic:

```java
Notification notification = switch (type) {
    case EMAIL -> new EmailNotification();
    case SMS -> new SmsNotification();
    case PUSH -> new PushNotification();
};
notification.send(message);
```

An interface alone does not remove coupling to concrete classes when clients still instantiate them. Adding WhatsApp requires changes in all three services and the enum, plus a new implementation. Creation logic is duplicated and changes independently of business logic.

## 2. Traditional Simple Factory

```java
public interface Notification {
    void send(String message);
}
```

```java
public enum NotificationType { EMAIL, SMS, PUSH }
```

```java
public class NotificationFactory {
    public static Notification create(NotificationType type) {
        return switch (type) {
            case EMAIL -> new EmailNotification();
            case SMS -> new SmsNotification();
            case PUSH -> new PushNotification();
        };
    }
}
```

```java
Notification notification = NotificationFactory.create(type);
notification.send("Order placed");
```

```text
OrderService ----uses----> NotificationFactory
     |                            | creates
     |                            v
     |                    Email / SMS / Push
     |                            | implements
     +----uses----> Notification <+
```

The client is the service asking for an object. The product is the Notification interface, and EmailNotification, SmsNotification and PushNotification are concrete products. If the factory returns an EmailNotification, calling `send()` executes the email implementation even though the variable has type Notification. This is runtime polymorphism.

## 3. SOLID and the impact of change

| Principle | Application |
| --- | --- |
| SRP | Separate creation from business orchestration |
| OCP | Clients remain unchanged, but the switch-based factory changes |
| LSP | All products must honor the Notification contract |
| ISP | Keep the product contract focused |
| DIP | Clients use the product abstraction; the factory knows concrete classes |

### Discussion question 1: Does Simple Factory follow OCP?

Question asked: Suppose we add WhatsApp notifications. We create a new implementation, add an enum value and modify the factory switch. OrderService, PaymentService and ShippingService remain unchanged. Can we claim that the entire design follows the Open/Closed Principle?

Your answer: No. We modify the factory every time a new notification type is introduced.

Explanation: Correct for the factory. The business services do not need to change, but the factory and enum do. OCP means that a component should support the intended extension without requiring changes to its existing code. The factory moves the change into one place rather than removing it. This is called reducing the blast radius of change.

## 4. Static versus instance factories

| Static factory | Instance factory |
| --- | --- |
| Convenient for simple stateless construction | Supports constructor injection naturally |
| No factory instance needed | Can be substituted or mocked more easily |
| Static methods cannot be overridden | Instance methods can support polymorphism |

A factory need not return a new object every time. Its contract may permit cached, pooled or shared instances. Java factory-style APIs include `LocalDate.of()`, `List.of()`, `Integer.valueOf()`, `Calendar.getInstance()` and `Executors.newFixedThreadPool()`. These are not necessarily GoF Factory Method implementations.

## 5. Spring Boot evolution

### Discussion question 2: How should a factory receive Spring dependencies?

Question asked: EmailNotification needs an SMTP client and SmsNotification needs a REST client. Both clients are already Spring beans. Would you keep the static factory using `new`, or use an instance factory with dependency injection? Why?

Your answer: Use an instance factory and inject the REST and SMTP clients.

Explanation: Correct. Spring can configure the clients and pass them into the factory constructor. The factory then passes them to the notification objects. This avoids constructing infrastructure clients manually and makes testing easier.

```java
@Component
class NotificationFactory {
    private final JavaMailSender mailSender;
    private final RestClient restClient;
    NotificationFactory(JavaMailSender mailSender, RestClient restClient) {
        this.mailSender = mailSender;
        this.restClient = restClient;
    }
    Notification create(NotificationType type) {
        return switch (type) {
            case EMAIL -> new EmailNotification(mailSender);
            case SMS -> new SmsNotification(restClient);
            case PUSH -> new PushNotification();
        };
    }
}
```

The factory still changes for new dependencies. For example, adding a WhatsApp client requires another field, constructor parameter and switch branch. Objects created with `new` are not automatically Spring-managed, so AOP proxies and lifecycle callbacks do not automatically apply. A better fit for stateless notification services is to let Spring construct each implementation and inject those beans into the selector. Injecting each concrete bean separately still requires changing the selector when a new type appears.

For shared, stateless notification services, we can instead inject the notification beans themselves. Each bean receives its own dependencies from Spring. The factory then selects an existing bean instead of constructing it.

```java
@Component
class NotificationFactory {
    private final EmailNotification email;
    private final SmsNotification sms;
    private final PushNotification push;
    NotificationFactory(EmailNotification email, SmsNotification sms, PushNotification push) {
        this.email = email;
        this.sms = sms;
        this.push = push;
    }
    Notification getNotification(NotificationType type) {
        return switch (type) {
            case EMAIL -> email;
            case SMS -> sms;
            case PUSH -> push;
        };
    }
}
```

This improves ownership of dependencies, but adding a new channel still changes the factory. The next step removes that problem.

## 6. Registry-based selection

```java
public interface Notification {
    NotificationType getType();
    void send(String recipient, String message);
}
```

```java
@Component
class NotificationFactory {
    private final Map<NotificationType, Notification> registry;
    NotificationFactory(List<Notification> notifications) {
        this.registry = notifications.stream()
            .collect(Collectors.toUnmodifiableMap(
                Notification::getType, Function.identity()));
    }
    Notification getNotification(NotificationType type) {
        Notification result = registry.get(type);
        if (result == null) {
            throw new IllegalArgumentException("Unsupported type: " + type);
        }
        return result;
    }
}
```

Spring discovers the implementations and injects the collection at startup. For example, the map contains EMAIL mapped to EmailNotification and SMS mapped to SmsNotification. When a service asks for SMS, the registry returns the SMS bean without constructing another object. Each implementation declares its supported type. Duplicate keys fail during registry construction. Unsupported keys are rejected at lookup. A new bean can be registered without changing the factory, although the enum still needs a new constant. String identifiers remove that enum change but require runtime validation. This is a registry or selector rather than a traditional creation factory.

| Design | Existing files changed for WhatsApp |
| --- | ---: |
| Direct creation in three services | 4 |
| Switch-based factory | 2 |
| Injected switch-based factory | 2 |
| Enum-keyed registry | 1 |
| String-keyed registry | 0 |

Counts assume the example's three services, no other configuration changes, and exclude the new implementation file.

## 7. Singleton scope and thread safety

Spring components are singleton-scoped by default (one instance per bean definition per container). Singleton is not a concurrency guarantee.

```text
Thread 1: setRecipient(Alice)
Thread 2: setRecipient(Bob)
Thread 1: send(Alice's order) -> Bob (possible race)
```

### Discussion question 3: How do we make a shared notification bean thread-safe?

Question asked: Two concurrent requests obtain the same EmailNotification bean. It stores the recipient in a mutable instance field and exposes `setRecipient()` and `send()`. What can go wrong, and how would you redesign it without synchronization?

Your answer: Make it a singleton bean.

Explanation: The bean is already a singleton because `@Component` uses singleton scope by default. That means both requests share the same recipient field. Bob's request can overwrite Alice's recipient before Alice sends her message. Alice's private order details could then reach Bob.

Keep the singleton, but remove the mutable recipient field. Pass the recipient and message directly into `send()`. Each invocation then has its own request data. Shared dependencies must also support concurrent use.

```java
@Component
class EmailNotification implements Notification {
    private final JavaMailSender mailSender;
    EmailNotification(JavaMailSender mailSender) {
        this.mailSender = mailSender;
    }
    public NotificationType getType() { return NotificationType.EMAIL; }
    public void send(String recipient, String message) {
        // Send using invocation-local data and mailSender.
    }
}
```

### Discussion question 4: Does final make an object immutable?

Question asked: A singleton contains `private final RestClient restClient` and `private final List<String> recipients = new ArrayList<>()`. Does declaring the list final make it immutable and thread-safe? Why?

Your answer: No. The reference is final, not the actual object. The object can still be modified.

Explanation: Correct. You cannot assign a different list to the field, but you can add or remove elements from the existing list. Concurrent writes to an ArrayList are not safe merely because its reference is final.

```java
final List<String> recipients = new ArrayList<>();
recipients.add("Alice"); // Allowed; not inherently thread-safe.
// recipients = new ArrayList<>(); // Compilation error.
```

`List.of()` and `List.copyOf()` provide unmodifiable collections, not deep immutability of their elements. A final dependency field does not guarantee that the dependency is thread-safe.

Spring scopes include singleton, prototype (new per retrieval), request, session, application and WebSocket. Injecting prototype beans into a singleton registry once does not create fresh objects on each lookup. Use a provider or supplier if fresh instances are required.

## 8. Your logistics design exercise

### Discussion question 5: Design an extensible logistics service

Question asked: A logistics application supports FedEx, DHL and Blue Dart. Each partner has its own REST API, authentication and shipping cost calculation. The customer chooses a partner at runtime. All implementations are Spring beans and new partners will be added regularly. How would you design the interfaces, classes, dependency injection and selection mechanism so that neither ShippingService nor the factory needs modification?

Your answer: Define a DeliveryPartner interface with `getSupportedType()`, `deliverItem()` and `shippingCost()`. Create a Spring component for each partner. Inject a list of all partners into ShippingService and convert it into an unmodifiable map keyed by supported type. Look up the requested partner and delegate delivery to it. You did not introduce a separate factory.

Feedback: This is a good solution. It needs a few Java syntax corrections, validation for unknown partner types, and method parameters for shipment-specific data. The absence of a separate factory is not a flaw when only one service needs the lookup.

Your solution uses a common interface, Spring components, collection injection and a string-keyed unmodifiable map directly inside ShippingService. This is a sound design. The corrected Java outline follows (imports, Shipment definition and real integrations omitted).

```java
public interface DeliveryPartner {
    String getSupportedType();
    void deliverItem(Shipment shipment);
    BigDecimal shippingCost(Shipment shipment);
}
```

```java
@Component
class FedEx implements DeliveryPartner {
    private final RestClient restClient;
    FedEx(RestClient restClient) { this.restClient = restClient; }
    public String getSupportedType() { return "FEDEX"; }
    public void deliverItem(Shipment shipment) { /* API call */ }
    public BigDecimal shippingCost(Shipment shipment) {
        throw new UnsupportedOperationException("Implement pricing");
    }
}
```

```java
@Service
class ShippingService {
    private final Map<String, DeliveryPartner> partners;
    ShippingService(List<DeliveryPartner> partners) {
        this.partners = partners.stream()
            .collect(Collectors.toUnmodifiableMap(
                DeliveryPartner::getSupportedType, Function.identity()));
    }
    public void shipOrder(String type, Shipment shipment) {
        DeliveryPartner partner = partners.get(type);
        if (partner == null) {
            throw new IllegalArgumentException("Unsupported partner: " + type);
        }
        partner.deliverItem(shipment);
    }
}
```

Adding UPS requires a new component with a unique supported type, assuming discovery and infrastructure configuration are in place. No existing selection code changes. The `Shipment` argument avoids shared request state, and `BigDecimal` represents monetary amounts without binary floating-point rounding.

This is dependency injection plus a registry plus Strategy: Spring creates the objects and ShippingService selects interchangeable behavior. A separate factory is unnecessary for one consumer. Extract a registry if tracking, cancellation and pricing services also need selection. If multiple REST clients exist, qualify the injected client for each provider.

## 9. Decision guide and testing

| Situation | Choice |
| --- | --- |
| Fixed implementation | Direct constructor injection |
| Small stable set of runtime choices | Simple switch-based factory |
| Frequent addition of Spring-managed strategies | Registry |
| Fresh products required per request | Factory with suppliers or providers |
| Related families of products | Consider Abstract Factory |

Test every registered type, unknown types, duplicate keys, correct delegation, and concurrent invocations without cross-request state. Prefer the simplest design that satisfies the requirement. A factory adds indirection and can become a large class if its responsibilities grow.

## 10. Interview revision questions

| Question | Answer |
| --- | --- |
| What does Simple Factory solve? | Centralizes construction and selection |
| Is it a GoF pattern? | No |
| Does it satisfy OCP? | Clients can; a switch-based factory does not for new types |
| Must a factory be static? | No |
| Must it create a new object? | No, subject to its contract |
| How do you remove the switch? | Register implementations or suppliers by key |
| Factory versus DI? | Factory selects or constructs; DI supplies dependencies |
| Is a Spring singleton thread-safe? | Not automatically |
| Does final make an object immutable? | No |
| What happens when using new on a component? | No automatic Spring management |

## 11. Last-minute revision

A Simple Factory moves object creation out of business services. It does not need to be static and does not always need to return a new object. A switch-based factory is a good starting point when the choices are stable. When Spring already manages the implementations and new choices are frequent, a registry can select the right bean without changes to the selector. Keep shared services stateless, reject unsupported keys and fail startup on duplicate registrations. Do not add a separate factory unless it solves a real construction or selection problem.

## 12. Learning assessment

You demonstrated OCP, constructor injection, runtime selection, registry extensibility and reference immutability. Reinforce singleton thread safety by independently designing a stateless service. The logistics exercise showed that you can avoid unnecessary abstractions rather than applying a pattern mechanically.

Next lesson: Factory Method, the GoF pattern that delegates product creation through an overridable method.

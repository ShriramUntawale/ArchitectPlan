# Lesson 6 - Composition and Object Relationships

Module 1: Object-Oriented Programming | Java 17 | LLD interview revision

## 1. Core mental model

Object relationships describe how classes interact, what they know about each other, and who owns their state and lifecycle. Choose relationships from business semantics, not Java syntax.

## 2. UML relationship representations

```mermaid
classDiagram
    Vehicle <|-- Car : generalization
    PaymentProcessor <|.. CardPayment : realization
    InvoicePrinter ..> Invoice : dependency
    Doctor --> Patient : association
    Team o-- Player : aggregation
    Order *-- OrderItem : composition
    class PaymentProcessor {
        <<interface>>
    }
```

The following ASCII notation works even in Markdown viewers without Mermaid support.

```text
Car          --------|> Vehicle          Generalization
CardPayment  - - - - |> PaymentProcessor Realization
Printer      - - - - -> Invoice          Dependency
Doctor       ---------> Patient          Directed association
Team         <>-------- Player           Aggregation
Order        <#>------- OrderItem        Composition
```

`|>` represents a hollow triangle. `<>` represents a hollow diamond. `<#>` represents a filled diamond. Diamonds appear at the whole or owner end. Triangles point towards the parent type or interface. An ordinary association can also be drawn as a solid line without an arrow.

| Relationship | Mental model | UML notation | Example |
|---|---|---|---|
| Generalization | IS-A | Solid line, hollow triangle | Car extends Vehicle |
| Realization | IMPLEMENTS | Dashed line, hollow triangle | CardPayment implements PaymentProcessor |
| Dependency | USES-A | Dashed arrow | Printer uses Invoice |
| Association | KNOWS-A | Solid line | Doctor and Patient |
| Aggregation | CONTAINS-A | Hollow diamond at whole | Team and Player |
| Composition | OWNS-A | Filled diamond at whole | Order and OrderItem |

## 3. Generalization and realization

Generalization establishes a subtype relationship. Realization represents a class implementing an interface contract. Both enable subtype polymorphism in Java, but UML distinguishes them.

```java
class Vehicle {}
class Car extends Vehicle {}
interface PaymentProcessor {
    void pay();
}
class CardPayment implements PaymentProcessor {
    public void pay() { /* process payment */ }
}
```

Class extends class and interface extends interface are generalization. Class implements interface is realization. A subtype must preserve the behavioural contract (LSP).

## 4. Association

Association represents a structural relationship between objects. Neither object necessarily owns the other.

```java
class Doctor {
    private final List<Patient> patients = new ArrayList<>();
    public void assignPatient(Patient patient) {
        patients.add(patient);
    }
}
```

Patients continue to exist if the doctor leaves. A unidirectional association allows one object to navigate to another. A bidirectional association allows navigation in both directions and may require synchronization of both references. Prefer one direction unless both are needed.

## 5. Aggregation

Aggregation represents a shared whole-part relationship. Parts can exist independently of the whole.

```java
class Team {
    private final List<Player> players = new ArrayList<>();
    public void addPlayer(Player player) {
        players.add(player);
    }
}
```

Players can survive dissolution of the team and join another team. The Java syntax resembles association. The domain meaning is different. UML shared aggregation has weak semantics, so ordinary association is often sufficient.

## 6. Composition

Composition represents strong whole-part ownership. A part has at most one composite owner at a time. Deleting the composite deletes its still-owned parts in the domain model. A part may be detached or transferred if the model permits it.

```java
record OrderItem(String productId, int quantity) {
    OrderItem {
        if (quantity <= 0) throw new IllegalArgumentException();
    }
}
class Order {
    private final List<OrderItem> items = new ArrayList<>();
    public void addItem(String productId, int quantity) {
        items.add(new OrderItem(productId, quantity));
    }
    public List<OrderItem> getItems() {
        return List.copyOf(items);
    }
}
```

The order controls item creation and protects its collection. Immutable items prevent external mutation. The model assumes items have no independent business lifecycle. Composition does not automatically configure database cascade deletion or trigger Java garbage collection. Garbage collection depends on reachability.

## 7. Dependency versus association

A dependency means one element relies on another. Temporary method-parameter usage is a common example, but dependencies can also arise through return types, local variables and other type references.

```java
class InvoicePrinter {
    void print(Invoice invoice) {
        System.out.println(invoice.getTotal());
    }
}
class CheckoutService {
    private final PaymentGateway gateway;
    CheckoutService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

The printer uses an invoice without retaining it. The checkout service retains a gateway reference, so association is the more precise structural UML representation. Both create software dependencies. Spring constructor injection does not establish exclusive ownership.

## 8. Ownership and lifecycle comparison

| Property | Dependency | Association | Aggregation | Composition |
|---|---|---|---|---|
| Structural link required | No | Yes | Yes | Yes |
| Whole-part relationship | No | Not required | Yes | Yes |
| Independent lifecycle | Not constrained | Generally yes | Yes | Owner controls owned parts |
| Exclusive composite owner | No | No | No | Yes |
| Example | Printer/Invoice | Doctor/Patient | Team/Player | Order/OrderItem |

Aggregation and composition are specialized forms of association. A field, list, `new` expression or constructor parameter alone cannot determine ownership.

## 9. UML multiplicity

```mermaid
classDiagram
    Customer "1" -- "0..*" Order
    Order "1" *-- "0..*" OrderItem
    Student "0..*" -- "0..*" Course
    Person "1" -- "0..1" Passport
```

| Notation | Meaning |
|---|---|
| `1` | Exactly one |
| `0..1` | Optional |
| `0..*` or `*` | Zero or more |
| `1..*` | One or more |
| `2..5` | Between two and five |

Read multiplicity at the opposite end: one order can have zero or more items in this draft-order model. A submitted order might require at least one. Multiplicity does not determine ownership. The examples assume each order has a customer reference and each passport has one person.

## 10. Composition over inheritance

Inheritance specializes a valid parent contract. Object composition combines independent capabilities through references and delegation. Prefer delegation when behaviour varies independently.

```java
interface NotificationSender {
    void send(String message);
}
class LoggingSender implements NotificationSender {
    private final NotificationSender delegate;
    LoggingSender(NotificationSender delegate) {
        this.delegate = delegate;
    }
    public void send(String message) {
        System.out.println("Sending notification");
        delegate.send(message);
    }
}
```

```text
MonitoringSender -> LoggingSender -> RetryableSender -> EmailSender
                                                    or SmsSender
                                                    or PushSender
```

This is the Decorator pattern. Three channels and three optional behaviours yield 24 configurations for a fixed wrapper order, using three channel implementations and three reusable wrappers. Wrapper order matters: logging inside retries logs individual attempts, while logging outside can log the overall operation. Retrying external side effects requires an appropriate idempotency policy.

Object composition as a design technique is broader than UML composition. Spring-managed collaborators can be shared and have independent lifecycles. They need not be UML composite parts.

## 11. Solved interview exercise: E-commerce

| Objects | Relationship | Reason |
|---|---|---|
| Customer and Order | Association | Orders survive account removal |
| Order and OrderItem | Composition | Exclusive ownership and dependent lifecycle |
| OrderItem and Product | Association | Product exists independently in catalogue |
| Warehouse and Product | Aggregation or association | Products can be stocked in multiple warehouses |
| OrderService and PaymentRequest | Dependency | Request used without retention |
| CardPayment and PaymentProcessor | Realization | Class implements interface |
| CheckoutService and PaymentGateway | Association | Retained shared collaborator; also a software dependency |

A more expressive warehouse model introduces inventory records with warehouse-specific quantities.

```mermaid
classDiagram
    Warehouse "1" *-- "0..*" InventoryItem
    InventoryItem "0..*" --> "1" Product
    class InventoryItem {
        productId
        availableQuantity
        reservedQuantity
    }
```

This assumes inventory records belong exclusively to their warehouse. The catalogue product remains independent.

## 12. Solved interview exercise: Constructor injection

```java
class OrderService {
    private final PaymentGateway gateway;
    OrderService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
class Order {
    private final List<OrderItem> items;
    Order(List<OrderItem> items) {
        this.items = new ArrayList<>(items);
    }
}
```

The first relationship is association because the gateway is shared and survives independently. The second is composition only if the domain enforces exclusive item ownership and lifecycle control. Copying a list is shallow and does not establish exclusive ownership of its elements. `private final` prevents reference reassignment, not mutation of the referenced object.

## 13. Last-minute revision: Decision framework

```text
Does A extend B as a valid subtype?
  Yes -> Generalization
  No  -> Does A implement B's interface?
           Yes -> Realization
           No  -> Is there only usage, no structural link?
                    Yes -> Dependency
                    No  -> Is there a whole-part relationship?
                             No  -> Association
                             Yes -> Exclusive ownership and lifecycle control?
                                      Yes -> Composition
                                      No  -> Aggregation or association
```

| Question | Decision |
|---|---|
| Is it a behavioural IS-A relationship? | Generalization; verify LSP |
| Does it implement a contract? | Realization |
| Does it only use another type? | Dependency |
| Does it retain a structural link? | Association |
| Is it a shared whole-part relationship? | Aggregation or association |
| Does it exclusively own its parts? | Composition |
| Do independent algorithms vary? | Object composition and Strategy |
| Do optional behaviours wrap a collaborator? | Object composition and Decorator |

## 14. Last-minute revision: Interview traps

| Statement | Answer |
|---|---|
| Every HAS-A relationship is composition | False |
| Constructor injection guarantees composition | False |
| A private final field guarantees immutability | False |
| A shallow list copy guarantees exclusive ownership | False |
| One-to-many implies aggregation | False |
| Composition triggers immediate garbage collection | False |
| Composition automatically enables database cascade deletion | False |
| Implementing an interface is UML generalization | False; realization |
| A retained collaborator is only a temporary dependency | False; association is more precise |
| Composition is always preferable to inheritance | False; choose based on behavioural contract and requirements |

## 15. Interview-ready answer

Association represents a structural relationship between objects. Aggregation represents a shared whole-part relationship with independent parts. Composition represents exclusive whole-part ownership and lifecycle control. Dependency represents reliance on another type. Generalization models subtype inheritance, while realization models implementation of an interface contract.

I choose relationships based on business semantics rather than Java syntax. I prefer object composition when combining independently varying capabilities and inheritance when there is a valid behavioural subtype relationship. Constructor injection alone does not imply UML composition.

## 16. Personal revision priorities

Remember that class implementation of an interface is realization in UML, not generalization. Distinguish temporary usage from a retained structural association. For composition, check both exclusive ownership and lifecycle control rather than relying on the presence of a field.

The Java examples are independent teaching snippets. Imports and some domain types are omitted. They are not a single compiled application. Mermaid diagrams are accompanied by ASCII notation for portability.

# Lesson 7 - Advanced Java OOP

Target: Senior Java developer and software architect interviews. Examples use Java 17 unless otherwise stated.

## 1. Identity, equality and hashing

Reference identity (`==`) asks whether two references point to the same object. Logical equality (`equals`) asks whether two objects are equivalent under their class contract. The default `Object.equals` uses identity.

```java
final class Employee {
    private final int id;
    private String name;
    Employee(int id, String name) { this.id = id; this.name = name; }
    void setName(String name) { this.name = name; }
    @Override public boolean equals(Object obj) {
        return obj instanceof Employee other && id == other.id;
    }
    @Override public int hashCode() { return Integer.hashCode(id); }
}
```

This design assumes employee ID is stable and uniquely identifies an employee. Name changes do not change identity.

| Rule | Meaning |
| --- | --- |
| Reflexive | `a.equals(a)` is true |
| Symmetric | If A equals B, B equals A |
| Transitive | If A equals B and B equals C, A equals C |
| Consistent | Equality stays consistent while relevant state is unchanged |
| Null | `a.equals(null)` is false |
| Hash contract | Equal objects must have equal hashes; unequal objects may collide |

```text
Key -> hashCode() -> bucket -> hash/equality checks -> matching entry
```

Hashing narrows the search. Equality confirms a match. A bucket collision does not necessarily mean identical full hash codes. Override both methods consistently. Avoid mutable equality fields in hash-based collection keys.

### Solved interview exercise

Assume the original Employee implementation compares both ID and name in `equals` and `hashCode`.

```java
Employee e1 = new Employee(101, "Shriram");
Employee e2 = new Employee(101, "Shriram");
Set<Employee> employees = new HashSet<>();
employees.add(e1); // true
employees.add(e2); // false
System.out.println(employees.size()); // 1
e1.setName("Ram");
System.out.println(employees.contains(e1)); // false under stated hash change
System.out.println(employees.remove(e1)); // false
System.out.println(employees.size()); // 1
```

The second insertion is rejected because the objects are logically equal. The first object remains stored under its original hash. Mutation of equality-relevant state makes collection behavior unspecified by the general contract. The shown results assume standard HashSet behavior and a changed computed hash. With ID-only equality, lookup and removal succeed and final size is zero.

## 2. Generics and variance

Generics provide compile-time type safety and reusable APIs. `List<Dog>` is not a subtype of `List<Animal>` even when Dog extends Animal. Otherwise a caller could insert a Cat into a list of dogs.

```java
<T extends Animal> void feedAnimals(List<T> animals) {
    for (T animal : animals) animal.eat();
}
// Simpler when the specific type need not be preserved:
void feedAnimalsWildcard(List<? extends Animal> animals) {
    for (Animal animal : animals) animal.eat();
}
```

An unbounded `T` cannot guarantee `eat()` exists. Declare the bound once, not as `List<T extends Animal>`.

| Declaration | Accepted element types | Safe read | Safe non-null insertion |
| --- | --- | --- | --- |
| `List<Animal>` | Animal | Animal | Animal and subtypes |
| `List<? extends Animal>` | Animal or subtype | Animal | None directly |
| `List<? super Dog>` | Dog or supertype | Object | Dog and subtypes |
| `List<?>` | Any reference type | Object | None directly |

Wildcards do not make collections immutable. Removing, clearing and adding null can compile, but runtime support depends on the collection.

### PECS: Producer Extends, Consumer Super

```java
<T extends Animal> void copyAnimals(
        List<? extends T> source, List<? super T> destination) {
    for (T animal : source) destination.add(animal);
}
```

```text
Source (? extends T) -> T -> Destination (? super T)
       produces                  consumes
```

| Source | Destination | Valid? |
| --- | --- | --- |
| Dog | Animal | Yes |
| Cat | Animal | Yes |
| Dog | Object | Yes |
| Animal | Object | Yes |
| Cat | Dog | No |
| String | Object | No, violates bound |

A named type parameter connects input and output types. For example, `<T extends Animal> T first(List<T> list)` preserves the specific return type. `Collections.copy(dest, src)` uses PECS but replaces existing destination elements rather than appending.

### Solved PECS exercise

```java
T animal = source.get(0);             // A: compiles
destination.add(animal);             // B: compiles
source.add(animal);                  // C: fails
T result = destination.get(0);       // D: fails
Object result2 = destination.get(0); // E: compiles
```

C fails because the source has an unknown captured subtype of T. D fails because the destination may contain other objects. Reading a value from the source into T does not preserve its captured type.

## 3. Type erasure - Practical essentials

The compiler checks generic types, erases type variables to their leftmost bound, inserts casts where needed and may generate bridge methods to preserve overriding. `Box<String>` and `Box<Integer>` share a runtime class. Generic declaration metadata can remain available through reflection.

| Declaration | Erasure |
| --- | --- |
| `<T>` | Object |
| `<T extends Animal>` | Animal |
| `<T extends Animal & Serializable>` | Animal |

`new T()`, `new T[10]`, `T.class` and `List<int>` are invalid. Use wrapper types, factories or explicit class tokens as appropriate. `obj instanceof List<?>` is valid, while checking an arbitrary Object against `List<String>` is not. Overloads `process(List<String>)` and `process(List<Integer>)` clash after erasure.

Jackson example:

```java
List<Employee> employees = mapper.readValue(json,
    new TypeReference<List<Employee>>() {});
```

The anonymous subclass captures generic declaration information. `List.class` alone does not identify Employee as the element type. Bridge method internals are intentionally deferred in favor of practical design.

## 4. Entities, value objects and DTOs

| Object | Meaning | Typical Java representation |
| --- | --- | --- |
| Customer, Order | Stable identity and business lifecycle | Encapsulated class |
| Money, Address | Domain value, equality by attributes | Immutable record or class |
| CreateOrderRequest, OrderResponse | Boundary data transfer | Record DTO |
| OrderCreatedEvent | Snapshot of a fact that happened | Immutable record payload |

Entities can also be immutable. Records are not automatically deeply immutable and are not restricted to DTOs. Domain value objects may contain validation and behavior.

```java
record Money(long amount, String currency) {
    public Money {
        if (amount < 0) throw new IllegalArgumentException();
        Objects.requireNonNull(currency);
    }
    Money add(Money other) {
        if (!currency.equals(other.currency())) throw new IllegalArgumentException();
        return new Money(Math.addExact(amount, other.amount()), currency);
    }
}
```

Use minor currency units and explicit rounding rules in production. Immutable operations return new values. Immutability helps safe sharing but does not make the whole application thread-safe.

### Records and defensive copying

```java
record Employee(int id, List<String> skills) {
    public Employee { skills = List.copyOf(skills); }
}
```

Records generate component-based equality, hashing, accessors and a canonical constructor by default. Two records with identical components are equal but have different reference identities. Records are implicitly final and can implement interfaces, not extend another class. Equality can be customized but must preserve its contract.

Without `List.copyOf`, mutating the original skills list changes the record's observable state and potentially its hash. The copy protects the collection structure, not mutable elements. Deep immutability requires immutable elements or defensive copies of those elements. `List.copyOf` rejects null elements.

## 5. Enums, sealed types and nested classes

```java
sealed interface PaymentResult permits Success, Failure, Pending {}
record Success(String transactionId) implements PaymentResult {}
record Failure(String errorCode) implements PaymentResult {}
record Pending(Duration retryAfter) implements PaymentResult {}
```

Sealed types restrict direct subtypes (Java 17). Records are valid implementations of sealed interfaces. Java 21 supports exhaustive pattern matching in switch for this closed hierarchy. A non-sealed permitted subtype can reopen its branch.

```java
enum OrderStatus {
    CREATED, PAID, SHIPPED, DELIVERED, CANCELLED;
    boolean canTransitionTo(OrderStatus next) {
        return switch (this) {
            case CREATED -> next == PAID || next == CANCELLED;
            case PAID -> next == SHIPPED || next == CANCELLED;
            case SHIPPED -> next == DELIVERED;
            case DELIVERED, CANCELLED -> false;
        };
    }
}
```

```text
CREATED -> PAID -> SHIPPED -> DELIVERED
   |         |
   +---------+----> CANCELLED
```

The Order entity must enforce the transition and any additional business preconditions. A status enum alone does not prevent invalid transitions. Refund and cancellation workflows may require additional domain operations.

| Requirement | Choose |
| --- | --- |
| Fixed states or categories | Enum |
| Closed variants with different data | Sealed interface and records |
| Open provider or strategy extension | Ordinary interface |
| No subclassing | Final class |
| Builder or scoped helper | Static nested class |
| Helper tied to enclosing instance | Inner class |
| One-off implementation | Anonymous class or lambda where applicable |

Payment modelling exercise: PaymentStatus is an enum, PaymentResult is a sealed interface, PaymentProcessor is an ordinary interface, Payment is an entity class, PaymentRequest is a record DTO, and Money is a record value object.

## 6. Functional interfaces and behavioral composition

A functional interface has one abstract method contract (excluding public Object methods); default and static methods are allowed. A lambda supplies an implementation of that contract.

| Interface | Method | Purpose |
| --- | --- | --- |
| `Predicate<T>` | test | Boolean condition |
| `Function<T,R>` | apply | Transform T into R |
| `Consumer<T>` | accept | Perform operation without return value |
| `Supplier<T>` | get | Produce value without input |
| `UnaryOperator<T>` | apply | Transform T into T |
| `BiFunction<T,U,R>` | apply | Combine two inputs |

```java
Predicate<Order> amount = o -> o.getAmount() >= 1000;
Predicate<Order> paid = o -> o.getStatus() == OrderStatus.PAID;
Predicate<Order> eligible = amount.and(paid);
```

`and` and `or` short-circuit. `negate` reverses the result. `f.andThen(g)` executes f then g, while `f.compose(g)` executes g then f. Lambdas can capture mutable references and are not automatically thread-safe.

| Scenario | Preferred design |
| --- | --- |
| Flat 10% discount | Lambda |
| External payment SDK | Domain interface and concrete adapter |
| Filter expensive orders | Predicate |
| Convert Order to OrderResponse | Function or mapper |
| Independent boolean validations | Composable predicates or specifications |
| Detailed validation failures | Validator returning structured errors |

```java
record ValidationError(String code, String message, String field) {}
interface PaymentValidator {
    List<ValidationError> validate(Payment payment);
}
```

A boolean predicate cannot communicate detailed failures. Introduce a domain interface when an actual boundary or extension point warrants it, not for every concrete validator.

## 7. Last-minute interview revision framework

| Question | Decision |
| --- | --- |
| Does the object have stable identity and lifecycle? | Entity |
| Is equality determined by attributes? | Value object |
| Does data cross an API or event boundary? | DTO or event payload |
| Can a hash-relevant field change? | Redesign key or stabilize equality |
| Does a generic parameter produce values? | `? extends T` |
| Does it consume values? | `? super T` |
| Must input and output types be connected? | Named type parameter |
| Are variants fixed constants? | Enum |
| Are variants closed with distinct payloads? | Sealed interface |
| Is behavior open to future implementations? | Ordinary interface |
| Is behavior simple and interchangeable? | Lambda or functional interface |
| Are rules complex or dependent on external systems? | Named implementation |

Personal revision priorities: HashSet rejects logically equal objects, wildcard sources cannot accept arbitrary T values, records are shallowly immutable, and records implement sealed interfaces rather than extend sealed classes. Prefer practical design decisions over compiler trivia. See the separate parking lot case study for the final applied assessment.

Examples are independent teaching snippets, not a compiled application.

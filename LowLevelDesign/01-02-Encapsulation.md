# Lesson 2: Encapsulation

## Mental model

Encapsulation combines state and behaviour and controls access through a public API. Data hiding restricts visibility. Behavioural encapsulation protects valid state and valid transitions.

## Interview-ready explanation (30-45 seconds)

Encapsulation is an object-oriented programming principle that combines the state and behaviour of an object and controls how its internal state is accessed and modified. In Java, state is represented by fields, while behaviour is represented by methods. We restrict direct access to internal state and expose well-defined public methods through which external consumers can interact with the object. This allows the object to enforce its business rules, protect its invariants and ensure that only valid state transitions take place.

### Mental model diagram

```text
             External consumer
                     |
                     v
+------------------------------------------+
|              Object boundary             |
|                                          |
|   +----------------------------------+   |
|   | Public methods (behaviour)        |   |
|   +----------------+-----------------+   |
|                    v                     |
|   +----------------------------------+   |
|   | Business rule validation          |   |
|   | Protect invariants                |   |
|   +----------------+-----------------+   |
|                    v                     |
|   +----------------------------------+   |
|   | Private fields (state)            |   |
|   +----------------------------------+   |
+------------------------------------------+
```

### Five keywords to remember

| Keyword          | Meaning                                      |
| ---------------- | -------------------------------------------- |
| State            | What the object knows (fields).              |
| Behaviour        | What the object does (methods).              |
| Data hiding      | Restrict direct access to internal state.    |
| Invariants       | Conditions that must remain true.            |
| State transitions | Rules governing how state can change.       |

### Supporting example: Bank account

```java
public class BankAccount {
    private long balance;
    public void withdraw(long amount) {
        if (amount <= 0 || amount > balance) {
            throw new IllegalArgumentException("Invalid withdrawal");
        }
        balance -= amount;
    }
}
```

- State: `balance` stores the current account balance.
- Behaviour: `withdraw()` represents a meaningful business operation.
- Data hiding: `private balance` prevents direct external field access.
- Invariant: The balance must never become negative.
- State transition: A withdrawal must have a positive amount and sufficient funds. An invalid withdrawal leaves the balance unchanged.

For example, given a balance of 5000, withdrawing 1000 leaves 4000. Attempting to withdraw 6000 instead is rejected and leaves the original balance unchanged. The code is illustrative: it starts with a zero balance and omits funding operations. Assume no overdraft facility and single-threaded execution. Encapsulation alone does not guarantee thread safety.

### Important wording for interviews

Say "hide internal state and expose controlled behaviour through public methods" rather than "hide data and expose it through getters and setters". Returning internal mutable data can break encapsulation even when fields are private. Expose meaningful operations rather than unrestricted access to the internal representation.

## Inventory example

```java
class Product {
    private int stock;
    public Product(int stock) {
        if (stock < 0) throw new IllegalArgumentException();
        this.stock = stock;
    }
    public void purchase(int quantity) {
        if (quantity <= 0 || quantity > stock)
            throw new IllegalArgumentException();
        stock -= quantity;
    }
    public void restock(int quantity) {
        if (quantity <= 0) throw new IllegalArgumentException();
        stock = Math.addExact(stock, quantity);
    }
    public int getStock() { return stock; }
}
```

A validated generic setter can prevent negative stock but cannot distinguish purchases from restocking. A negative purchase could increase stock if the caller calculates the new quantity. Tell, Don't Ask means invoking meaningful behaviour instead of manipulating an object's state externally.

## State transitions

```text
CREATED -> PAID -> SHIPPED -> DELIVERED
    |        |
    +--------+-> CANCELLED
```

A generic status setter can skip required transitions. Expose `pay()`, `ship()` and `cancel()` with appropriate validation. Cancellation after payment also requires refund handling.

## Reference leakage

`private` restricts field access. `final` prevents reference reassignment, not mutation of the referenced object. Returning a mutable internal list exposes the same object to callers and bypasses validation.

| Getter | Caller can change list | Reflects source changes | Shares elements |
| --- | --- | --- | --- |
| `return items` | Yes | Yes | Yes |
| `new ArrayList<>(items)` | Yes | No | Yes |
| `Collections.unmodifiableList(items)` | No | Yes | Yes |
| `List.copyOf(items)` | No | No | Yes |

A shallow copy separates containers but shares elements. A deep defensive copy isolates relevant mutable nested state. Immutable elements can be shared safely. Copy both incoming and outgoing mutable references when ownership requires isolation.

## Immutable records

```java
record Order(String orderId, List<String> products) {
    public Order {
        products = List.copyOf(products);
    }
}
```

Records are shallowly immutable by default. The constructor above protects list membership and strings are immutable. For mutable elements, copy them or use immutable value objects. `List.copyOf()` rejects null elements. `List.of(products)` treats a list argument as one element and produces a nested list when inferred without a conflicting target type.

## Interview questions and answers

| Question | Answer |
| --- | --- |
| Does `final` make a list immutable? | No, its reference cannot be reassigned. |
| Can a getter bypass a validated add method? | Yes, if it returns the mutable internal list. |
| Does `List.copyOf()` deep copy elements? | No. |
| Does an unmodifiable view reflect later source changes? | Yes. |
| Does encapsulation guarantee thread safety? | No. |

Consider a cart that copies an incoming list using `new ArrayList<>(items)` and returns `List.copyOf(items)`. Assume mutable `CartItem` elements.

| Operation | Effect |
| --- | --- |
| `items.clear()` | External list cleared, internal list unaffected. |
| `item.setQuantity(100)` | Shared internal item changes. |
| `cart.getItems().get(0).setQuantity(500)` | Shared internal item changes. |
| `cart.getItems().clear()` | Throws `UnsupportedOperationException`. |

Fix by copying mutable elements at both boundaries or using immutable elements. Validate constructor invariants as well as mutation methods.

## Trade-offs and concurrency

Returning a reference or creating an unmodifiable view typically costs $O(1)$. Copying a list typically costs $O(n)$ time and space. `List.copyOf()` can reuse suitable unmodifiable lists. Deep copy cost depends on the object graph.

Two concurrent purchases can both pass stock validation before either updates stock. Protect the entire check-and-update operation with appropriate concurrency control. Database-backed inventory requires coordination at the persistence boundary as well.

## Interview-ready summary

Encapsulation is not getters and setters. Expose meaningful operations, protect invariants, avoid leaking mutable references, and distinguish state protection from thread safety.

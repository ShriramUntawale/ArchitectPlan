# Lesson 1: Classes, Objects and Invariants

## Core concepts

A class defines a type. An object is an instance with state, behaviour and identity. Object-oriented design assigns responsibilities to objects that own the relevant state.

| Concept | Example |
| --- | --- |
| State | Account balance |
| Behaviour | Withdraw money |
| Identity | Account number |
| Invariant | Balance cannot be negative when overdrafts are prohibited |

## Behaviour-oriented design

Avoid exposing mutable fields or making every caller enforce the same rules. The object should validate its own state transitions.

```java
class BankAccount {
    private long balance;
    public BankAccount(long balance) {
        if (balance < 0) throw new IllegalArgumentException();
        this.balance = balance;
    }
    public void withdraw(long amount) {
        if (amount <= 0 || amount > balance)
            throw new IllegalArgumentException();
        balance -= amount;
    }
}
```

```text
Caller -> withdraw(amount) -> Validate -> Update private balance
```

## Domain modelling

Entities have domain identity, such as an order ID. Value objects are identified by their values, such as an amount and currency. Prefer immutable value objects. Two accounts with equal balances are not necessarily the same entity.

## Interview scenarios

| Scenario | Invariant |
| --- | --- |
| Parking spot | At most one occupying vehicle |
| Inventory | Non-negative available stock |
| Movie booking | At most one confirmed booking per seat and show |
| Elevator | No movement while doors are open |

Question: Why is a private quantity field with a public setter insufficient? Answer: Callers still determine state transitions and can bypass operation-specific rules. Expose purchase and restock operations instead.

## Revision takeaway

Identify the owner of state, define its invariants, and expose meaningful behaviour. Encapsulation alone does not guarantee thread safety. The examples assume single-threaded execution.

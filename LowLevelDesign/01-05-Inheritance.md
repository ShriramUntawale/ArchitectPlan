# Lesson 5 - Inheritance

Module 1: Object-Oriented Programming | Java 17 | Senior developer and architect interview revision

## 1. Definition and mental model

Inheritance allows a subclass to inherit accessible members of a superclass, specialize behaviour and establish a subtype relationship. It enables implementation reuse and runtime polymorphism. Inherit because of a valid behavioural relationship, not merely because of shared code.

```java
class Vehicle {
    public void start() { System.out.println("Started"); }
}
class Car extends Vehicle {
    public void openBoot() { System.out.println("Opened"); }
}
```

```text
Vehicle (start)
   ^
   | IS-A
  Car (start, openBoot)
```

## 2. Java inheritance rules

| Type | Example | Supported |
| --- | --- | --- |
| Single | B extends A | Yes |
| Multilevel | C extends B extends A | Yes |
| Hierarchical | B and C extend A | Yes |
| Multiple class inheritance | C extends A and B | No |
| Multiple interface inheritance | C implements A, B | Yes |

| Member | Rule |
| --- | --- |
| Public | Inherited, subject to hiding and overriding |
| Protected | Inherited, subject to protected access rules |
| Package-private | Subject to package and inheritance rules |
| Private | Not inherited as members, but superclass instance state still exists |
| Constructor | Not inherited |
| Final method | Cannot be overridden |
| Static class method | Can be inherited and hidden, not overridden |
| Abstract method | Concrete subtype must provide or inherit an implementation |

Java avoids multiple class inheritance. Conflicting unrelated interface default methods require explicit resolution. Class methods generally take precedence over interface defaults, and more specific interface defaults take precedence over less specific ones.

## 3. Constructor chaining and initialization

```java
class Parent {
    Parent() { System.out.println("Parent"); }
}
class Child extends Parent {
    Child() { System.out.println("Child"); }
}
// new Child() prints Parent, then Child.
```

For a straightforward Java 17 hierarchy, initialization follows this order:

```text
Parent static initialization (once, if needed)
    -> Child static initialization (once, if needed)
    -> Allocate object and default-initialize instance fields
    -> Parent instance field initializers and blocks
    -> Parent constructor body
    -> Child instance field initializers and blocks
    -> Child constructor body
```

Instance initializers run in textual order within each class. Constructor delegation with `this()` can add constructor bodies to this sequence.

| Keyword | Purpose |
| --- | --- |
| `this()` | Delegate to another constructor in the same class |
| `super()` | Invoke a superclass constructor |
| `this.field` | Access a field on the current object |
| `super.field` | Access an accessible superclass field |
| `super.method()` | Invoke a superclass implementation |

In Java 17, an explicit constructor invocation must be first. If neither `this()` nor `super()` is supplied, the compiler inserts `super()`. If no accessible no-argument superclass constructor exists, explicitly invoke a suitable constructor (directly or through constructor delegation). Newer Java versions support restricted constructor prologues, so the first-statement rule is version-specific.

### Constructor interview trap

```java
class Parent {
    Parent() { display(); }
    void display() {}
}
class Child extends Parent {
    private String name = "Shriram";
    @Override void display() { System.out.println(name); }
}
// new Child() prints null.
```

Dynamic dispatch invokes `Child.display()` before the child field initializer executes. The field still has its default value, `null`. Avoid invoking overridable methods from constructors.

## 4. Behavioural subtyping and LSP

The Liskov Substitution Principle (LSP) requires a subtype to preserve the observable guarantees of its parent contract. A subtype must not strengthen preconditions, weaken postconditions or break parent invariants. A real-world IS-A relationship alone is insufficient.

### Bird and penguin

If `Bird.fly()` promises flight, a `Penguin` implementation that always throws `UnsupportedOperationException` violates that contract. Separate the capability instead.

```java
abstract class Bird { public void eat() {} }
interface Flyable { void fly(); }
class Sparrow extends Bird implements Flyable {
    public void fly() { /* flight logic */ }
}
class Penguin extends Bird {}
```

### Fixed deposit account

Suppose `BankAccount.withdraw()` guarantees withdrawal whenever the amount is valid and funds are sufficient. A fixed deposit account that refuses withdrawal before maturity strengthens the precondition and violates LSP.

```java
interface Depositable { void deposit(long amount); }
interface Withdrawable { void withdraw(long amount); }
interface Redeemable { long redeem(); }
abstract class BankAccount {
    private long balance;
    public long getBalance() { return balance; }
    // Controlled balance mutation omitted.
}
```

```text
BankAccount (getBalance)
    +-- SavingsAccount      implements Depositable, Withdrawable
    +-- CurrentAccount      implements Depositable, Withdrawable
    +-- FixedDepositAccount implements Depositable, Redeemable
```

The fixed deposit must not implement `Withdrawable` under the original unrestricted withdrawal contract. Moving an unsupported operation into an interface does not fix LSP. The redemption contract can explicitly permit maturity restrictions. The deposit contract must also accommodate the fixed deposit's deposit rules. These are design skeletons, not production banking implementations.

### Rectangle and square

A mutable rectangle promises independent width and height changes. A square requires both dimensions to remain equal. Overriding both setters to preserve equality breaks the rectangle's postconditions.

```java
void resize(Rectangle rectangle) {
    rectangle.setWidth(5);
    rectangle.setHeight(10);
    assert rectangle.getArea() == 50;
}
```

| Object | After setWidth(5) | After setHeight(10) | Area |
| --- | --- | --- | --- |
| Rectangle | Width 5 | Width 5, height 10 | 50 |
| Square | Both sides 5 | Both sides 10 | 100 |

The square violates the independent mutation contract. Java assertions require `-ea` to execute. A common read-only abstraction avoids the conflict.

```java
interface Shape { long getArea(); }
record Rectangle(int width, int height) implements Shape {
    public long getArea() { return (long) width * height; }
}
record Square(int side) implements Shape {
    public long getArea() { return (long) side * side; }
}
```

These immutable examples omit dimension validation. Square inheritance is not universally invalid. An immutable rectangle contract without independent mutation may permit it.

## 5. Inheritance versus composition

A car is not an engine. It has an engine. Do not extend an unrelated class to reuse its methods.

```java
class Car {
    private final Engine engine;
    Car(Engine engine) { this.engine = engine; }
    public void start() { engine.start(); }
}
```

```text
Inheritance: Car --IS-A--> Vehicle
Composition: Car --HAS-A--> Engine
```

| Dimension | Inheritance | Composition |
| --- | --- | --- |
| Relationship | IS-A | HAS-A |
| Reuse | Inherited implementation | Delegation |
| Coupling | Often tighter | Often looser |
| Flexibility | Fixed superclass hierarchy | Configurable collaborators |
| Encapsulation | May expose superclass internals | Can isolate collaborator internals |
| Purpose | Behavioural specialization | Combine capabilities |

Composition here means object collaboration in the general design sense. Strict UML composition also implies ownership and lifecycle constraints, which a field alone does not establish.

## 6. Fragile base class problem

A subclass can break when the superclass implementation changes, even when its public contract stays unchanged.

```java
class CountingSet<E> extends java.util.HashSet<E> {
    private int count;
    @Override public boolean add(E e) {
        count++;
        return super.add(e);
    }
    @Override public boolean addAll(java.util.Collection<? extends E> c) {
        count += c.size();
        return super.addAll(c);
    }
    public int getCount() { return count; }
}
```

For three distinct elements, the inherited `addAll()` calls the overridden `add()` for each element in the usual Java implementation.

```text
CountingSet.addAll(3 elements) -> count = 3
    -> super.addAll()
        -> CountingSet.add() -> count = 4
        -> CountingSet.add() -> count = 5
        -> CountingSet.add() -> count = 6
```

Expected insertion attempts: 3. Actual counter: 6. The subclass relies on superclass self-use details. A wrapper can control counting independently.

```java
class CountingSet<E> {
    private final java.util.Set<E> delegate = new java.util.HashSet<>();
    private int count;
    public boolean add(E e) {
        count++;
        return delegate.add(e);
    }
    public boolean addAll(java.util.Collection<? extends E> c) {
        count += c.size();
        return delegate.addAll(c);
    }
    public int getCount() { return count; }
}
```

This wrapper counts insertion attempts, not successful distinct insertions. It exposes only the shown operations and is not a full `Set` implementation. Define counting semantics explicitly if duplicates or failures matter.

## 7. Controlling inheritance

| Keyword | Purpose |
| --- | --- |
| `extends` | Establish class or interface inheritance |
| `implements` | Implement an interface contract |
| `abstract` | Define a class that cannot be directly instantiated |
| `final` | Prevent class extension or method overriding |
| `sealed` | Restrict permitted direct subtypes |
| `permits` | List permitted direct subtypes |
| `non-sealed` | Reopen a branch of a sealed hierarchy |

```java
sealed interface Payment permits CardPayment, UpiPayment {}
final class CardPayment implements Payment {}
final class UpiPayment implements Payment {}
```

Sealed classes and interfaces became permanent in Java 17. Permitted direct subtypes must declare an appropriate `final`, `sealed` or `non-sealed` status (records are implicitly final). Module and package restrictions also apply.

## 8. Architectural decision table

| Requirement | Preferred approach |
| --- | --- |
| Genuine behavioural subtype | Inheritance |
| Shared capability | Interface |
| Shared state and mandatory workflow | Abstract class or composition |
| Fixed workflow with customizable steps | Template Method |
| Reuse unrelated functionality | Composition |
| Independently changing algorithms | Strategy |
| Add cross-cutting behaviour | Decorator |
| Isolate external technology | Adapter |
| Avoid duplicate code alone | Extract common logic or delegate |
| Subclass must disable parent operation | Redesign contract and segregate capabilities |
| Restrict domain variants | Sealed hierarchy |

## 9. Revision framework: Should I use inheritance?

1. Identify the parent contract, including preconditions, postconditions and invariants.
2. Verify that the child represents a genuine behavioural subtype.
3. Substitute the child into existing parent consumers and check their assumptions.
4. Check whether the superclass is designed for extension and protects its invariants.
5. Compare inheritance with delegation. Prefer composition when reuse is the only motivation.
6. Test the shared contract against every subtype.

```text
Valid IS-A relationship?
    No -> Composition or independent class
    Yes -> Can child honour the parent contract?
             No -> Redesign abstraction / segregate capabilities
             Yes -> Is parent designed for extension?
                      No -> Prefer delegation
                      Yes -> Consider inheritance
```

## 10. Interview-ready answer

Inheritance is an OOP mechanism that allows a subclass to inherit accessible members from a superclass, specialize behaviour and establish a subtype relationship. It enables implementation reuse and runtime polymorphism. I use inheritance when there is a genuine IS-A relationship and the subtype preserves the parent's behavioural contract, following LSP. When I only need to combine capabilities or reuse independent functionality, I prefer composition because it can reduce coupling and improve flexibility.

## 11. Last-minute interview questions

| Question | Answer |
| --- | --- |
| Are constructors inherited? | No. Constructor chaining initializes superclass state. |
| Can a subclass access private superclass fields directly? | No, in ordinary separate classes. Superclass state still exists. |
| Can a final method be overridden? | No. |
| Can an abstract class have a constructor? | Yes. |
| Can an abstract class have no abstract methods? | Yes. |
| Can Java extend multiple classes? | No. It supports multiple interface types. |
| What happens when a parent constructor calls an overridden method? | Dynamic dispatch may execute child behaviour before child initialization. |
| Is every real-world IS-A relationship valid inheritance? | No. The behavioural contract must hold. |
| Why does the fixed deposit violate LSP? | It rejects withdrawals promised by the parent contract. |
| Why does the mutable square violate LSP? | Its setters cannot preserve independent dimension changes. |
| What is the fragile base class problem? | Subclasses rely on superclass implementation details that may change. |
| When should composition be preferred? | When combining capabilities, delegating work or reusing unrelated functionality. |

## 12. Personal revision priorities

The banking and rectangle exercises demonstrate good understanding of behavioural subtyping. Remember that implementing a narrower capability interface is useful only when the subtype can honour its contract. Revisit constructor initialization and the fragile base class example before interviews.

References for deeper study: Java Language Specification, sections 8.1, 8.4, 8.8 and 12.5. Examples are illustrative and have not been compiled as a single application.

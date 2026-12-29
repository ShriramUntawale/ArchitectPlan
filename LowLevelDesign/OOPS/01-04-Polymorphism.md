# Lesson 4: Polymorphism in Java

Target: Senior Java developer and software architect interviews (Java 17+).

## Interview-ready answer

Polymorphism allows objects of different types to be accessed through a common type while providing their own implementations of the expected behaviour. Java commonly supports compile-time polymorphism through overloading and runtime polymorphism through overriding. The compiler selects a method signature using the compile-time receiver and argument types. Dynamic dispatch selects the overriding implementation using the actual receiver object. Abstraction defines what a consumer can do, while polymorphism enables different implementations of that behaviour. For example, a shipping strategy interface allows standard, express and international shipping to calculate costs differently. A registry can support new strategies without modifying the core workflow. For simple, stable rules, a switch may be preferable.

## Mental model and keywords

```text
ShippingService
       |
ShippingStrategy.calculateCost(shipment)
       |
       +-- StandardShipping
       +-- ExpressShipping
       +-- InternationalShipping
```

| Concept | Purpose |
|---|---|
| Encapsulation | Protect state and invariants |
| Abstraction | Expose essential behaviour, hide mechanism |
| Polymorphism | Execute interchangeable behaviour through a common type |
| Inheritance | Establish a subtype relationship and potentially reuse implementation |
| Dynamic dispatch | Select an overriding instance method at runtime |
| Substitutability | Preserve the behavioural contract (LSP) |

An object does not change its class when assigned to a different reference. A reference can point to different compatible objects. Generics also provide parametric polymorphism, beyond the traditional interview categories of overloading and overriding.

## The five-step revision framework

1. Identify the compile-time type of the receiver expression. This determines the accessible candidate methods.
2. Identify the compile-time types of argument expressions, including explicit casts.
3. Select the applicable signature using conversion phases and the most-specific-method rule. Stop if compilation fails.
4. Evaluate receiver and arguments at runtime. Check casts for compatibility and check for a null receiver when invoking an instance method.
5. Execute the selected signature. For ordinary virtual instance methods, dispatch to the actual receiver's overriding implementation. Static methods and fields do not use dynamic dispatch.

```text
Receiver expression type --> Available methods
Argument expression types --> Applicable overloads
                              |
                         Selected signature
                              |
                     Runtime cast validation
                              |
Actual receiver class ------> Overriding implementation
```

Runtime dispatch never repeats overload resolution. Casting changes an expression's compile-time type, not the actual object.

## Worked example: receiver versus argument

```java
class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}
class Parent {
    public void process(Animal a) {
        System.out.println("Parent Animal");
    }
    static void identify() { System.out.println("Parent Static"); }
}
class Child extends Parent {
    @Override public void process(Animal a) {
        System.out.println("Child Animal");
    }
    public void process(Dog d) { System.out.println("Child Dog"); }
    static void identify() { System.out.println("Child Static"); }
}
```

```java
Parent p = new Child();
Animal animal = new Dog();
Parent q = null;
```

| Invocation | Receiver type | Argument type | Selected signature | Result |
|---|---|---|---|---|
| `p.process(animal)` | Parent | Animal | Parent.process(Animal) | Child Animal |
| `p.process((Dog) animal)` | Parent | Dog | Parent.process(Animal) | Child Animal |
| `((Child) p).process(animal)` | Child | Animal | Child.process(Animal) | Child Animal |
| `((Child) p).process((Dog) animal)` | Child | Dog | Child.process(Dog) | Child Dog |
| `((Child) p).process(null)` | Child | null type | Child.process(Dog) | Child Dog |
| `((Child) p).process((Cat) animal)` | Child | Cat | Child.process(Animal) | ClassCastException |
| `p.identify()` | Parent | None | Parent.identify() | Parent Static |
| `q.identify()` | Parent | None | Parent.identify() | Parent Static |
| `q.process(animal)` | Parent | Animal | Parent.process(Animal) | NullPointerException |

For the second row, the compiler sees only Parent.process(Animal). Dog is assignable to Animal. At runtime the cast succeeds and Child.process(Animal) executes. Casting the argument does not expose a child-only overload. Only casting both receiver and argument selects process(Dog) in this example. If the actual receiver were Parent, casting it to Child would fail. Casting null to a reference type succeeds, but dereferencing a null receiver fails.

## Overloading and conversion phases

Overloading uses the same method name with different parameter types, counts or ordering. Return type, parameter names, access modifiers, static modifier and throws clauses alone cannot distinguish overloads.

| Phase | Allowed conversions |
|---|---|
| 1: strict fixed arity | Identity, primitive widening, reference widening |
| 2: loose fixed arity | Boxing, unboxing and permitted widening combinations |
| 3: variable arity | Pack arguments into a varargs array |

Stop at the first phase with applicable methods and select the most specific candidate there. Exact match, widening, boxing, varargs is a useful shortcut, not a complete rule. A varargs declaration can participate in phase 1 when passed an array or null. Widening can lose precision (long to float). Java permits boxing followed by reference widening and unboxing followed by primitive widening, but not primitive widening followed by boxing in ordinary invocation conversion.

```java
void process(long x) { System.out.println("long"); }
void process(Integer x) { System.out.println("Integer"); }
void process(Object x) { System.out.println("Object"); }
void process(int... x) { System.out.println("varargs"); }
```

| Call | Result | Why |
|---|---|---|
| `process(100)` | long | Widening before boxing |
| `process(Integer.valueOf(100))` | Integer | Exact reference match |
| `process(100L)` | long | Exact primitive match |
| `process(100, 200)` | varargs | Phase 3 |
| `process()` | varargs | Empty array |
| `process(null)` | Compilation error | Integer and int[] are unrelated |
| `process((Object) 100)` | Object | Compile-time Object |
| `process((int[]) null)` | varargs | Fixed arity, null array |

If the varargs body accesses `x.length`, an empty invocation returns length zero but a null array throws NullPointerException.

## Null and the most-specific method

```text
Object                 Object
  |                    /    \
Number              String  Integer
  |
Integer
(unique winner)      (ambiguous)
```

| Available parameter types | Call with null |
|---|---|
| Object, Number, Integer | Integer |
| Animal, Dog | Dog |
| Animal, Dog, Cat | Ambiguous |
| String, Integer | Ambiguous |
| Integer, int[] | Ambiguous |
| int, Integer | Integer |
| int only | Compilation error |

Null is not an Integer or Dog object. The compiler selects a reference parameter. An explicit cast such as `(Dog) null` resolves ambiguity. Adding an overload can break source compatibility.

## Overriding, static methods and fields

| Member | Selection |
|---|---|
| Overload | Compile-time receiver and argument types |
| Overridden instance method | Actual receiver class, after signature selection |
| Static method | Compile-time type (hiding) |
| Field | Compile-time type (hiding) |
| Private method | Not overridden |
| Final method | Cannot be overridden |
| Constructor | Not overridden |

```java
class Base {
    String name = "Base";
    static void identify() { System.out.println("Base static"); }
    void show() { System.out.println("Base instance"); }
}
class Derived extends Base {
    String name = "Derived";
    static void identify() { System.out.println("Derived static"); }
    @Override void show() { System.out.println("Derived instance"); }
}
```

`Base b = new Derived()` gives `b.name` = Base, `b.identify()` = Base static, and `b.show()` = Derived instance. Casting b to Derived selects the Derived field and static method. Both fields exist independently. A null reference can qualify a static call because the reference value is discarded, but the qualifier expression is still evaluated. Prefer class-qualified static calls.

## Advanced overriding rules

| Property | Allowed change |
|---|---|
| Reference return | Same or covariant subtype |
| Primitive return | Same type |
| Visibility | Same or wider |
| Checked exceptions | Same, narrower or removed |
| Unchecked exceptions | May introduce, change or remove |
| Parameters | Override-compatible signature |

Given `protected Number process() throws IOException` in a parent:

| Child declaration | Valid? | Reason |
|---|---|---|
| public Integer process() throws FileNotFoundException | Yes | All three checks pass |
| private Integer process() | No | Reduced visibility |
| public Object process() | No | Broader return |
| public Integer process() throws Exception | No | Broader checked exception |
| public Integer process() throws IllegalStateException | Yes | Unchecked exception |
| protected Number process() | Yes | Removes checked exception |

Check all three rules independently. Package-private methods must be inherited to override them. Private methods are separate declarations, not overrides. A covariant return is visible at compile time only through the appropriate receiver type: `Parent p = new Child()` still exposes the parent's return type. `List<Dog>` is not a subtype of `List<Animal>`. Compilation does not guarantee LSP: unexpected unchecked failures can violate a behavioural contract.

## Strategy pattern: shipping design

Each strategy owns its algorithm, validation and dependencies. The common contract must describe supported shipments, rejection semantics and the meaning of a returned cost. A standard strategy may reject shipments over 30 kg only if the contract permits strategy-specific eligibility restrictions.

```java
record Shipment(int weightKg, String destination) {}
interface ShippingStrategy {
    String supportedType();
    long calculateCost(Shipment shipment);
}
class StandardShipping implements ShippingStrategy {
    public String supportedType() { return "STANDARD"; }
    public long calculateCost(Shipment s) {
        validate(s);
        return 50L + 10L * s.weightKg();
    }
    private void validate(Shipment s) {
        if (s.weightKg() <= 0 || s.weightKg() > 30)
            throw new IllegalArgumentException("Invalid weight");
    }
}
```

Express charges 100 plus 20 per kg and validates location. International charges 500 plus 100 per kg plus customs, with an injected customs dependency. These illustrative prices use whole rupees and kilograms; production code needs precise units and money handling.

```java
@Service
class ShippingService {
    private final Map<String, ShippingStrategy> strategies;
    ShippingService(List<ShippingStrategy> implementations) {
        strategies = implementations.stream().collect(
            Collectors.toUnmodifiableMap(
                ShippingStrategy::supportedType, Function.identity()));
    }
    long calculateCost(String type, Shipment shipment) {
        var strategy = strategies.get(type);
        if (strategy == null)
            throw new IllegalArgumentException("Unsupported type");
        return strategy.calculateCost(shipment);
    }
}
```

Register each implementation as a Spring bean. Duplicate keys fail at startup. Adding a drone strategy requires registration but not a change to the core calculation. Imports and other strategies are omitted for clarity.

| Situation | Preferred design |
|---|---|
| Simple stable conditions | Switch or enum |
| Simple value mapping | Map |
| Independent algorithms or dependencies | Strategy |
| Caller already selects algorithm | Pass strategy object |
| One strategy per consumer | Constructor injection |
| Established extension mechanism | Registry |
| Speculative future variations | Avoid premature abstraction |

## JVM internals

| Instruction | Purpose |
|---|---|
| new | Allocate object |
| invokespecial | Constructor or super invocation |
| invokevirtual | Ordinary virtual class method |
| invokeinterface | Interface method |
| invokestatic | Static method |
| invokedynamic | Dynamically linked call site, e.g. lambdas |

```text
Source -> javac -> symbolic method reference in bytecode
                         |
                  JVM resolution and selection
                         |
                  Interpreter or JIT execution
```

HotSpot can use vtables for class dispatch and itables for interface dispatch. These are implementation techniques, not required JVM layouts. A child vtable can replace a display slot while retaining the inherited process slot. JIT type profiling, guarded inlining and devirtualization can optimize calls. Measure before sacrificing design quality.

```bash
javac Main.java
javap -c Main
javap -c Child
```

## Last-minute interview checklist

- Identify receiver type before looking at argument type.
- Resolve overloads before runtime dispatch.
- Treat null as ambiguous only when no unique most-specific candidate exists.
- Check varargs as an array in fixed-arity phases.
- Check casts against actual objects, not variable names.
- Distinguish fields and static methods from virtual methods.
- Check return type, visibility and checked exceptions independently.
- Preserve behavioural guarantees when adding strategies.
- Prefer a simple switch when extensibility does not justify indirection.

Final assessment: 7/8 on the last resolution exercise. Revision priorities are receiver versus argument casts, visibility and unchecked exceptions. The assessment is qualitative, not a standardized interview score.

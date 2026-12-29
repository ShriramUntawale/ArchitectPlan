# Parking Lot - Low-Level Design Case Study

Target: Senior developer and software architect interviews. This case study consolidates the original design, refinements and concurrency assessment from the OOP module.

## 1. Requirements and assumptions

- Support multiple floors and parking spots.
- Support motorcycles, cars and trucks with compatibility rules.
- Issue a ticket on entry and calculate fees on checkout.
- Support hourly and flat-rate pricing, with future pricing policies.
- Accept cash, card and UPI payments.
- Prevent double allocation and double closure.

Assume a spot holds one vehicle at a time, floors and spots belong to the lot, and vehicle-specific prices differ only by configured rates. Rates, rounding, cancellation, payment timeout and physical exit rules require business confirmation. The example uses started-hour billing and whole rupees for readability.

## 2. Original design and review

| Original proposal | Review |
| --- | --- |
| ParkingLot contains floors, floors contain spots | Correct ownership model |
| ParkingSpot record | Prefer entity class for changing occupancy |
| ParkingTicket record | Prefer entity class for lifecycle transitions |
| Vehicle enum | Rename to VehicleType; use a Vehicle record for registration and type |
| Hourly and flat-rate policy implementations | Good Strategy pattern |
| Separate MotorcycleFee, CarFee and TruckFee | Unnecessary if only rates differ |
| Payment interface and implementations | Good extension point |
| Policy, fee and payment registries | Keep policy and payment registries; remove redundant fee registry |
| Issue and close ticket operations | Good orchestration boundary |
| OPEN, PENDING, CLOSED states | Clarify pending as PAYMENT_PENDING; require confirmed payment |
| Synchronized reservation and PostgreSQL row locking | Correct direction; check and update must be atomic |

The key lesson is that different data does not necessarily justify different implementations. Different algorithms or independently evolving rules may justify a second strategy hierarchy.

## 3. Refined object model

| Component | Type | Responsibility |
| --- | --- | --- |
| ParkingLot | Entity class | Own floors |
| ParkingFloor | Entity class | Own and organize spots |
| ParkingSpot | Entity class | Enforce compatibility and occupancy |
| ParkingTicket | Entity class | Protect checkout and closure lifecycle |
| Vehicle | Record | Immutable registration and category snapshot |
| VehicleType | Enum | MOTORCYCLE, CAR, TRUCK |
| TicketStatus | Enum | OPEN, PAYMENT_PENDING, CLOSED |
| Money | Value object | Amount and currency |
| PricingPolicy | Interface | Calculate fees |
| HourlyPricing, FlatRatePricing | Implementations | Own pricing algorithms and rates |
| PaymentMethod | Interface | Execute payment with an explicit result contract |
| PaymentResult | Sealed interface | Success, failure or pending outcomes |
| ParkingService | Application service | Coordinate entry and checkout |
| TicketResponse | Record DTO | Expose ticket snapshot |

```mermaid
classDiagram
    ParkingLot "1" *-- "1..*" ParkingFloor
    ParkingFloor "1" *-- "1..*" ParkingSpot
    ParkingTicket --> ParkingSpot : references
    ParkingTicket --> Vehicle : snapshot
    ParkingService --> ParkingLot
    ParkingService --> PricingPolicy
    ParkingService --> PaymentMethod
    PricingPolicy <|.. HourlyPricing
    PricingPolicy <|.. FlatRatePricing
    PaymentMethod <|.. CashPayment
    PaymentMethod <|.. CardPayment
    PaymentMethod <|.. UpiPayment
```

```text
ParkingLot *-- ParkingFloor *-- ParkingSpot
                                    ^
                                    | references
ParkingService ----------------> ParkingTicket --> Vehicle
       |                              |
       |                              +--> TicketStatus
       +--> PricingPolicy <.. HourlyPricing / FlatRatePricing
       +--> PaymentMethod  <.. Cash / Card / UPI
```

`*--` represents composition (filled diamond at owner), `-->` represents navigable association, and `<|..` represents realization (dashed line with hollow triangle at interface). Service collaborators are associations when retained, not necessarily UML composition. Historical tickets reference spots without owning their lifecycle.

## 4. Domain invariants and encapsulation

| Invariant | Owner or enforcement boundary |
| --- | --- |
| Only compatible vehicles use a spot | ParkingSpot |
| At most one active ticket occupies a spot | ParkingSpot plus atomic storage operation |
| Only the owning ticket can release a spot | ParkingSpot |
| Fee is non-negative and uses correct currency | Money and PricingPolicy |
| Checkout begins only from OPEN | ParkingTicket |
| Closure requires confirmed payment | ParkingTicket and payment workflow |
| Ticket cannot close twice | ParkingTicket plus persistent concurrency control |
| Payment retries cannot duplicate charges | Payment workflow and provider idempotency |

```java
enum VehicleType { MOTORCYCLE, CAR, TRUCK }
record Vehicle(String registrationNumber, VehicleType type) {}
enum TicketStatus { OPEN, PAYMENT_PENDING, CLOSED }
```

A record can model immutable entity snapshots, but a mutable entity class is a natural fit for spot and ticket behavior here. Avoid public setters for occupancy or ticket status. Expose meaningful operations instead.

## 5. Pricing and payment strategies

```java
interface PricingPolicy {
    Money calculate(VehicleType type, Duration duration);
}
interface PaymentMethod {
    PaymentResult pay(PaymentRequest request);
}
```

| Vehicle | Hourly rate (INR) | Flat rate (INR) |
| --- | ---: | ---: |
| Motorcycle | 20 | 50 |
| Car | 50 | 150 |
| Truck | 100 | 300 |

For 150 minutes, started-hour billing charges three hours. A car costs INR 150 and a truck costs INR 300 under hourly pricing. Store rates in immutable configuration or a validated rate table. Hourly pricing multiplies the rounded duration by the configured vehicle rate. Flat pricing uses the configured session rate.

A record can implement a pricing policy if its configuration is immutable. Pass duration as an input to calculation rather than storing per-ticket duration in a shared strategy. Validate negative durations, missing rates, currency and rounding.

Use a registry such as `Map<String, PricingPolicy>` and `Map<String, PaymentMethod>` to resolve implementations. Spring can inject a list of strategies and build an immutable map using each strategy's supported key. Reject duplicate keys and unsupported types. Adding a strategy still requires registration/configuration and possibly API changes, but the core workflow need not change.

If truck pricing later introduces weight-based surcharges, consider a separate rule or strategy only when the additional behavior warrants it.

## 6. Entry and exit workflows

```text
Entry gate -> ParkingService -> find compatible candidate
                              -> atomically reserve spot
                              -> create ticket
                              -> commit -> issue ticket
```

Reserve the spot and persist the ticket in one transaction. If no compatible spot is available, reject entry or try another candidate. A repeated entry request should use a stable request identifier if duplicate requests are possible.

```text
OPEN -- calculate and freeze fee --> PAYMENT_PENDING
                                      |
                                      +-- failed/unknown: retry or reconcile
                                      |
                                      +-- confirmed payment --> CLOSED
```

The ticket remains pending when payment fails or is uncertain. A retry must not blindly create a new charge. Use a durable payment attempt and provider idempotency key. Reconcile ambiguous outcomes before starting a new attempt. Confirm the paid amount and currency against the frozen fee. Persist closure and spot release atomically where the domain permits immediate release. If physical departure must be confirmed, track it separately and release only after departure.

```text
Exit gate -> ParkingService -> initiate checkout / freeze fee
                             -> persist payment attempt
                             -> PaymentMethod (external call)
                             -> confirm or reconcile result
                             -> transaction: close ticket + release spot
```

Do not hold database row locks across external payment calls. Closing twice and charging twice are separate invariants. Use guarded state transitions and idempotent payment handling for both.

## 7. Concurrency - Single JVM

The original answer proposed synchronization around the availability check. Synchronizing only `isAvailable()` is insufficient because two threads can both observe availability before either reserves the spot.

```java
class ParkingSpot {
    private String occupiedBy;
    public synchronized boolean tryOccupy(String ticketId) {
        Objects.requireNonNull(ticketId);
        if (occupiedBy != null) return false;
        occupiedBy = ticketId;
        return true;
    }
    public synchronized void release(String ticketId) {
        if (occupiedBy == null || !occupiedBy.equals(ticketId))
            throw new IllegalStateException("Not the owning ticket");
        occupiedBy = null;
    }
}
```

Compatibility validation must also be enforced before successful reservation. This snippet focuses on occupancy. All callers must share the same spot instance and synchronization discipline. `synchronized` guarantees mutual exclusion, not arrival-order fairness.

```text
Gate A             Spot monitor             Gate B
  |--- acquire -------->|                      |
  |                     |<----- acquire -------|
  |--- reserve -------->|        waits         |
  |--- unlock --------->|                      |
  |                     |----- acquired ------>|
  |                     |<---- recheck --------|
  |                     |----- rejected ------>|
```

## 8. Concurrency - Multiple instances and PostgreSQL

JVM locks cannot coordinate separate processes. Use the shared database as the authority for allocation.

### Option A - Pessimistic row locking

```sql
BEGIN;
SELECT id, occupied_by_ticket_id, vehicle_type
FROM parking_spot
WHERE id = :spot_id
FOR UPDATE;
-- Application validates compatibility and availability while holding lock.
-- If unavailable, roll back or select another candidate.
UPDATE parking_spot
SET occupied_by_ticket_id = :ticket_id
WHERE id = :spot_id;
INSERT INTO parking_ticket (id, spot_id, status)
VALUES (:ticket_id, :spot_id, 'OPEN');
COMMIT;
```

Illustrative SQL assumes a schema permitting this insertion order (for example, no immediate foreign key from the spot to the new ticket). Adapt ordering or constraints to the actual schema. Under READ COMMITTED, the second transaction waits, acquires the lock and rechecks the current row. At stronger isolation levels, serialization failures may require retry. Keep transactions short. `FOR UPDATE SKIP LOCKED` can help select alternative available spots under contention but can skip temporarily locked candidates.

### Option B - Atomic conditional update

```sql
BEGIN;
UPDATE parking_spot
SET occupied_by_ticket_id = :ticket_id
WHERE id = :spot_id
  AND occupied_by_ticket_id IS NULL
  AND vehicle_type = :vehicle_type;
-- If affected rows = 1, insert ticket and commit.
-- If affected rows = 0, roll back or try another spot.
COMMIT;
```

The compatibility predicate here assumes exact type matching; replace it with the actual compatibility rule. PostgreSQL coordinates concurrent updates. Under READ COMMITTED, a competing update rechecks its predicate after the first transaction commits. Only one succeeds. Ticket insertion must be in the same transaction.

### Database constraints as defense in depth

```sql
CREATE UNIQUE INDEX one_active_ticket_per_spot
ON parking_ticket (spot_id)
WHERE status IN ('OPEN', 'PAYMENT_PENDING');
```

This partial unique index prevents two active tickets for a spot. It does not by itself guarantee consistency between the ticket and spot tables. Maintain both within the transaction or choose a single authoritative representation of occupancy. If physical departure is tracked separately, the active predicate must reflect that lifecycle.

| Mechanism | Best fit |
| --- | --- |
| synchronized | Shared in-memory object in one JVM |
| ReentrantLock | Explicit lock management or timed acquisition |
| CAS | Simple atomic in-memory state transition |
| Pessimistic lock | Multi-step transactional validation or high contention |
| Optimistic version | Low contention, retry on conflict |
| Conditional UPDATE | Simple atomic database reservation |
| Unique constraint | Persistent invariant defense |

Prefer a conditional update for the simple reservation case. Use pessimistic locking when several validations must run against locked state. Test with simultaneous transactions, not only sequential unit tests.

## 9. Interview test scenarios

| Scenario | Expected behavior |
| --- | --- |
| Two gates compete for one spot | Exactly one reservation succeeds |
| Incompatible vehicle | Reservation rejected |
| Ticket insert fails after reservation | Transaction rolls back |
| Payment fails | Ticket remains pending, spot occupied |
| Payment response times out | Reconcile or retry with same idempotency key |
| Duplicate checkout request | Reuse existing checkout/attempt; no duplicate charge |
| Duplicate close request | No second closure or release |
| Wrong ticket releases spot | Reject |
| New pricing policy | Register implementation; core calculation workflow unchanged |
| Rate changes during parking | Apply agreed pricing version and freeze checkout quote |

## 10. Last-minute LLD revision framework

1. Clarify functional requirements and invariants before identifying classes.
2. Identify entities, value objects, DTOs and fixed categories.
3. Assign state and behavior to the object that owns the invariant.
4. Identify association, composition, realization and dependency using domain lifecycle.
5. Introduce interfaces for genuine extension points or external boundaries.
6. Distinguish configurable data from interchangeable algorithms.
7. Draw state transitions and specify failure paths.
8. Protect check-and-act operations atomically within the correct concurrency boundary.
9. Make external effects idempotent and define transaction boundaries.
10. Explain trade-offs and test failure cases before adding more patterns.

| OOP principle | Parking lot application |
| --- | --- |
| Encapsulation | Spot occupancy and ticket transitions |
| Abstraction | PricingPolicy and PaymentMethod contracts |
| Polymorphism | Select pricing and payment implementation at runtime |
| Inheritance | Avoid vehicle subclasses without distinct behavior |
| Composition | Lot owns floors, floors own spots; service delegates to strategies |
| SRP | Separate domain state, pricing, payment and orchestration |
| OCP | Extend pricing/payment through registered strategies |
| LSP | Implementations honor shared contracts |
| ISP | Keep pricing and payment capabilities separate |
| DIP | Application workflow depends on domain contracts |
| YAGNI | Avoid per-vehicle fee classes when rates alone differ |

Interview-ready summary: Model spots and tickets as entities with controlled state transitions. Use records for immutable vehicle details and boundary data. Introduce pricing and payment strategies because their behavior varies independently. Keep vehicle-specific rates as configuration until distinct algorithms are required. Coordinate entry and exit in an application service. Guarantee allocation with atomic in-memory reservation or database concurrency control, and protect payment and closure with idempotency and durable state.

This is a conceptual LLD reference, not a complete production implementation. SQL and Java snippets have not been executed. Persistence schema, physical gate integration, recovery jobs and detailed payment-provider contracts remain implementation decisions.

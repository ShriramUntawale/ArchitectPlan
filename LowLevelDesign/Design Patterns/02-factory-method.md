# Factory Method Pattern

Architecture and LLD revision | Creational patterns | Lesson 2

## What problem does it solve?

Factory Method defines an object creation method and lets subclasses decide which concrete product to return. The parent works with a product interface rather than a concrete implementation. It is a Gang of Four (GoF) creational pattern.

Consider a logistics service that prepares deliveries and calls `deliver()`. Road deliveries use trucks and sea deliveries use ships. A switch inside the service couples the workflow to concrete products. Adding air transport requires editing that switch. Factory Method moves that decision into concrete creators.

```java
interface Transport {
    void deliver();
}
class Truck implements Transport {
    public void deliver() { System.out.println("Road"); }
}
class Ship implements Transport {
    public void deliver() { System.out.println("Sea"); }
}
```

```java
abstract class Logistics {
    protected abstract Transport createTransport();
    public void planDelivery() {
        Transport transport = createTransport();
        // Prepare delivery
        transport.deliver();
    }
}
class RoadLogistics extends Logistics {
    protected Transport createTransport() {
        return new Truck();
    }
}
class SeaLogistics extends Logistics {
    protected Transport createTransport() {
        return new Ship();
    }
}
```

```java
Logistics logistics = new RoadLogistics();
logistics.planDelivery();
```

The inherited workflow calls the overridden factory method through runtime polymorphism. The method returns a truck, and the workflow calls its delivery logic. Adding `Airplane` and `AirLogistics` leaves the existing creators unchanged. Client selection or configuration may still need updating.

| Role              | Example             | Responsibility                  |
| ----------------- | ------------------- | ------------------------------- |
| Product           | `Transport`         | Common contract                 |
| Concrete product  | `Truck`, `Ship`     | Product-specific behavior       |
| Creator           | `Logistics`         | Declares factory method         |
| Concrete creator  | `RoadLogistics`     | Chooses concrete product        |
| Factory method    | `createTransport()` | Supplies product to caller      |

Factory Method does not require a new instance on every call. A creator may return a cached object if the contract permits it. The defining feature is delegation of the creation decision to subclasses.

## Exercise 1: Report generation

### Question asked

An application generates PDF, Excel and CSV reports. Every format follows the same workflow: fetch data from the database, validate data, create the report formatter, generate the report and save it. How would you design this using Factory Method? Identify the product interface, concrete products, abstract creator, factory method and concrete creators.

### Your answer

You proposed a `Report` interface with `createReport()`, a `PDF` implementation, an abstract `ReportGenerator` with `generateReport()` and a common `saveReport()` workflow. A `PDFGenerator` would create a PDF, and the client would call `saveReport()` through the `ReportGenerator` abstraction.

```java
// Original idea, normalized pseudocode
abstract class ReportGenerator {
    abstract Report generateReport();
    void saveReport() {
        // Fetch and validate data
        generateReport();
        // Save report
    }
}
```

### Feedback and corrected answer

The roles were correctly identified. The missing step was invoking the product's business logic after obtaining it. Creating a PDF object does not generate a PDF report. The concrete creator also needs to extend the abstract creator and return the object. Naming the factory method separately makes the distinction clear.

```java
interface Report {
    void createReport();
}
class PDF implements Report {
    public void createReport() { /* PDF logic */ }
}
class Excel implements Report {
    public void createReport() { /* Excel logic */ }
}
```

```java
abstract class ReportGenerator {
    protected abstract Report createReportInstance();
    public void generateReport() {
        // Fetch and validate data
        Report report = createReportInstance();
        report.createReport();
        // Save report
    }
}
```

```java
class PDFGenerator extends ReportGenerator {
    protected Report createReportInstance() {
        return new PDF();
    }
}
class ExcelGenerator extends ReportGenerator {
    protected Report createReportInstance() {
        return new Excel();
    }
}
```

```java
ReportGenerator generator = new PDFGenerator();
generator.generateReport();
```

`createReportInstance()` supplies the object. `report.createReport()` executes format-specific behavior. `generateReport()` orchestrates the workflow. The last method also illustrates Template Method: the parent defines a workflow with an overridable step. Factory Method can exist without Template Method.

Discussion assessment: 8/10. The main gap was separating creation from execution, not identifying the pattern. The score was qualitative.

## Exercise 2: Twenty stateless Spring report formats

### Question asked

PDF, Excel and CSV are stateless Spring-managed beans. All formats share the same workflow. The client supplies the format at runtime, and the application may eventually support 20 formats. Would you introduce 20 concrete generator subclasses or use a single generator with a dependency-injected map? Why?

### Your answer

You chose a single report generator with a map of injected report instances keyed by report type. Each implementation would expose a `reportType()` method, and the generator would select the matching implementation based on client input.

### Feedback and corrected answer

This is the better fit for these requirements. Spring already creates the objects. The generator only needs to select behavior. Use composition instead of introducing an inheritance hierarchy with no additional purpose. An enum gives type safety, an immutable map prevents registration changes, and duplicate keys fail during initialization rather than silently replacing an implementation.

```java
enum ReportType { PDF, EXCEL, CSV }
interface Report {
    ReportType getSupportedType();
    void createReport();
}
@Component
class PdfReport implements Report {
    public ReportType getSupportedType() {
        return ReportType.PDF;
    }
    public void createReport() { /* PDF logic */ }
}
```

```java
@Service
class ReportGenerator {
    private final Map<ReportType, Report> reports;
    public ReportGenerator(List<Report> reports) {
        this.reports = reports.stream().collect(
            Collectors.toUnmodifiableMap(
                Report::getSupportedType, Function.identity()));
    }
    public void generateReport(ReportType type) {
        Report report = reports.get(type);
        if (report == null) {
            throw new IllegalArgumentException("Unsupported: " + type);
        }
        // Fetch and validate data
        report.createReport();
        // Save report
    }
}
```

Spring injects the discovered implementations as a list. The constructor builds the map once. Implement Excel and CSV using the same contract. A new JSON format requires a new bean and an enum entry, but no generator change. String keys permit more dynamic registration at the cost of compile-time type safety.

This combines dependency injection, a registry and Strategy. It is not the classical Factory Method pattern. The registry selects an existing object, and Strategy selects interchangeable behavior.

For the specific designs discussed, 20 formats mean 41 generator/product classes with Factory Method (one abstract creator, 20 concrete creators and 20 products) versus 21 with the registry (one generator and 20 products). Interfaces, enums and clients are excluded. This count is illustrative, not a universal property of the patterns.

Discussion assessment: 10/10 for the design decision.

## Exercise 3: Request-specific document processors

### Question asked

Every incoming request needs a new document processor. Each processor holds request-specific mutable state. PDF and Excel have different initialization requirements. A parent class defines the common workflow, and subclasses initialize the appropriate processor. Would you still use a map of singleton processor instances, or choose Factory Method? What could go wrong with singleton processors?

### Your answer

You chose Factory Method. You described a document processing interface, an abstract creator with a common document generation workflow and an abstract creation step, and concrete PDF and Excel creators that handle specific initialization. The client would work through abstractions. You did not address the singleton risk part of the question.

### Feedback and corrected answer

Factory Method fits the explicit requirement for subclass-specific creation within a shared workflow. Keep the product and creator contracts distinct. The client calls the creator abstraction, while the creator calls the product abstraction.

```java
interface DocumentProcessor {
    void process(Document document);
}
class PdfProcessor implements DocumentProcessor {
    private int processedPages;
    public void process(Document document) {
        // PDF-specific processing
        processedPages++;
    }
}
```

```java
abstract class DocumentGenerator {
    protected abstract DocumentProcessor createProcessor();
    public final void generateDocument(Document document) {
        // Validate document
        DocumentProcessor processor = createProcessor();
        processor.process(document);
        // Save processed document
    }
}
```

```java
class PdfDocumentGenerator extends DocumentGenerator {
    protected DocumentProcessor createProcessor() {
        PdfProcessor processor = new PdfProcessor();
        // PDF-specific initialization
        return processor;
    }
}
```

An Excel creator follows the same structure with its own processor and initialization. Marking the workflow `final` is optional and protects its order from accidental overriding.

```java
DocumentGenerator generator = new PdfDocumentGenerator();
generator.generateDocument(document1);
generator.generateDocument(document2);
```

Both calls use the same generator but obtain separate processors. A fresh processor isolates its own mutable state, not the state of shared external dependencies.

### Why singleton processors are risky

Imagine requests A and B each process one page. With a shared counter initially at zero, both threads may read zero, increment locally and write one. The final counter is one instead of two. This is a lost update. Even if increments are atomic, the counter still mixes two requests. Sequential requests can also inherit stale state. Shared document buffers can cause data corruption or privacy leaks. Synchronizing the entire processor may reduce throughput and does not automatically reset state.

With separate processors, A and B each have their own counter, so each ends at one. Shared dependencies must still be thread-safe.

Alternatives include a stateless singleton with request-local context, a registry of factories or `Supplier` instances, or Spring prototype beans obtained through `ObjectProvider.getObject()` per request. Injecting a prototype directly into a singleton does not create a fresh object for every method call. A fresh instance alone does not require Factory Method.

Final discussion assessment: 9/10 overall. The remaining gap was explaining lifecycle and concurrency risks. This is a qualitative assessment, not a formal test.

## Architectural decision guide

| Requirement                         | Approach                          |
| ----------------------------------- | --------------------------------- |
| Centralized creation based on input | Simple Factory                    |
| Subclasses control product creation | Factory Method                    |
| Select existing Spring beans        | DI registry                       |
| Select interchangeable behavior     | Strategy                          |
| Customize steps of a fixed workflow | Template Method                   |
| Fresh objects without inheritance   | Registry of factories or suppliers |

Simple Factory is not a GoF pattern. It often uses a switch, but a registry can remove the need to modify the factory for every new type. Factory Method uses inheritance and polymorphism, separates creation from usage and supports the Open/Closed Principle at the creator/product level. It costs more classes and introduces inheritance coupling. Client selection is not eliminated. The parent depends on the product abstraction, supporting dependency inversion. Encapsulation keeps format-specific logic inside products.

Interview answer: Factory Method defines a creation method and delegates the choice of concrete product to subclasses, allowing the creator to use the product through an abstraction.

The examples are independent teaching snippets, not one compilable application. Imports, document models, actual data passing, database access and persistence are omitted intentionally. In production, pass request data explicitly, return the generated result and handle errors and resource cleanup.

Next lesson: Abstract Factory.

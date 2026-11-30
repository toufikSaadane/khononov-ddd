# Chapter 8: Architectural Patterns

## Core Idea
Architectural patterns decide how business logic is wired to inputs, outputs, and infrastructure. Pick the one that fits your **business logic pattern**: **layered** for transaction script and active record, **ports & adapters** for the domain model, and **CQRS** when you need several persistent models (mandatory with event sourcing). Apply them **per module, not system-wide**.

## Frameworks Introduced
- **Layered Architecture**: horizontal layers with top-down dependencies only (each layer depends only on the one directly below it).
  - **Presentation layer** (the modern sense): *every* way to trigger behavior or emit output: GUI, CLI, API, message subscriptions, outgoing event topics. It is the program's public interface.
  - **Business logic layer (BLL)**: "the heart of software", where Ch 5–7 patterns live.
  - **Data access layer (DAL)**: multiple databases, object storage, *internal* message buses, external providers and managed cloud services.
  - **Service layer** (optional variation; Fowler): a façade between the presentation layer and the BLL that orchestrates each public operation (transactions, error handling). It is a *logical* boundary, not a physical service.
    - Needed with **active record** (it hosts the orchestrating transaction scripts).
    - Redundant with **transaction script**, because the scripts already *are* the service layer.
  - When: transaction script or active record. A domain model is awkward here because the BLL depends on infrastructure.
- **Ports & Adapters** (also called hexagonal, onion, or clean architecture: same principles, different names)
  - Derivation from layered: merge presentation and DAL into an **infrastructure layer**, apply the **Dependency Inversion Principle** so the business logic sits at the center with no dependencies, and add an **application layer** as the façade.
  - **Ports** are interfaces defined by the business logic. **Adapters** are concrete technology implementations in the infrastructure layer, wired by DI or bootstrapping.
  - When: **domain model** and **event-sourced domain model**.
- **CQRS (Command-Query Responsibility Segregation)**: the same organization as ports & adapters, plus **several persistent models**.
  - **Command execution model**: the only strongly consistent model and source of truth. It enforces invariants and supports optimistic concurrency.
  - **Read models (projections)**: any number of them, precached, read-only. They can live in a DB, a flat file, or a cache. They **must be wipeable and regenerable from scratch**, which also allows future, unforeseen projections.
  - **Synchronous projection (catch-up subscription)**: the projection engine queries records changed after the last **checkpoint**, updates the read models, and stores the new checkpoint. Checkpoints must be monotonic and consistent (for example SQL Server `rowversion`). To rebuild, reset the checkpoint to 0.
  - **Asynchronous projection**: the command model publishes changes to a bus and projectors subscribe. It scales better, but out-of-order or duplicate messages corrupt read models and rebuilding is harder.
  - **Rule**: always implement synchronous projection, and optionally add asynchronous on top.
  - When: the same data in several models or databases (polyglot persistence; OLTP vs. OLAP), and **always** with an event-sourced domain model.

## Key Concepts
- **Layer vs. tier**: a layer is a *logical* boundary (deployed together). A tier is a *physical*, independently deployable unit (browser, reverse proxy, web server, DB server).
- **Polyglot persistence**: "all databases are flawed, each in its own way" (Greg Young). Use a document store for operations, a column store for analytics, and a search engine for search.
- **Model segregation**: commands operate only on the command model. Queries never modify any state.
- **Terminology map**: presentation = UI layer; service = application = use case layer; BLL = domain = model = core layer; DAL = infrastructure layer.

## Mental Models
- **The business logic pattern picks the architecture**, not fashion.
- **CQRS is like materialized views**: source changes must flow into precached views.
- **Vertical slices beat a context-wide architecture**: partition a bounded context vertically by subdomain or module, each with its own business logic and architectural pattern. Logical module boundaries can later become physical bounded contexts (Ch 11).

## Code Examples
```csharp
// Port (business logic layer)
namespace App.BusinessLogicLayer {
    public interface IMessaging {
        void Publish(Message payload);
        void Subscribe(Message type, Action callback);
    }
}
// Adapter (infrastructure layer)
namespace App.Infrastructure.Adapters {
    public class SQSBus : IMessaging { ... }
}
```
```csharp
// Service layer façade: the controller just delegates
public class UserService {
    public OperationResult Create(ContactDetails d) {
        try { _db.StartTransaction(); var u = new User(); u.SetContactDetails(d); u.Save(); _db.Commit();
              return OperationResult.Success; }
        catch (Exception ex) { _db.Rollback(); return OperationResult.Exception(ex); }
    }
}
public ActionResult Create(ContactDetails d) => View(_userService.Create(d));
```
- **What it demonstrates**: dependency inversion through ports, and moving orchestration out of the presentation layer.

## Reference Tables

| Business logic pattern | Architectural pattern |
|---|---|
| Transaction script | Layered (3 layers; the scripts act as the service layer) |
| Active record | Layered + service layer (4 layers) |
| Domain model | Ports & adapters |
| Event-sourced domain model | CQRS (mandatory) |
| Any pattern needing several persistent models | CQRS |

| | Synchronous (catch-up) | Asynchronous (bus) |
|---|---|---|
| Consistency risk | Low (ordered by checkpoint) | Out-of-order or duplicate messages |
| Add or rebuild a projection | Trivial (reset the checkpoint) | Hard |
| Scaling | Lower | Higher |
| Recommendation | Always implement | Optional, on top of sync |

**Service layer advantages**: reused by several interfaces (GUI and API), modularity, decoupling of presentation from the BLL, easier testing.

## Worked Example
**Correcting the CQRS misconception "commands must return nothing"**: wrong. A command should *always* report success or failure (and why: validation or technical). It may return data the UI needs (saving a round trip), **as long as the data comes from the strongly consistent command model**, not from eventually consistent projections.

**Scope example**: one bounded context containing a core subdomain (domain model + ports & adapters), a supporting subdomain (active record + layered), and a reporting need (CQRS read models). Each is a separate vertical slice, not one forced architecture.

## Anti-patterns
- **Business logic diffused into the UI or DB, or duplicated across components**: changes then have unpredictable reach.
- **A domain model inside a classic layered architecture**: the BLL depends on infrastructure.
- **A service layer over transaction scripts**: an empty pass-through.
- **Async-only projections**: inconsistent read models, and rebuilds are hard.
- **Writing to read models directly**.
- **One architecture for an entire bounded context or system**: accidental complexity and a ball of mud.
- **Treating hexagonal, onion, and clean as different patterns**: a ubiquitous-language failure.

## Key Takeaways
1. Architecture follows the business logic pattern: layered for TS and AR, ports & adapters for the DM, CQRS for the ES-DM or several models.
2. Ports & adapters keeps the domain free of infrastructure through dependency inversion.
3. In CQRS, the command model is the only source of truth. Read models are disposable and regenerable.
4. Prefer synchronous catch-up projections, and layer async on top if needed.
5. Commands can return data, as long as it comes from the strongly consistent model.
6. Use vertical slices per subdomain inside a bounded context.

## Connects To
- **Ch 5–7**: business logic patterns that determine the architecture.
- **Ch 9**: outbox and sagas for reliable cross-component communication.
- **Ch 10**: the architectural pattern heuristic, and the testing strategy per architecture.
- **Ch 11**: vertical modules evolve into separate bounded contexts.
- **Ch 16**: CQRS-style projections feed data mesh analytical models.

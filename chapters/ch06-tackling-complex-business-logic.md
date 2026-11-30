# Chapter 6: Tackling Complex Business Logic

## Core Idea
For complex business logic (core subdomains), use the **domain model** pattern: an object model with both behavior and data, built from **value objects, aggregates, and domain services**. These encapsulate invariants, which reduces the system's *degrees of freedom* and therefore its complexity.

## Frameworks Introduced
- **Domain Model** (Fowler's term; the author avoids "tactical DDD" so DDD isn't equated with these patterns). Logic consists of state transitions, business rules, and **invariants** (rules that must be protected at all times), not CRUD.
  - Objects are **plain old objects** (POCO/POJO): no infrastructure, DB calls, or frameworks inside.
  - The code speaks the bounded context's ubiquitous language.
- **Value Object**: identified by the composition of its values, with no ID field (an extra `ColorId` is redundant *and* a bug source).
  - **Immutable**: any "change" returns a new instance (`red.MixWith(green)` returns a new `Color`).
  - Override equality (or use C# 9 `record`).
  - Holds *behavior*, not just validation: parsing, conversion, comparison, combination.
  - **When**: "whenever you can". Especially for properties of entities, statuses, IDs, passwords, and above all **money** (primitives cause rounding and precision bugs).
- **Entity**: needs an explicit, unique, (almost always) immutable ID, because namesakes are not the same person. It is mutable and described by value objects. Entities are *not* used independently, only inside aggregates.
- **Aggregate**: an entity whose purpose is to **protect data consistency**.
  - **Consistency boundary**: only the aggregate's own methods (**commands**) may change its state. Outsiders can only read. All related business logic lives in the aggregate.
  - **Transaction boundary**: **one aggregate instance per database transaction**. Needing multi-aggregate commits signals wrong boundaries.
  - **Hierarchy of entities**: entities and value objects that must change atomically together, bound by business logic.
  - **Aggregate root**: the single entity exposed as the public interface. Inner entities (for example `Message`) change only through it.
  - **Concurrency**: store a version field and update `WHERE version = @expected`. The DB must support concurrency control (document DBs fit aggregates well).
  - **Boundary rule**: *as small as possible* while still containing everything that must be **strongly consistent**. Reference other aggregates **by ID**.
  - **Domain events**: part of the aggregate's public interface. Past-tense names ("Ticket escalated"), carrying all relevant data.
- **Domain Service**: a *stateless* object for business logic that belongs to no single aggregate or value object, typically a calculation that **reads** several aggregates. It is **not a loophole** around one-aggregate-per-transaction, and it has nothing to do with microservices or SOA.

## Key Concepts
- **Primitive obsession**: using strings, ints, and dictionaries for domain concepts leads to duplicated validation and conventions that are hard to enforce.
- **Command**: a state-changing method on an aggregate. It can be a plain method (`AddMessage(...)`) or a parameter object (`Execute(AddMessage cmd)`, which the author prefers).
- **Application layer (service layer)**: thin transaction scripts: load the aggregate, execute the command, save it, return the result. Catch concurrency exceptions.
- **Degrees of freedom** (Goldratt): the number of data points needed to describe a state. Invariants reduce them, which makes behavior easier to control and predict.

## Mental Models
- **Membership test for an aggregate**: "Would the aggregate's logic corrupt state if this data were *eventually* consistent?" If yes, it goes inside. If no, it goes outside and is referenced by ID.
- **Degrees of freedom**: `ClassA` with five independent setters has 5 degrees of freedom. `ClassB`, where B, C, and E derive from A and D, has only 2. More logic, but *less* complexity. Aggregates and value objects do exactly this.
- **Value objects describe; entities are identified; aggregates protect.**

## Code Examples
```csharp
public class Color {                       // value object: immutable, behavior-rich
    public readonly byte Red, Green, Blue;
    public Color(byte r, byte g, byte b) { Red = r; Green = g; Blue = b; }
    public Color MixWith(Color other) => new Color(
        (byte)Math.Min(Red + other.Red, 255),
        (byte)Math.Min(Green + other.Green, 255),
        (byte)Math.Min(Blue + other.Blue, 255));
    // + value-based Equals / == / GetHashCode
}
```
```csharp
public ExecutionResult Escalate(TicketId id, EscalationReason reason) {  // application layer
    try {
        var ticket = _ticketRepository.Load(id);
        ticket.Execute(new Escalate(reason));
        _ticketRepository.Save(ticket);          // UPDATE ... WHERE agg_version=@expected
        return ExecutionResult.Success();
    } catch (ConcurrencyException ex) { return ExecutionResult.Error(ex); }
}
```
```csharp
public class Ticket {                       // aggregate root
    private UserId _customer;               // other aggregates referenced by ID
    private List<ProductId> _products;
    private UserId _assignedAgent;
    private List<Message> _messages;        // inside the boundary: must be strongly consistent
    private List<DomainEvent> _domainEvents;

    public void Execute(RequestEscalation cmd) {
        if (!IsEscalated && RemainingTimePercentage <= 0) {
            IsEscalated = true;
            _domainEvents.Append(new TicketEscalated(_id, cmd.Reason));
        }
    }
}
```
- **What it demonstrates**: immutability and value semantics, a thin application layer with optimistic concurrency, an aggregate boundary drawn by consistency needs, and domain events.

## Worked Example
**Help desk ticket lifecycle** (requirements too entangled for active record):
- Priorities (low, medium, high, urgent) drive the SLA. If it is missed, the customer may escalate. Escalation cuts response time by 33%.
- An escalated ticket the agent hasn't opened within 50% of the time limit is **auto-reassigned**.
- Tickets auto-close after 7 days without a customer reply, *but* escalated tickets close only by the customer or manager. A customer can reopen within 7 days.
- **Modeling decisions**:
  - `Ticket` is the aggregate root, and `Messages` sit inside it, because the reassignment rule needs *strongly consistent* read/unread status. Eventually consistent read receipts would trigger wrong reassignments.
  - Customer, products, and agent are referenced by ID.
  - The response deadline depends on the ticket, the department SLA policy, *and* agent shifts, so it goes into `ResponseTimeFrameCalculationService`, a domain service that reads several sources.

## Anti-patterns
- **Primitive obsession**: string phone numbers, int heights, decimal money.
- **Redundant IDs on value objects**.
- **Exposing public setters on aggregates**: logic leaks into the application layer and gets duplicated.
- **Large aggregates** "for consistency": performance and contention problems.
- **Modifying several aggregates in one transaction**, or using a domain service to sneak around that rule.
- **Infrastructure inside domain objects**.

## Key Takeaways
1. Use value objects aggressively. They are the cheapest win in expressiveness and safety.
2. An aggregate is a consistency *and* transaction boundary: one per transaction, changed only through its commands.
3. Keep aggregates small. Include only what must be strongly consistent and reference the rest by ID.
4. Communicate outward through past-tense domain events.
5. Domain services host stateless, multi-source calculations, not multi-aggregate writes.
6. The domain model is for core subdomains, the heart of the software.

## Connects To
- **Ch 5**: active record vs. aggregate (logic outside vs. inside the object).
- **Ch 7**: event-sourced domain model (state derived from events).
- **Ch 8**: ports & adapters keeps the model infrastructure-free.
- **Ch 9**: outbox for publishing domain events; sagas and process managers across aggregates.
- **Ch 14**: aggregates as (usually too narrow) microservice boundaries.

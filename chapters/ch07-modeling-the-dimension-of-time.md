# Chapter 7: Modeling the Dimension of Time

## Core Idea
The **event-sourced domain model** is a domain model (same aggregates, value objects, and events) whose aggregates persist **every state change as a domain event**. The event log becomes the source of truth, and any number of state representations can be projected from it, at any point in time.

## Frameworks Introduced
- **Event Sourcing**: adds the dimension of time to the data model. Instead of storing current state, store the full sequence of events, and project state by applying the events in order.
  - The table of current states tells you *what is*. The events tell you *how it got there* (how many calls, how many follow-ups, how long the journey took), which is the information you need to optimize a core subdomain.
- **Event Store**: append-only, the only strongly consistent store, the source of truth. Minimum API: `Fetch(instanceId)` and `Append(instanceId, events, expectedVersion)`. A stale `expectedVersion` throws a concurrency exception. Like a financial **ledger**.
- **Event-Sourced Domain Model**: the operation script is:
  1. Load the aggregate's events.
  2. Rehydrate: project them into state.
  3. Execute the command, which *produces new events* (it does not set fields).
  4. Commit the new events with the expected version.
  - "Event-sourced domain model" rather than "event sourcing", because event sourcing can exist without domain model building blocks.
- **Snapshot**: a background process caches projections. To load, read the snapshot plus the events after its version. Use it **only when justified** (10,000+ events per aggregate). Re-check the aggregate boundaries first.
- **Forgettable Payload** (GDPR deletion): encrypt sensitive data in events and keep the per-aggregate key in a key-value store. Delete the key to "forget" the data.

## Key Concepts
- **Projection**: a function from the event sequence to a state model. Different projections serve different needs (search, analysis), and you can add new projections later over the existing events.
- **Version**: the number of applied events. Apply the first N events to get the state at version N ("time travel").
- **Rehydration**: rebuilding the aggregate's in-memory state from its events.
- **Sharding**: every operation touches one aggregate, so shard the event store by aggregate ID.

## Mental Models
- **Fred Brooks**: "Show me your tables…" A state table reveals the model but hides the story. Events keep the story.
- **Ledger thinking**: the balance is a projection of transactions, never the source.
- **Capture the "why", not just the "what"**: a DB trigger copying rows into a history table records what changed, not the business reason, so it can't support new projections.

## Code Examples
```csharp
interface IEventStore {
    IEnumerable<Event> Fetch(Guid instanceId);
    void Append(Guid instanceId, Event[] newEvents, int expectedVersion);
}

public class Ticket {                                   // event-sourced aggregate
    private TicketState _state = new TicketState();
    public Ticket(IEnumerable<IDomainEvent> events) {
        foreach (var e in events) AppendEvent(e);        // rehydrate
    }
    private void AppendEvent(IDomainEvent e) {
        _domainEvents.Append(e);
        ((dynamic)_state).Apply((dynamic)e);             // state changes ONLY via events
    }
    public void Execute(RequestEscalation cmd) {
        if (!_state.IsEscalated && _state.RemainingTimePercentage <= 0)
            AppendEvent(new TicketEscalated(_id, cmd.Reason));
    }
}
// Application service: LoadEvents -> new Ticket(events) -> Execute -> CommitChanges(ticket, originalVersion)
```
- **What it demonstrates**: commands emit events, and a separate state class (`TicketState.Apply(...)`) mutates state.

## Worked Example
**Telemarketing lead #12 (Casey Davis)**: the state table says only "CONVERTED". The event stream tells the story:
`lead-initialized` (name "David", phone 555-2951), then `contacted` two hours later, then `followup-set` for a week later, then `contact-details-updated` (typo fixed to "Davis", new phone), then `contacted` on the agreed date, then `order-submitted` (3-day payment deadline), then `payment-confirmed` 30 minutes later.

Projections from the *same* events:
- **Search model**: sets of *all* historical first names, last names, and phones, so agents can find a lead by an old number. Result: LastNames = {David, Davis}, Phones = {555-2951, 555-8101}, Version 6.
- **Analysis model**: count of follow-ups plus status. Result: Followups 1, Status Converted, Version 6, which BI can use to decide how many follow-ups are worth making.

## Reference Tables

| Advantages | Disadvantages |
|---|---|
| **Time travel**: reconstitute any past state; retroactive debugging | **Learning curve**: a new way of thinking; train the team |
| **Deep insight**: add new projections at any time | **Evolving the model**: immutable events make schema versioning hard (see Greg Young's book) |
| **Audit log**: strongly consistent, ideal for money and regulated domains | **Architectural complexity**: more moving parts (CQRS, Ch 8) |
| **Advanced optimistic concurrency**: inspect the conflicting events and decide whether they really collide | |

**Performance rule of thumb**: noticeable only above about 10,000 events per aggregate. Most aggregates stay under about 100 events in their lifespan. Benchmark before snapshotting.

## Anti-patterns ("Why can't I just…?")
- **Logs to a text file as an audit log**: a two-store transaction, so it ends up eventually *in*consistent.
- **A state table plus a log table in the same transaction**: engineers forget to write log rows, and the log schema decays into chaos.
- **A DB trigger plus a history table**: captures *what* changed, not *why*, so you can't project new models.
- **Snapshotting prematurely**: accidental complexity, and often a sign of an oversized aggregate.
- **Event sourcing where a simpler model suffices**: all the costs with none of the benefit.

## Key Takeaways
1. Use the event-sourced domain model for core subdomains that need deep insight, analysis, audit, or money tracking.
2. Every state transition must be an event, because events are the only source of truth.
3. One event stream can feed many projections, including ones you haven't thought of yet.
4. Concurrency is handled through `expectedVersion` on append.
5. Scale by sharding on aggregate ID. Handle deletion with forgettable payloads.

## Connects To
- **Ch 6**: the same building blocks, different persistence.
- **Ch 8**: CQRS persists projections as read models. Event sourcing practically requires it.
- **Ch 10**: decision tree: core plus money, audit, or deep analytics means the event-sourced domain model.
- **Ch 11**: migrating a state-based model to an event-sourced one.
- **Ch 15**: domain events vs. event notifications vs. event-carried state transfer.

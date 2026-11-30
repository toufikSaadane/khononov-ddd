# Chapter 9: Communication Patterns

## Core Idea
Patterns for communication *across* components: **model translation** (implementing ACL and OHS), **outbox** (reliably publishing domain events), and **saga** and **process manager** (business processes that span several aggregates or contexts, with eventual consistency).

## Frameworks Introduced
- **Stateless model translation**: a **proxy** maps the source model to the target model on the fly.
  - *Synchronous*: translation is embedded in the codebase (OHS translates incoming requests; ACL translates when calling upstream), or offloaded to an **API gateway** (Kong, KrakenD, AWS API Gateway, Apigee, Azure APIM), which also helps serve **several versions** of the published language.
  - A shared ACL used by several consumers becomes an integration-specific bounded context, an **interchange context**.
  - *Asynchronous*: a **message proxy** subscribes to the source, transforms and **filters** messages, and forwards them. Essential for an OHS: intercept domain events and convert them into the published language, which separates **private events** (internal) from **public events** (integration).
- **Stateful model translation**: needs its own storage. Used for:
  - **Aggregating incoming data**: batching requests, or merging fine-grained events into one. Off-the-shelf options: Kafka or Kinesis streams, NiFi, Glue, Spark.
  - **Unifying multiple sources**: backend-for-frontend, or an ACL in front of a context that consumes many others (separating integration complexity from business complexity).
- **Outbox**: reliable publishing of domain events.
  1. Commit the aggregate state **and** the new events in one atomic transaction (an outbox table in an RDBMS; an embedded `outbox` array in a NoSQL document).
  2. A **message relay** fetches unpublished events by **polling publisher** (pull; needs indexes) or **transaction log tailing** (push; for example DynamoDB Streams).
  3. Publish to the bus, then mark the events as published or delete them.
  - Guarantees **at-least-once** delivery, so consumers must tolerate duplicates.
- **Saga**: a long-running business process, meaning it spans *several transactions* (it could take seconds or years). It listens to events and issues commands. On failure it issues **compensating actions**.
  - Stateless saga: a simple event-to-command matcher.
  - Stateful saga: implement it as an event-sourced aggregate that records `CommandIssuedEvent`s. The outbox relay then executes the commands, which separates the state transition from command execution so commands run reliably.
- **Process Manager** (Hohpe & Woolf): "a central processing unit that maintains the state of the sequence and determines the next processing steps." For business-logic-driven, branching workflows. **Instantiated explicitly** (it has its own ID and state) and not bound to one triggering event. Usually implemented as a (state-based or event-sourced) aggregate that emits `CommandIssuedEvent`s through the outbox.

## Key Concepts
- **Published language**: OHS output. Never publish raw domain events as the public contract, because that leaks the implementation model.
- **Compensating action**: a command that undoes or neutralizes an earlier step (for example `TrackPublishingRejection`).
- **Eventual consistency of sagas**: steps are never atomic together. "Only the data within an aggregate's boundaries can be considered strongly consistent. Everything outside is eventually consistent."

## Mental Models
- **Saga or process manager? Look for if-else.** "If a saga contains if-else statements to choose the correct course of action, it is probably a process manager."
- **Saga = implicit start from an event. Process manager = explicit start for a multi-step process.**
- **Don't use sagas to patch wrong aggregate boundaries**: if operations need strong consistency, they belong in the same aggregate.

## Code Examples
```csharp
// WRONG #1: publish from inside the aggregate. The event is sent before commit,
// and if the commit fails the event can't be retracted.
public void Deactivate(string reason) {
    ...; IsActive = false;
    var e = new CampaignDeactivated(_id, reason);
    _events.Append(e);
    _messageBus.Publish(e);           // <- before the state is persisted
}
// WRONG #2: publish after commit in the application layer. If the bus is down
// or the process crashes after commit, the events are lost forever.
_repository.CommitChanges(campaign);
foreach (var e in campaign.GetUnpublishedEvents()) _messageBus.Publish(e);
// RIGHT: outbox. Commit state + events atomically; a relay publishes later.
```
```csharp
public class CampaignPublishingSaga {                // stateless saga
    public void Process(CampaignActivated e) {
        var c = _repository.Load(e.CampaignId);
        _publishingService.SubmitAdvertisement(e.CampaignId, c.GenerateAdvertisingMaterials());
    }
    public void Process(PublishingConfirmed e) { var c = _repository.Load(e.CampaignId);
        c.TrackPublishingConfirmation(e.ConfirmationId); _repository.CommitChanges(c); }
    public void Process(PublishingRejected e)  { var c = _repository.Load(e.CampaignId);
        c.TrackPublishingRejection(e.RejectionReason); _repository.CommitChanges(c); } // compensation
}
```
- **What it demonstrates**: two broken publishing approaches and the outbox fix; a saga as an event-to-command mapping with compensation.

## Worked Example
**Business trip booking as a process manager**: no central entity triggers it, because *the trip booking is itself the process*.
1. `Initialize`: the routing service computes the cheapest route, emits `RouteGenerated`, and issues `RequestEmployeeApproval`.
2. `RouteConfirmed` leads to `BookFlights`. `RouteRejected` leads to `RequestRerouting`, which needs the manager's approval.
3. `ReroutingConfirmed`: add the route to the rejected list, compute an alternative, and request approval again.
4. `FlightBooked` leads to `BookHotel` (a pre-approved hotel for the dates). If no hotel is available, **cancel the flights** (compensation).
- State: ID, destination, parameters, traveler, current route, rejected routes. Every command is recorded as a `CommandIssuedEvent` and executed by the outbox relay.

## Reference Tables

| | Saga | Process manager |
|---|---|---|
| Flow | Linear: event to command | Branching, business-logic-driven |
| Instantiation | Implicit, from a source event | Explicit, with its own ID |
| State | Optional | Always (aggregate, state-based or event-sourced) |
| Tell | No if-else | Contains if-else decisions |

| Translation need | Mechanism |
|---|---|
| On-the-fly, sync | Proxy in code or API gateway |
| On-the-fly, async | Message proxy (transform + filter) |
| Batch or merge messages | Stateful translator with storage, or stream processing |
| Combine many sources | BFF, or an aggregating ACL in front of the context |

## Anti-patterns
- **Publishing events from the aggregate** before commit.
- **Publishing after commit without an outbox**: lost events.
- **Exposing domain events as the public integration contract**.
- **Assuming exactly-once delivery** from the outbox (it is at-least-once).
- **Sagas spanning what should be one aggregate**.

## Key Takeaways
1. ACL and OHS translation is either stateless (proxy or gateway) or stateful (it needs storage).
2. Always publish domain events through an outbox, and design consumers to be idempotent.
3. Use a saga for simple event-to-command choreography with compensation.
4. Use a process manager for explicit, stateful, branching workflows.
5. Across aggregates and contexts, accept eventual consistency, but strong consistency stays *inside* the aggregate.

## Connects To
- **Ch 4**: ACL and OHS (strategic), implemented here.
- **Ch 5**: the distributed-transaction problem the outbox solves.
- **Ch 6–7**: domain events and aggregates; event-sourced sagas.
- **Ch 14**: OHS and ACL compress microservice interfaces.
- **Ch 15**: private vs. public events; event types in event-driven architecture.

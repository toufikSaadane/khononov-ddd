# Chapter 15: Event-Driven Architecture

## Core Idea
Event-driven architecture (EDA) is asynchronous integration *between* components through event messages. Events are part of a bounded context's **public interface**, so the **type of event** you publish decides whether the system is decoupled or a **distributed big ball of mud**. Use event notifications, event-carried state transfer, and *carefully curated public* domain events, and assume the worst about delivery.

## Frameworks Introduced
- **EDA vs. event sourcing**: EDA is *communication between* services. Event sourcing happens *inside* a service and captures state transitions. They are different patterns with different events.
- **Messages**: an **event** describes something that *already happened* (past tense; can't be rejected, only compensated). A **command** describes something *to be done* (can be rejected).
- **Event structure**: metadata (type, event-id, correlation-id, entity id, timestamp) plus payload.
- **Three types of events** (Fowler):
  1. **Event notification**: terse ("something happened") plus a link or ID. The consumer queries for details.
     - Good for **security** (no sensitive data on the bus; the consumer must be authorized to query) and **concurrency** (fetch fresh state, avoid staleness; can combine with pessimistic locking so only one consumer processes it).
     - Like a wireless emergency alert: short, and you look elsewhere for details.
  2. **Event-carried state transfer (ECST)**: carries the changed state, either a full snapshot or only the modified fields plus a version. It is **asynchronous data replication**: consumers keep a local cache. Fault tolerant (works while the producer is down) and fast for multi-source consumers (BFF).
  3. **Domain event**: models a business occurrence. Complete (no follow-up query needed), but its *intent* is modeling the domain, not integration.
     - vs. a notification: a domain event contains all the data and exists even without consumers.
     - vs. ECST: a single domain event isn't enough to cache state (other events also touch those fields), and it describes *what happened*, not *the state*.
- **Three couplings that turn EDA into a distributed big ball of mud**:
  - **Temporal coupling**: consumers depend on processing order. "Fixed" with delays that eventually fail.
  - **Functional coupling**: several consumers implement the same projection or logic, so they must change together.
  - **Implementation coupling**: consumers subscribe to *all* of a producer's internal (event-sourced) domain events, so any new event or schema change breaks them.
- **Fixes**:
  - **Consumer-driven contract**: the *producer* projects the model consumers need and publishes it as part of its **published language** (OHS). This removes implementation and functional coupling.
  - Replace delay-based ordering with an **event notification** from the upstream step, which triggers the downstream fetch. This removes temporal coupling.

## Key Concepts
- **Public vs. private events**: private events serve internal needs (including event sourcing). Public events are designed integration contracts. Use domain events externally *sparingly*, and consider a dedicated set of public domain events.
- **Interface compression**: ECST compresses the implementation model into what consumers need. Notifications compress it further.

## Mental Models
- **"Only the paranoid survive"** (Andy Grove). Assume slow networks, failing servers, out-of-order and duplicated events, "most frequently on weekends and public holidays."
- **Consistency picks the event type**: eventual consistency is acceptable, so use ECST. The consumer must read the *last write*, so use a notification plus a query.
- **Events are not a secret sauce**: pouring events over a monolith doesn't decouple it. It can produce a distributed mess.

## Code Examples
```json
// Same real-world fact, three event types
{ "type": "marriage-recorded", "person-id": "01b9a761",            // event notification
  "payload": { "person-id": "126a7b61", "details": "/01b9a761/marriage-data" } }

{ "type": "personal-details-changed", "person-id": "01b9a761",     // ECST (no "why")
  "payload": { "new-last-name": "Williams" } }

{ "type": "married", "person-id": "01b9a761",                      // domain event (business meaning)
  "payload": { "person-id": "126a7b61", "assumed-partner-last-name": true } }
```
- **What it demonstrates**: a notification says *that* something happened. ECST says *what state changed* (married or divorced? unknown). A domain event says *what happened in business terms*.

## Worked Example
**True-story distributed big ball of mud**:
- **CRM** is event-sourced. **Marketing** and **AdsOptimization** both subscribe to *all* CRM domain events and each builds the *same* flattened customer projection. That is implementation coupling plus functional coupling.
- **Reporting** uses some CRM events as triggers to fetch AdsOptimization results, and waits **5 minutes** so AdsOptimization finishes first. That is temporal coupling, and it fails under overload, network delays, or outages.
- **Refactor**: CRM publishes a consumer-driven projection (ECST) in its published language, so Marketing and AdsOptimization no longer know CRM internals. AdsOptimization publishes an **event notification** when its calculations finish, and Reporting fetches on that trigger, with no delay.

## Reference Tables

| Event type | Carries | Best when | Watch out |
|---|---|---|---|
| Event notification | Minimal + link | Sensitive data; need fresh or last-write state; single-consumer processing | Extra query round trip |
| ECST | Full or partial state + version | Eventual consistency is OK; local caching; resilience; BFF | Eventually consistent data |
| Domain event | Business fact, complete | Modeling inside the context; curated *public* domain events | Exposing internals, implementation coupling |

**Delivery checklist**: outbox for reliable publishing (Ch 9); deduplication and reordering support (IDs and versions); sagas and process managers for cross-context processes with compensation.

## Anti-patterns
- **Exposing event-sourced internal events as the integration contract**.
- **Several consumers re-implementing the same projection**.
- **Ordering with sleeps or delays**.
- **"Things will be okay" thinking**: no outbox, no deduplication, no ordering.
- **Treating EDA and event sourcing as the same thing**.

## Key Takeaways
1. Events are part of the public interface. Design them as deliberately as an API.
2. Separate private events (internal) from public events (published language).
3. Choose the event type by consistency needs: ECST for eventual consistency, notification plus query for last-write reads.
4. Recognize temporal, functional, and implementation coupling, and refactor with consumer-driven contracts and notifications.
5. Assume failure: outbox, idempotent consumers, reordering, sagas.

## Connects To
- **Ch 4**: OHS and published language. **Ch 6–7**: domain events and event sourcing.
- **Ch 9**: outbox, saga, process manager, async model translation.
- **Ch 14**: event types compress microservice interfaces (deeper services).
- **Ch 16**: data products published through events or other interfaces.

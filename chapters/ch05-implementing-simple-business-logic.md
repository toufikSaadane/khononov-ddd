# Chapter 5: Implementing Simple Business Logic

## Core Idea
For simple business logic (supporting subdomains, integrations, ETL), use **transaction script**, or **active record** when the data structures are complex. Both are legitimate tools. The hard part is getting the **transactional behavior** right.

## Frameworks Introduced
- **Transaction Script** (Fowler: "organizes business logic by procedures where each procedure handles a single request from the presentation")
  - How: each public operation is a straightforward procedural script. It may use a thin data-access layer or hit the DB directly.
  - **The one requirement: transactional behavior.** Each operation succeeds or fails entirely, never leaving invalid state. Use rollback or compensating actions.
  - When: ETL-like logic, supporting subdomains, adapters to external or generic systems, part of an ACL.
  - **Never for core subdomains**: logic gets duplicated across scripts, drifts out of sync, and turns into a big ball of mud.
  - Every other business logic pattern is built on top of it.
- **Active Record** (Fowler: "an object that wraps a row in a database table or view, encapsulates the database access, and adds domain logic on that data")
  - How: a transaction script manipulates active-record objects (data structure plus CRUD methods, usually backed by an ORM). The operation stays atomic.
  - Distinctive trait: data and behavior are separated, with public getters and setters so external procedures change state.
  - When: simple logic (at most input validation) over **complex data structures** (one-to-many and many-to-many trees). Supporting subdomains, generic integrations, model transformations.
  - Also known as the "anemic domain model antipattern". The author rejects the label: it is a tool, harmful only in the wrong context.

## Key Concepts
- **Transactional behavior**: all-or-nothing, so the system is consistent even if it crashes at the worst moment.
- **Distributed transaction**: spans several storage mechanisms (DB plus message bus). Complex, hard to scale, usually avoided. Use the outbox (Ch 9) or CQRS (Ch 8) instead.
- **Implicit distributed transaction**: even a single-row update is distributed, because the *caller* also receives the success or failure result.
- **Idempotency**: repeating the operation gives the same result.
- **Optimistic concurrency control**: update only if the value still equals what the caller read.
- **Be pragmatic**: at huge scale (for example billions of IoT events a day), losing or duplicating 0.001% may be acceptable. Evaluate business risk; don't assume.

## Mental Models
- **The easiest pattern to get wrong**: most data-corruption bugs the author has fixed came from a broken transaction script.
- **Ask "what if the process dies between line N and line N+1?"** for every multi-step write.
- **Ask "what if the caller never hears our 'success'?"**: retries can double-apply.

## Code Examples
```csharp
// BROKEN: two writes, no transaction; crash between them = inconsistent state
_db.Execute("UPDATE Users SET last_visit=@p1 WHERE user_id=@p2", visitedOn, userId);
_db.Execute("INSERT INTO VisitsLog(user_id, visit_date) VALUES(@p1, @p2)", userId, visitedOn);

// FIX: one transaction around both
try {
    _db.StartTransaction();
    _db.Execute("UPDATE Users SET last_visit=@p1 WHERE user_id=@p2", visitedOn, userId);
    _db.Execute("INSERT INTO VisitsLog(user_id, visit_date) VALUES(@p1, @p2)", userId, visitedOn);
    _db.Commit();
} catch { _db.Rollback(); throw; }
```
```csharp
// Implicit distributed transaction: retry after a lost response increments twice
_db.Execute("UPDATE Users SET visits=visits+1 WHERE user_id=@p1", userId);

// Fix A, idempotent: caller supplies the new value
_db.Execute("UPDATE Users SET visits=@p1 WHERE user_id=@p2", visits, userId);

// Fix B, optimistic concurrency: apply only if unchanged since the caller read it
_db.Execute(@"UPDATE Users SET visits=visits+1
              WHERE user_id=@p1 AND visits=@p2", userId, expectedVisits);
```
- **What it demonstrates**: the three classic corruption cases (no transaction, DB plus message bus, lost response) and their fixes.

## Reference Tables

| Failure mode | Example | Fix |
|---|---|---|
| No overarching transaction | UPDATE + INSERT separately | Wrap both in a DB transaction |
| Distributed transaction | UPDATE DB, then publish to a bus | Outbox pattern (Ch 9) or CQRS projections (Ch 8) |
| Implicit distributed (caller) | Counter++ and the response is lost, so the caller retries | Idempotent operation, or optimistic concurrency |

| | Transaction Script | Active Record |
|---|---|---|
| Business logic | Simple, procedural | Simple (CRUD plus validation) |
| Data structures | Flat | Complex object trees |
| Encapsulation unit | Public operation | Data object plus CRUD; logic still in scripts |
| Subdomain fit | Supporting, integration, ACL | Supporting, generic integration, model transformation |

## Worked Example
**ETL job as a transaction script**: start a transaction, load the next job, read the JSON file, convert it to XML, write the destination file, mark the job completed, commit. Every step is inside the transactional unit except the file write. That remaining gap is a hint of the same distributed-transaction problem.

**Exercise insight (CreateTicket)**: incrementing an agent's `ActiveTickets`, saving a ticket, and sending an alert *without a transaction* can produce: a counter bumped more than once on retry, a counter bumped with no ticket created, or a ticket assigned with no notification. All three are possible.

## Anti-patterns
- **Multiple writes with no transaction**.
- **Writing to the DB and then publishing to a bus in the same operation**, assuming both succeed.
- **Non-idempotent operations exposed to retrying callers**.
- **Transaction script or active record for core subdomains**: duplicated logic, ball of mud.
- **Elaborate patterns for simple logic**: accidental complexity (the mirror-image mistake).

## Key Takeaways
1. Match the pattern to the complexity: simple logic gets simple patterns.
2. Transactional integrity is the non-negotiable property of every business-logic pattern.
3. Any operation that reports a result to a caller is a potential distributed transaction. Design for retries.
4. Active record solves *mapping* complexity, not *business* complexity.
5. Relaxing consistency is a business decision, so quantify it.

## Connects To
- **Ch 1**: supporting subdomains map to these patterns.
- **Ch 6**: domain model for complex logic.
- **Ch 8**: CQRS for writing to several stores.
- **Ch 9**: outbox for reliable publishing; transaction scripts inside an ACL.
- **Ch 10**: decision tree: simple logic means TS or AR; complex data structures mean AR.
- **Ch 11**: refactoring TS to AR to domain model as complexity grows.

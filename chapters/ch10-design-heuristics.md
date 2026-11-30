# Chapter 10: Design Heuristics

## Core Idea
"It depends" — this chapter spells out *what* it depends on. Simple rules of thumb connect **subdomain type** (strategy) to **bounded context size, business logic pattern, architectural pattern, and testing strategy** (tactics), together forming the **tactical design decision tree**.

## Frameworks Introduced
- **Heuristic**: a rule of thumb, not guaranteed but sufficient. It ignores noise and focuses on the "swamping forces" (Gigerenzer).
- **Bounded context size heuristic**: size is one of the *least* useful heuristics (Nick Tune). Make the size a function of the model, not the other way round.
  - Changes that span several bounded contexts are expensive (coordination, and they become tech debt if left unrefactored). Such changes happen when the domain is poorly understood or volatile, which describes the **core** subdomain.
  - **Start with wider boundaries** around core subdomains. Include the subdomains the core interacts with most (even supporting or generic ones). Refactoring *logical* boundaries is far cheaper than refactoring *physical* ones. Decompose as domain knowledge grows.
  - Supporting and generic subdomains are formulaic and stable, so narrower boundaries are safer there.
- **Business logic pattern heuristic** (ask in this order):
  1. Does it track **money** or monetary transactions, require a consistent **audit log**, or need **deep analysis** of its behavior? Use the **event-sourced domain model**.
  2. Is the business logic **complex**? Use the **domain model**.
  3. Does it involve **complex data structures**? Use **active record**.
  4. Otherwise use a **transaction script**.
- **Complex vs. simple logic**: complex means rules, invariants, algorithms. Simple means mostly input validation. Second test: does the ubiquitous language describe CRUD, or processes and rules?
- **Architectural pattern heuristic**:
  - Event-sourced domain model: **CQRS** (otherwise you can only query by ID).
  - Domain model: **ports & adapters** (persistence ignorance).
  - Active record: **layered + service/application layer** (4 layers).
  - Transaction script: **minimal layered** (3 layers).
  - Exception: **CQRS for any pattern** that needs several persistent models.
- **Testing strategy heuristic**:
  - **Testing pyramid** (mostly unit tests): domain model and event-sourced domain model, because aggregates and value objects are perfect units.
  - **Testing diamond** (mostly integration tests): active record, because logic is spread across the service and business layers.
  - **Reversed pyramid** (mostly end-to-end tests): transaction script, because logic is simple and layers few, so verifying the full flow works best.

## Key Concepts
- **Pattern choice validates the subdomain type**: if a "core" subdomain fits active record, or a "supporting" one needs a domain model, revisit your domain analysis. (Remember: a core advantage may be non-technical.)
- **Prefer simple tools**: use the domain model, event sourcing, and CQRS only when needed. (Some teams use event sourcing everywhere because *for them* it is simpler. That isn't a universal recommendation.)
- **Heuristics are not laws**: adapt them or build your own tree. They don't replace critical thinking.

## Mental Models
- **Subdomain type → logic pattern → architecture → tests** is a single chain of reasoning. Decide the first link and the others follow.
- **Wide first, narrow later**: uncertainty favors wide boundaries.

## Reference Tables

**Tactical design decision tree (unified)**

| Condition | Business logic | Architecture | Testing |
|---|---|---|---|
| Money / audit log / deep analytics | Event-sourced domain model | CQRS | Pyramid |
| Complex logic | Domain model | Ports & adapters | Pyramid |
| Simple logic, complex data | Active record | Layered (4: + service layer) | Diamond |
| Simple logic, simple data | Transaction script | Layered (3) | Reversed pyramid |
| (any) needs several persistent models | (any) | + CQRS | (as above) |

**Typical subdomain mapping**: core → (event-sourced) domain model. Supporting → transaction script or active record. Generic integration → transaction script or active record adapters (often inside an ACL).

## Worked Example
**WolfDesk decisions (from the exercises)**:
- *Ticket lifecycle management*: a core subdomain that needs deep behavior analysis to optimize the algorithm. Choose the **event-sourced domain model + CQRS**, tested with the **pyramid**.
- *Agents' shift management*: supporting, simple CRUD. Choose **active record + layered with a service layer** (or a transaction script), tested with the **diamond** (or reversed pyramid).
- *Public-holiday provider integration*: a generic subdomain integration that fetches holidays periodically. Choose a **transaction script** (ETL-like) in a **minimal layered** design, tested **end-to-end** (reversed pyramid).

## Anti-patterns
- **Optimizing for small bounded contexts** (or equating them with microservices) before the domain is understood.
- **One pattern for every subdomain** by default, whether always the simplest or always event sourcing, without a deliberate reason.
- **Ignoring a mismatch** between the assumed subdomain type and the pattern that actually fits.

## Key Takeaways
1. Let model coherence, not size, define bounded contexts. Start wide around the core.
2. Use the 4-question cascade to pick the business logic pattern.
3. The business logic pattern determines the architecture. Add CQRS whenever several models are needed.
4. The architecture determines the testing emphasis: pyramid, diamond, or reversed pyramid.
5. Treat the tree as a starting point, and use mismatches as signals to re-analyze the domain.

## Connects To
- **Ch 1**: subdomain types, the root input.
- **Ch 3**: bounded context sizing.
- **Ch 5–8**: the patterns being chosen between.
- **Ch 11**: when the inputs change, re-run the tree.
- **Ch 14**: bounded context size vs. microservices.
- **Appendix A**: real-world validation of these heuristics.

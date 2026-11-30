# Chapter 14: Microservices

## Core Idea
A microservice is a service with a **micro *public interface***, not micro code. Effective microservices are **deep modules** that balance *local* complexity (inside a service) against *global* complexity (between services). **All microservices are bounded contexts, but not all bounded contexts are microservices.** **Subdomains** are the safest default for microservice boundaries.

## Frameworks Introduced
- **Service** (OASIS): a mechanism that gives access to capabilities through a prescribed interface (sync request/response or async events). The interface is the "front door" (Randy Shoup) and *defines* the service.
- **Microservice**: a service with a **micro front door**. Fewer reasons to change, more autonomy. This is why a microservice **never exposes its database**: SQL makes the interface effectively infinite.
- **Local vs. global complexity** (Glenford Myers): local is inside each service, global is the interactions and dependencies between services.
  - Minimizing global complexity alone gives a monolith, which risks becoming a **big ball of mud**.
  - Minimizing local complexity alone gives tiny services, which becomes a **distributed big ball of mud**.
  - The goal is a **global optimum that balances both**.
- **Deep modules** (John Ousterhout, *A Philosophy of Software Design*): draw a module as a rectangle. The top edge is the function or interface complexity. The area is the logic. **Deep** means a simple interface over complex logic. **Shallow** (for example `AddTwoNumbers`) adds moving parts without encapsulating anything.
  - **Microservices = deep modules** with *physical* boundaries.
- **The microservices threshold**: decomposing a monolith lowers the cost of change down to the microservices threshold. Past it, services become shallow, interfaces grow again (integration "staff-only entrances"), and the cost of change rises.
- **Which DDD boundary fits microservices?**
  - **Bounded context**: the *widest* valid boundary, the **largest valid monolith** (not a ball of mud). Microservices ⊂ bounded contexts.
  - **Aggregate**: the *narrowest* boundary. It can't be split further. As a service it is usually *shallow*. Check: does it talk to other aggregates in its subdomain, share value objects, or change together with them? The stronger those ties, the shallower it is as a service. Occasionally justified by non-functional requirements.
  - **Subdomain**: the **safe heuristic**. A set of coherent use cases (same model, related data, strong functional ties) and focused on *what* rather than *how*, so naturally deep.
  - **Safe zone**: between the bounded context (widest) and the microservice (narrowest). Wider gives a ball of mud. Narrower gives a distributed ball of mud.
- **Compressing public interfaces with DDD**:
  - **OHS / published language**: a restrained, integration-oriented model gives a simpler interface over the same logic, so the service is deeper and the implementation can evolve freely.
  - **ACL as a standalone service**: moves integration complexity out of the consumer, which reduces both the consumer's local complexity and global complexity, and keeps the consumer's interface free of upstream integration details.

## Key Concepts
- **Method-as-a-service fallacy**: one method per service seems perfect, but each service then needs extra integration endpoints, and the data flow becomes a distributed big ball of mud. You win the battle but lose the war.
- **A system** is "a set of connected things that operate together", so it can't be designed from independent parts alone.
- **Wrong definitions of a microservice**: "≤ X lines of code" or "easier to rewrite than to modify". Both focus on the individual service and ignore the system.

## Mental Models
- **What should be "micro"?** The knowledge of the business domain exposed across the boundary, meaning the public interface. Not lines of code, team pizzas, or vendor middleware (the book's joke answers).
- **Front door vs. staff entrances**: shrinking the front door by adding hidden integration doors doesn't simplify anything.
- **Granularity spectrum**: ball of mud (wider than a BC) | safe zone (BC to microservice) | distributed ball of mud (narrower than a microservice).

## Reference Tables

| Boundary | Width | As a microservice |
|---|---|---|
| Bounded context | Widest valid (largest valid monolith) | Valid but may be too wide; not necessarily a microservice |
| Subdomain | Balanced | **Safe default**: naturally deep |
| Aggregate | Narrowest | Usually shallow; only when NFRs justify it |

| Complexity | Defined by | Over-optimizing it alone leads to |
|---|---|---|
| Local | A service's implementation | Distributed big ball of mud |
| Global | Interactions between services | Monolithic big ball of mud |

## Worked Example
**Naive decomposition of a backlog management service**: 8 public methods become 8 single-method services, each owning its DB. They must sync each other's data, so each gains integration methods. The interfaces get *wider* and the system turns into a tangled distributed mess. Each service is simpler and the system is orders of magnitude more complex.

**Advertising system**: "Lead" has different models in **Promotions** and **Sales**, so there are 2 bounded contexts. Subdomains can move between them freely as long as no models conflict, giving several valid decompositions (for team size, lifecycles, and so on). The wide ones are valid bounded contexts but *not* microservices.

## Anti-patterns
- **Equating bounded contexts with microservices**.
- **Exposing a service's database**.
- **One-method or one-aggregate services by default**.
- **Optimizing only local complexity**.
- **Sizing services by lines of code or rewrite cost**.

## Key Takeaways
1. "Micro" means a micro public interface. Aim for deep services.
2. Balance local and global complexity. The system is the unit of design.
3. A bounded context is the widest valid boundary, an aggregate the narrowest. Subdomains are the safe default in between.
4. Use OHS and a standalone ACL to compress interfaces and keep services deep.
5. Boundaries must keep adapting to organizational, strategic, and non-functional changes (Ch 11).

## Connects To
- **Ch 1**: subdomains as coherent use cases. **Ch 3**: bounded contexts. **Ch 6**: aggregates.
- **Ch 4, 9**: OHS and ACL implementation.
- **Ch 10–11**: start wide and decompose as knowledge grows.
- **Ch 15**: event types for further optimizing microservice boundaries.
- **Appendix A**: what happens when aggregates or subdomains get split across services.

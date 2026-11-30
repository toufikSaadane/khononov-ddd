# Chapter 13: Domain-Driven Design in the Real World

## Core Idea
DDD pays off most in **brownfield** systems, and it is **not all-or-nothing**. Start with strategic analysis (business plus current design), think big but **start small**: align logical boundaries with subdomains, extract bounded contexts where it adds value, modernize tactically by strangling or by incremental refactoring, and practice DDD "undercover" if needed.

## Frameworks Introduced
- **Strategic analysis**
  - *Understand the business domain*: What is the domain? Who are the customers? What value is provided? Who are the competitors? Then zoom in on subdomains, using the org chart as a first heuristic.
  - *Core signals*: a "secret sauce" (IP, patents, in-house algorithms) or a non-technical edge (talent, design). **Unfortunate heuristic: the worst big ball of mud that everyone hates but the business won't let you rewrite** (replacing it is risky and there's no ready-made alternative) is likely core.
  - *Generic signals*: off-the-shelf products, subscriptions, OSS integrations.
  - *Supporting signals*: the remaining non-replaceable components that give no edge. Their rough code provokes little emotion because it rarely changes.
  - You don't need every subdomain. Focus on those relevant to your systems.
- **Explore the current design**: identify high-level components by **decoupled lifecycles** (what can be evolved, tested, and deployed independently, even inside a monorepo or monolith).
  - *Tactical evaluation*: which subdomains does each component contain, and which logic and architecture patterns does it use? Do they fit the complexity?
  - *Strategic evaluation*: draw a **context map** of the components and flag red flags: several teams on one component, duplicated core implementations, an **outsourced core**, frequently failing integrations, awkward legacy or external models leaking in.
  - Recover lost knowledge with **EventStorming**.
- **Modernization strategy**: avoid the "big rewrite" (rarely succeeds, rarely supported by management).
  1. **Align logical boundaries with subdomains** (namespaces, modules, packages), and extend this to stored procedures (rename them or use per-module DB schemas) and serverless functions. It is safe refactoring, but watch for reflection and dynamic loading by full type name.
  2. **Strategic modernization**: turn logical boundaries into physical bounded contexts *where it pays off*: several teams on one codebase, or conflicting models. Then fix integrations: partnership that no longer works → customer–supplier; **ACL** against legacy models or volatile upstreams; **OHS** when implementation changes ripple to consumers; **separate ways** for non-core functionality that causes friction.
  3. **Tactical modernization**: first fix the most painful mismatches, meaning **core subdomains implemented with transaction script or active record**.
- **Strangler pattern** (strangler fig): build a new bounded context for new requirements, migrate the legacy functionality gradually, and freeze the legacy system (hotfixes only). A **façade** routes each request to legacy or new and is removed once migration completes. The new and legacy contexts may **temporarily share a database** (to avoid distributed transactions), but only until legacy is retired, the sooner the better.
- **Refactoring in place** (the alternative):
  - **Never go TS or AR straight to an event-sourced domain model.** Go to **state-based aggregates** first and get the boundaries right. Fixing wrong transaction boundaries in an event-sourced aggregate is far harder.
  - Introduce domain model elements gradually: **value objects first** (cheap complexity reduction), then gather logic, then analyze consistency requirements (strong vs. eventual, which are *business* decisions), then design aggregates.
  - Protect new code with an **ACL**, and protect consumers with an **OHS** and published language.

## Key Concepts
- **Pragmatic DDD**: "DDD is not about aggregates or value objects. It's about letting your business domain drive software design decisions." Using other tactical patterns is fine.
- **Undercover DDD**: use DDD as a personal engineering toolbox, not an organizational initiative.

## Mental Models
- **Think big, start small** (Evans: not all of a large system will be well designed, so choose where to invest).
- **Appeal to logic, not authority**: explain *why* a pattern exists rather than "the DDD book says so".
- **Let domain experts sell event sourcing**: show them state-based vs. event-based models, and they usually become its advocates.

## Reference Tables

**"Why" arguments for selling tactical patterns**

| Question | Logical answer |
|---|---|
| Why explicit transaction boundaries? | To protect data consistency |
| Why only one aggregate per transaction? | To keep the consistency boundaries correct |
| Why no external state modification? | To keep logic colocated and not duplicated |
| Why not move logic into stored procedures? | Duplicated, distant logic drifts out of sync and corrupts data |
| Why small aggregates? | Wide transactional scope increases complexity and hurts performance |
| Why event sourcing instead of logfiles? | Logfiles give no long-term consistency guarantees |

**Undercover ubiquitous language**: listen to stakeholders, steer away from jargon, question synonyms (different models or the same thing?), talk to experts informally (water cooler, coffee), and use the language in code. Be patient.

## Worked Example
**Exercise answer: "Why can't the aggregate reference all entities so we can traverse the whole domain from one place?"** Because an aggregate is a *transactional* and *consistency* boundary. Including everything makes every transaction huge, kills performance and concurrency, and encourages logic to sprawl. Include only data that must be strongly consistent, and reference the rest by ID.

## Anti-patterns
- **The big rewrite**.
- **Assuming DDD needs greenfield conditions or a team of experts**.
- **All-or-nothing adoption**.
- **Decomposing into tiny bounded contexts prematurely**.
- **Outsourcing or duplicating core subdomains**.
- **Letting the strangler's shared database become permanent**.
- **Appealing to authority** when introducing patterns.

## Key Takeaways
1. The first step in a brownfield project is to analyze the business domain and strategy, then the current design.
2. Align modules with subdomains first. It is cheap and safe, and the prerequisite for everything else.
3. Extract physical bounded contexts only where team or model conflicts justify it.
4. Fix the core first. Strangle or refactor incrementally (value objects → aggregates → event sourcing).
5. DDD can be practiced individually: the ubiquitous language and reasoning from principles.

## Connects To
- **Ch 1**: identifying subdomains. **Ch 4**: integration patterns used in modernization.
- **Ch 10**: heuristics for target patterns. **Ch 11**: migration mechanics.
- **Ch 12**: EventStorming for recovering knowledge.
- **Ch 14**: bounded contexts vs. microservices when extracting.
- **Appendix A**: a real brownfield-like journey.

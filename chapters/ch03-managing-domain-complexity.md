# Chapter 3: Managing Domain Complexity

## Core Idea
When domain experts hold conflicting mental models of the same concept, split the ubiquitous language into several smaller ones, each consistent within an explicit **bounded context**. Subdomains are *discovered*. Bounded contexts are *designed*.

## Frameworks Introduced
- **Bounded Context**: the consistency boundary of a ubiquitous language and the model it represents. Terms, principles, and rules are consistent only *inside* it.
  - When to use: whenever terminology conflicts or a model would otherwise grow into a jack-of-all-trades model.
  - How: find where meanings diverge (that gives the *widest* possible boundary), then optionally decompose further for team, lifecycle, scaling, or other non-functional reasons.
- **Three boundaries in one pattern**:
  1. **Model boundary**: where a ubiquitous language applies.
  2. **Physical boundary**: each bounded context is a separate service or project, implemented, versioned, and evolved independently, with its own tech stack. Subdomains inside it are logical boundaries (namespaces, modules, packages).
  3. **Ownership boundary**: exactly **one team per bounded context**. One team *may* own several contexts. Teams integrate through explicit contracts, not implicit assumptions.
- **Subdomains vs. bounded contexts**: subdomains come from business strategy (problem space, discovered). Bounded contexts are a solution-space design decision. A 1:1 mapping is valid but not mandatory, and several models of the same subdomain can coexist.

## Key Concepts
- **Ubiquitous language refined**: "ubiquitous" means ubiquitous *within its bounded context*, not across the organization. It is not universal.
- **Inconsistent models**: "Lead" in marketing is an *event* (contact details received). In sales it is a *long-running process* (the full sales lifecycle).
- **Enterprise-wide ERD**: a single model for everything, "suitable for everything but effective for nothing."
- **Semantic domain**: an area of meaning and the words used to talk about it (monitor, port, and processor differ between software and hardware). This is the linguistic root of bounded contexts.
- **Size is not a goal**: models must be *useful*. Wider means harder to keep consistent. Narrower means more integration overhead.

## Mental Models
- **The map metaphor**: a model without a boundary expands into a copy of the real world, so defining the boundary is part of modeling.
- **The tomato**: a fruit in botany, a vegetable in cooking, a vegetable in US tax law (1893 Supreme Court ruling), and "a feedback mechanism" in theater. The same word gives different valid models per context.
- **Newton vs. Einstein**: contradictory theories, each useful in its own context. Utility, not truth, is the test.
- **The cardboard fridge**: a piece of cardboard cut to the fridge's footprint solves "does it fit through the door?". A tape measure solves "is it too tall?". Two simple purpose-built models beat one 3D model (over-engineering). A LiDAR+AR app would be the *generic subdomain* solution.

## Worked Example
**Telemarketing company: resolving the "lead" conflict**
- *Option 1: one enterprise model.* Bringing sales' complex lead into marketing over-engineers marketing. Simplifying it for marketing under-engineers sales.
- *Option 2: prefixed terms* ("marketing lead" / "sales lead") in one model. This adds cognitive load (which one do I use?) and doesn't match how people actually talk.
- *DDD solution:* two bounded contexts, **Marketing** and **Sales**, each with its own consistent meaning of "lead". Later, if Sales grows too large or needs an independent lifecycle or scaling, split it further (for example a separate Optimization context). Team 1 can own Marketing and Optimization while Team 2 owns Sales.

## Anti-patterns
- **One model to rule them all** (the wall-sized ERD): complexity in filtering, finding, and keeping data consistent.
- **Context prefixes as a substitute for bounded contexts**: misaligned with the language and easy to misuse.
- **Splitting coherent functionality across bounded contexts**: every change then needs simultaneous changes and deployments across them. Keep coherent use cases that share data together (the same rule as for subdomains, Ch 1).
- **Two teams on one bounded context**: leads to implicit assumptions and accidental coupling.
- **Chasing small contexts for their own sake**: integration overhead grows.

## Key Takeaways
1. Conflicting mental models are a signal to draw a bounded context, not a problem to normalize away.
2. Language consistency gives the *maximum* boundary. You may cut smaller for organizational or non-functional reasons.
3. Bounded contexts are deployable units with independent lifecycles and a single owning team.
4. Subdomains are discovered (business). Bounded contexts are designed (engineering). Don't conflate them.
5. Multiple models of the same concept are fine, even desirable, when they serve different problems.

## Connects To
- **Ch 2**: the ubiquitous language whose consistency boundary this chapter defines.
- **Ch 4**: how bounded contexts integrate (context map patterns).
- **Ch 10**: heuristic: start with wider contexts when uncertain, especially around the core.
- **Ch 11**: splitting contexts as the domain grows.
- **Ch 14**: bounded contexts as the widest valid microservice boundary.

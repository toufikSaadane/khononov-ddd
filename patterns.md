# Patterns — Learning Domain-Driven Design (Khononov)

## Strategic: Integration (Ch 4)
**Partnership**. **When**: same team or tightly collaborating teams. **How**: ad hoc two-way coordination plus CI. **Trade-offs**: needs high commitment; poor fit for distributed teams.
**Shared kernel**. **When**: duplication costs more than coordination (volatile core), legacy decomposition, or making contracts explicit within one team. **How**: minimal shared code, with integration tests on every change. **Trade-offs**: coupled lifecycles; bends one-team ownership.
**Conformist**. **When**: upstream dictates and its model is standard or good enough. **How**: use the upstream model directly. **Trade-offs**: you lose model autonomy.
**Anticorruption layer**. **When**: core downstream, messy legacy, or volatile upstream. **How**: translate upstream into your model (stateless proxy or stateful). **Trade-offs**: translation code to maintain.
**Open-host service**. **When**: the supplier protects its consumers. **How**: a published language decoupled from internals, possibly multi-versioned. **Trade-offs**: the supplier maintains the translation.
**Separate ways**. **When**: politics, a cheap generic solution, or irreconcilable models. **How**: duplicate. **Trade-offs**: never for the core.

## Tactical: Business Logic (Ch 5–7)
**Transaction script**. **When**: simple logic and data (supporting, ETL, adapters). **How**: one transactional procedure per operation. **Trade-offs**: duplicated logic as complexity grows.
**Active record**. **When**: simple logic over complex data structures. **How**: CRUD objects orchestrated by scripts. **Trade-offs**: logic lives outside the data.
**Domain model**. **When**: complex rules and invariants (core). **How**: value objects, aggregates (one per transaction, ID references, past-tense events), domain services; plain objects. **Trade-offs**: harder to model; boundaries take iterations.
**Event-sourced domain model**. **When**: core plus money, audit, or deep analytics. **How**: load events → rehydrate → command emits events → append with expectedVersion. **Trade-offs**: learning curve, event versioning, needs CQRS.
**Snapshot**. **When**: more than about 10k events per aggregate. **How**: cached projection plus the tail of events. **Trade-offs**: complexity; check the aggregate size first.
**Forgettable payload**. **When**: GDPR deletion in an event store. **How**: encrypt per aggregate and delete the key. **Trade-offs**: key management.

## Tactical: Architecture (Ch 8)
**Layered (+ service layer)**. **When**: TS (3 layers), AR (4 layers). **How**: top-down dependencies. **Trade-offs**: the BLL depends on infrastructure, so it is poor for a domain model.
**Ports & adapters**. **When**: domain model. **How**: DIP; the domain defines ports and infrastructure provides adapters. **Trade-offs**: more indirection.
**CQRS**. **When**: ES-DM (mandatory) or several persistent models. **How**: command model plus read-only regenerable projections; sync catch-up first, async optional. **Trade-offs**: eventual consistency of read models.
**Vertical slices**. **When**: always, inside a bounded context. **How**: pick a pattern per subdomain module. **Trade-offs**: needs a discipline of module boundaries.

## Communication (Ch 9, 15)
**Stateless translation (proxy / API gateway / message proxy)**. **When**: on-the-fly ACL or OHS. **Trade-offs**: none needing storage.
**Stateful translation**. **When**: batching, merging events, or unifying many sources (BFF). **How**: a translator with its own DB, or stream processing. **Trade-offs**: more infrastructure.
**Outbox**. **When**: publishing any domain event. **How**: commit state and events atomically; a relay polls or tails the log, publishes, and marks them. **Trade-offs**: at-least-once, so consumers must deduplicate.
**Saga**. **When**: linear cross-aggregate or cross-context processes. **How**: events → commands, plus compensation; record commands as events for the outbox. **Trade-offs**: eventual consistency.
**Process manager**. **When**: branching, stateful workflows (contains if-else). **How**: an explicitly instantiated aggregate issuing commands. **Trade-offs**: a central coordinator.
**Event notification / ECST / public domain events**. **When**: last-write reads plus security / eventual-consistency replication / curated business facts. **Trade-offs**: extra query / staleness / implementation coupling if internal events leak.
**Consumer-driven contract**. **When**: several consumers project the same model from your events. **How**: the producer publishes that projection in its published language. **Trade-offs**: the producer owns more.

## Practice and Evolution (Ch 11–13, 16)
**EventStorming**. **When**: language, process modeling, legacy knowledge recovery, onboarding. **How**: 10 steps from events to bounded contexts. **Trade-offs**: wasted on trivial processes.
**Private-setter refactoring (AR → DM)**. **How**: make setters private, let the compiler show leaked logic, move it inside, then find aggregates.
**Migration events vs. generated history**. **When**: moving to event sourcing. **Trade-offs**: explicit gaps vs. fabricated history.
**Strangler + façade**. **When**: replacing legacy gradually. **How**: new context, façade routing, temporary shared DB. **Trade-offs**: the shared DB must be temporary.
**Align modules with subdomains**. **When**: the first brownfield step. **Trade-offs**: watch reflection and stored-procedure naming.
**Data mesh**. **When**: analytical data at scale. **How**: OLAP per bounded context, output ports (OHS), CQRS versions, platform team, federated governance.

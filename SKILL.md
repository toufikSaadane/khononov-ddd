---
name: khononov-ddd
description: "Knowledge base from \"Learning Domain-Driven Design\" by Vlad Khononov. Use when applying Khononov's frameworks for subdomains (core/supporting/generic), ubiquitous language, bounded contexts and context mapping, aggregates and event sourcing, architectural/communication patterns (CQRS, ports & adapters, outbox, saga), microservice boundaries, EventStorming, or data mesh; when studying the book; or when referencing its concepts."
---

<!-- argument-hint: [topic, framework name, or chapter number] -->

# Learning Domain-Driven Design: Aligning Software Architecture and Business Strategy
**Author**: Vlad Khononov | **Pages**: ~340 | **Chapters**: 16 + Appendix A | **Generated**: 2026-11-30

## How to Use This Skill

- **Without arguments**: load the core frameworks below for reference
- **With a topic**: ask about `aggregates`, `outbox`, `microservices`, and so on; I find and read the relevant chapter
- **With a chapter**: ask for `ch06`; I load that chapter file
- **Browse**: ask "what chapters do you have?" to see the full index

When you ask about a topic not covered in Core Frameworks below, I read the relevant chapter file before answering. For design decisions, check [cheatsheet.md](cheatsheet.md) first.

---

## Core Frameworks & Mental Models

**The one-line thesis**: let the business domain drive software design. DDD is *not* about aggregates or value objects. It is about aligning design with business strategy. Strategic design answers *what* and *why*. Tactical design answers *how*.

### 1. Subdomain types drive everything (Ch 1, 10)
- **Core**: what the company does differently from competitors. Complex, volatile, emergent. Build it **in-house** with your best people and advanced patterns. Never outsource or buy it.
- **Generic**: complex but **already solved**, done the same way everywhere (authentication, encryption, accounting). **Buy or adopt** it.
- **Supporting**: simple (CRUD/ETL), no competitive edge, no ready-made solution. Build it cheaply or outsource it; a good place to train juniors.
- Tests: "Would someone pay for it as a side business?" (core). "Is it cheaper to hack it than to integrate something?" (supporting rather than generic).
- Distill subdomains down to **coherent use cases** (same actor, entities, data), especially the core.
- Subdomain types **change** in all six directions (Ch 11). Implementation **pain** is the signal.

### 2. Ubiquitous language and bounded contexts (Ch 2, 3)
- Speak the **business's** language, one meaning per term, everywhere (talk, docs, tests, code). Synonyms hide distinct concepts. Avoid technical jargon.
- When experts' models conflict ("lead" as an event in marketing vs. a process in sales), split the language into **bounded contexts**. A bounded context is a model boundary, a **physical** boundary (separate deployable), and an **ownership** boundary (**one team**).
- **Subdomains are discovered; bounded contexts are designed.** A 1:1 mapping is optional.
- Language consistency sets the *widest* boundary. Size by usefulness: start **wide** around a volatile core and narrow as knowledge grows.

### 3. Integration follows team dynamics (Ch 4, 9)
- Cooperation: **partnership**, **shared kernel** (minimal, CI-tested; only when duplication costs more than coordination).
- Customer–supplier: **conformist**, **anticorruption layer** (protect a core or escape a legacy mess), **open-host service** (published language, versioned).
- **Separate ways**: duplicate instead of integrating. **Never for the core.**
- Keep a living **context map**. It also exposes organizational problems.

### 4. Match the business logic pattern to complexity (Ch 5–7, 10)
1. Money, audit log, or deep analytics → **event-sourced domain model**
2. Complex rules or invariants → **domain model** (value objects, aggregates, domain services)
3. Complex data structures → **active record**
4. Otherwise → **transaction script** (must be truly transactional; beware implicit distributed transactions and use idempotency or optimistic concurrency)
- **Aggregates**: consistency and transaction boundary; **one aggregate per transaction**; change state only through commands; include only what must be **strongly consistent**; reference others **by ID**; past-tense **domain events**; version-based concurrency.
- **Value objects** whenever possible (immutable, behavior-rich; *money*). They reduce **degrees of freedom**.
- **Event sourcing**: events are the source of truth, and you can derive many projections at any point in time. Snapshot only above ~10k events. Use forgettable payload for GDPR.

### 5. Architecture follows the logic pattern (Ch 8, 10)
- TS → layered (3). AR → layered + service layer. DM → **ports & adapters**. ES-DM → **CQRS** (mandatory).
- CQRS: one strongly consistent command model plus read-only, **regenerable** projections. Implement **synchronous catch-up** projections first. Commands *may* return data from the command model.
- Apply patterns **per vertical slice/subdomain**, not system-wide. Testing: DM/ES → pyramid. AR → diamond. TS → reversed pyramid.

### 6. Reliable communication (Ch 9, 15)
- **Outbox**: commit state and events atomically, then a relay publishes them (at-least-once, so consumers must be idempotent).
- **Saga**: event → command with compensation (linear). **Process manager**: explicit, stateful, branching ("if it has if-else, it's a process manager").
- Event types: **notification** (terse, then query; last-write reads, security), **ECST** (state replication; eventual consistency OK), **domain event** (keep it mostly **private**; publish a curated **public** set).
- Avoid **temporal, functional, and implementation coupling**. Use consumer-driven contracts in a published language. Assume the network is slow and messages arrive duplicated and out of order.

### 7. Microservices are deep modules (Ch 14)
- Micro means a micro **public interface**, not micro code. Balance **local** and **global** complexity.
- Bounded context = widest valid boundary (largest valid monolith). Aggregate = narrowest (usually too shallow). **Subdomain = safe default.**
- Wider than a bounded context gives a big ball of mud. Narrower than a microservice gives a distributed big ball of mud. OHS and a standalone ACL make services deeper.

### 8. Practice (Ch 11–13, 16, App A)
- **EventStorming**: 10 steps from domain events to bounded contexts. Its main value is shared knowledge.
- Brownfield: analyze the business, map the current design, **align modules with subdomains**, extract contexts where valuable, fix core-on-TS/AR first, **strangle** or refactor incrementally (TS → AR → DM → ES; never AR → ES directly).
- **Data mesh** = DDD for analytical data: an OLAP model per bounded context, data as a product (OHS), CQRS versions, platform team, federated governance.
- Marketnovus lesson: from "aggregates everywhere" to "**ubiquitous language everywhere**". Never split an aggregate across teams or contexts.

---

## Chapter Index

| # | Title | Key Frameworks |
|---|-------|----------------|
| [ch01](chapters/ch01-analyzing-business-domains.md) | Analyzing Business Domains | Core/generic/supporting, distillation, domain experts |
| [ch02](chapters/ch02-discovering-domain-knowledge.md) | Discovering Domain Knowledge | Ubiquitous language, models, Gherkin, glossary |
| [ch03](chapters/ch03-managing-domain-complexity.md) | Managing Domain Complexity | Bounded context, subdomain vs. context, ownership |
| [ch04](chapters/ch04-integrating-bounded-contexts.md) | Integrating Bounded Contexts | Partnership, shared kernel, conformist, ACL, OHS, separate ways, context map |
| [ch05](chapters/ch05-implementing-simple-business-logic.md) | Implementing Simple Business Logic | Transaction script, active record, idempotency |
| [ch06](chapters/ch06-tackling-complex-business-logic.md) | Tackling Complex Business Logic | Domain model, value object, aggregate, domain service, degrees of freedom |
| [ch07](chapters/ch07-modeling-the-dimension-of-time.md) | Modeling the Dimension of Time | Event sourcing, event store, projections, snapshot, forgettable payload |
| [ch08](chapters/ch08-architectural-patterns.md) | Architectural Patterns | Layered, ports & adapters, CQRS, projections, vertical slices |
| [ch09](chapters/ch09-communication-patterns.md) | Communication Patterns | Model translation, outbox, saga, process manager |
| [ch10](chapters/ch10-design-heuristics.md) | Design Heuristics | Context sizing, tactical decision tree, testing strategies |
| [ch11](chapters/ch11-evolving-design-decisions.md) | Evolving Design Decisions | Subdomain transitions, TS→AR→DM→ES, migration events, growth |
| [ch12](chapters/ch12-eventstorming.md) | EventStorming | 10-step process, color legend, facilitation |
| [ch13](chapters/ch13-ddd-in-the-real-world.md) | DDD in the Real World | Brownfield analysis, strangler, undercover DDD |
| [ch14](chapters/ch14-microservices.md) | Microservices | Deep modules, local/global complexity, safe boundaries |
| [ch15](chapters/ch15-event-driven-architecture.md) | Event-Driven Architecture | Notification/ECST/domain events, coupling types, public/private events |
| [ch16](chapters/ch16-data-mesh.md) | Data Mesh | OLAP facts/dimensions, DWH vs. lake, 4 data mesh principles |
| [ch17](chapters/ch17-appendix-a-case-study.md) | Appendix A: Case Study | Marketnovus' 5 contexts, reverse mapping |

## Topic Index

- **Active record** → ch05, ch10, ch11
- **Aggregate / aggregate root** → ch06, ch11, ch14
- **Anemic domain model** → ch05, ch17
- **Anticorruption layer** → ch04, ch09, ch13, ch14
- **API gateway** → ch09
- **Big ball of mud (distributed)** → ch11, ch14, ch15
- **Bounded context** → ch03, ch10, ch14
- **Brownfield / legacy modernization** → ch13, ch11
- **Commands vs. events** → ch06, ch12, ch15
- **Context map** → ch04, ch13
- **Core / generic / supporting** → ch01, ch11, ch17
- **CQRS** → ch08, ch07, ch16
- **Data mesh / OLAP / data warehouse / data lake** → ch16
- **Deep modules** → ch14
- **Domain events** → ch06, ch07, ch15
- **Domain experts** → ch01, ch02
- **Domain service** → ch06
- **Event notification / ECST** → ch15
- **Event sourcing / event store** → ch07, ch11
- **EventStorming** → ch12, ch13
- **Idempotency / optimistic concurrency** → ch05, ch06, ch07
- **Layered architecture / service layer** → ch08
- **Microservices** → ch14, ch17
- **Open-host service / published language** → ch04, ch09, ch14, ch15, ch16
- **Outbox** → ch09, ch15
- **Ports & adapters (hexagonal / clean / onion)** → ch08
- **Process manager / saga** → ch09
- **Shared kernel / partnership / conformist / separate ways** → ch04, ch11
- **Snapshot / forgettable payload** → ch07
- **Strangler pattern** → ch13
- **Subdomain transitions** → ch11, ch17
- **Testing strategy (pyramid / diamond)** → ch10
- **Transaction script** → ch05, ch10
- **Ubiquitous language** → ch02, ch03, ch13, ch17
- **Value object** → ch06, ch11

## Supporting Files

- [glossary.md](glossary.md): all key terms with definitions
- [patterns.md](patterns.md): all techniques and design patterns
- [cheatsheet.md](cheatsheet.md): decision rules, thresholds, smells
- Source PDF: `~/Sites/books/Software-Architecture-and-Design/Learning Domain-Driven Design (Vlad Khononov).pdf` (grep a `pdftotext` extraction for depth the chapter files leave out)

---

## Scope & Limits

This skill covers the book's content only (Appendix B, the exercise answers, is not summarized). Code samples in the book are C#, and the concepts are language-agnostic. For hands-on implementation in your codebase, combine this skill with project-specific tools. For topics beyond this book (for example Evans' or Vernon's DDD books), use related skills or ask the agent directly. 146 source images (diagrams and figures) were not read; their content is captured only as far as the surrounding text describes it.

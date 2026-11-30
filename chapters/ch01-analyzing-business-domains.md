# Chapter 1: Analyzing Business Domains

## Core Idea
Before designing software, map the company's business domain into subdomains and classify each as **core, generic, or supporting**. The type decides who builds it, how, and with how much engineering effort.

## Frameworks Introduced
- **Business domain**: a company's main area of activity, meaning the service it provides to clients. A company can operate in several (Amazon: retail plus cloud), and its domains can change over time (Nokia).
- **Subdomain**: a fine-grained area of business activity. All subdomains together make up the business domain. No single subdomain makes a company succeed; they have to work together.
- **The three subdomain types**:
  - **Core**: what the company does *differently* from competitors (inventions, smart optimizations, know-how). It is complex by nature, because a simple core gives only a short-lived advantage.
  - **Generic**: activities every company does the same way (authentication, encryption, accounting). They are complex but **already solved**, and battle-tested solutions exist.
  - **Supporting**: activities that support the business but give no advantage. The logic is simple: CRUD and ETL.
- **Distilling subdomains**: start from departments (coarse grained), then drill down. A "generic" customer-service department can contain a **core** incident-routing algorithm, a **supporting** shift scheduler, and **generic** help-desk and telephony systems.
  - When to stop: when you reach **subdomains as coherent use cases**, meaning use cases that share the same actor, the same business entities, and closely related data.
  - Distill **core** subdomains as far as possible. Stop early on supporting and generic ones once further drilling reveals no new design-relevant insight (for example, when all children have the parent's type).

## Key Concepts
- **Competitive advantage**: only core subdomains provide it. That advantage can be non-technical (jewelry *design* is core and the online shop is generic).
- **Known unknowns**: the author's name for generic subdomains. You know you lack the knowledge, and it is readily available.
- **Domain experts**: the people who represent the business and are its source of knowledge. Usually they write the requirements or are the end users. They are *not* the analysts or the engineers.
- **Core subdomain vs. core domain**: the author prefers "core *sub*domain", because subdomains change type over time (Ch 11).
- **Focus on the essentials**: name the business functions that have nothing to do with software, acknowledge them, and set them aside.

## Mental Models
- **Side-business test**: "Would someone pay for this on its own?" If yes, it is core. Otherwise it is supporting.
- **Build-vs-integrate test**: "Is it cheaper and simpler to hack our own than to integrate an external solution?" If yes, it is supporting. Otherwise it is generic.
- **Logic-shape test**: CRUD screens and data shuffling mean supporting. Complex algorithms, rules, invariants, and orchestrated processes mean core.
- **Supporting/generic is a gray zone**: the type depends on whether integrating an existing solution is cheaper than building one.

## Reference Tables

| Subdomain | Competitive advantage | Complexity | Volatility | Implementation | Problem |
|---|---|---|---|---|---|
| Core | Yes | High | High | In-house | Interesting |
| Generic | No | High | Low | Buy / adopt | Solved |
| Supporting | No | Low | Low | In-house / outsource | Obvious |

**Staffing and strategy implications**
- **Core**: build in-house with your most skilled engineers and advanced techniques. Never outsource or buy it, because competitors could do the same, and cutting corners leads to unmaintainable code.
- **Generic**: buy off-the-shelf or adopt open source.
- **Supporting**: build it yourself, because no ready-made solution exists. Use rapid application development frameworks. It is a good place to train juniors and a good candidate for outsourcing.

## Worked Example
**Gigmaster** (ticket sales; recommends nearby gigs from music libraries and social profiles; privacy-focused):
- *Core*: recommendation engine, data anonymization, mobile app UX (inferred).
- *Generic*: encryption, accounting, clearing, authentication and authorization.
- *Supporting*: integrations with streaming services and social networks, the "attended gigs" log module.
- *Decisions*: build the core in-house with top techniques (it changes most often); use off-the-shelf or OSS for the generic ones; outsource the integrations and the attended-gigs module.

**BusVNext** (cab-like bus rides; routes adjusted on the fly):
- *Core*: routing (a travelling-salesman variant tuned to prioritize fast pickups), ride-data analysis, app UX, fleet management.
- *Generic*: traffic conditions (third party), accounting, billing, authorization.
- *Supporting*: promotions and discount management (CRUD over coupon codes), which can be outsourced.

## Anti-patterns
- **Treating a department as a single subdomain**: hides the core gems inside "generic" areas.
- **Outsourcing or buying a core subdomain**: gives away the competitive edge and slows down evolution.
- **Over-engineering supporting subdomains**: adds accidental complexity where the logic is obvious.
- **Asking the CEO for "the subdomains"**: the business doesn't think in these terms, so you have to do the analysis yourself.

## Key Takeaways
1. Subdomains are already there, defined by business strategy. Your job is to discover and classify them.
2. Subdomain type drives build/buy/outsource, staffing, and engineering rigor.
3. Core subdomains are complex, volatile, and emergent. Expect to iterate.
4. Distill until you reach coherent use cases, but only where it pays off (mostly in the core).
5. Domain experts are the source of business knowledge. Learn from them, not from proxies.

## Connects To
- **Ch 2**: once subdomains are known, gather domain knowledge through a ubiquitous language.
- **Ch 3**: subdomains (discovered) vs. bounded contexts (designed).
- **Ch 10**: subdomain type is the input to the tactical design decision tree.
- **Ch 11**: subdomains change type (core to generic, supporting to core, and so on).
- **Appendix A**: a real case where misclassifying subdomains caused failures.

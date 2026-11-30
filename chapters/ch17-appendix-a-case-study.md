# Appendix A: Applying DDD — A Case Study (Marketnovus)

## Core Idea
The real (now defunct) start-up **Marketnovus** made "every possible DDD mistake" across five bounded contexts. Its journey shows that the ubiquitous language is DDD's true "core subdomain", that subdomain types must be identified *and* re-checked, and that boundaries should start wide. In short, it went **from "aggregates everywhere" to "ubiquitous language everywhere."**

## Frameworks Introduced
- **Reverse-mapping trick** (the author's way to fool-proof subdomain identification):
  1. Choose the business logic pattern that fits the requirements *as they are* (no speculation, no gold plating).
  2. Map that pattern to a subdomain type.
  3. Check that type against the business vision.
  - "Core" by the business but hackable in a day? Look for finer-grained subdomains, or question the business viability.
  - "Supporting" by the business but needing a domain model or event sourcing? Either **accidental business complexity** (simplify the requirements) or a **hidden competitive edge** the business hasn't recognized yet (as happened with bonuses).
- **Boundary strategies tried**:
  - **Linguistic**: marketing vs. CRM, protecting the ubiquitous languages. Worked.
  - **Subdomain-based**: event crunchers, bonuses. Worked.
  - **Entity-based**: limited success (failed in the marketing hub, worked elsewhere).
  - **"Suicidal"**: splitting an aggregate across two contexts. **Never.**
  - Lesson: extracting services from a larger one is safer than starting too small. **The less you know, the wider the initial boundary.** Stay within the safe zone (Ch 14).
- **The final workflow**: build the ubiquitous language with experts; split into bounded contexts on linguistic conflicts; identify subdomains and types within each; choose tactics by heuristics; check the types against the tactics and discuss mismatches with the business; decompose further as knowledge grows.

## Key Concepts
- **Anemic domain model**: aiming for a domain model but ending up with active records plus a fat service layer.
- **Accidental complexity**: technical complexity greater than business complexity (over-engineering).
- **Don't ignore pain**: implementation pain signals that the model or the subdomain type has changed.

## Worked Example
**The five bounded contexts**

| # | Context | Initial assumption → design | What happened | Lesson |
|---|---|---|---|---|
| 1 | **Marketing** | "Aggregates everywhere" (every noun) in one monolith, actually active records plus a huge service layer | **Business success**: delivered fast | A strong ubiquitous language compensated for a flawed architecture |
| 2 | **CRM** | Built its own CRM. First, prefixed "aggregates" (`CRMLead`/`MarketingLead`), so they split into Marketing and CRM contexts and attempted by-the-book aggregates. Slow, so management offloaded features to **DBAs writing stored procedures** | An implicit context **cut through the Lead aggregate**: two teams, two vocabularies, duplicated rules that drifted apart, years of **data corruption**, and Lead eventually rewritten | Never split an aggregate; one team per context; the language matters most |
| 3 | **Event crunchers** | Extracted an implicit subdomain spread across Marketing and CRM. Seen as supporting, so layered + transaction scripts, *no investment in the language* | BI "flags" grew into complex rules and invariants, so it **became core** and a big ball of mud. A year later, rewritten as an **event-sourced domain model** | Invest in the language even for supporting subdomains; watch for the TS → core drift |
| 4 | **Bonuses** (commissions) | Supporting, so active record + a smart service layer | Analysts kept optimizing (tiers, goals), turning it into a ball of mud with money bugs. **Became core**, rewritten as an **event-sourced domain model** | *Because* it had a ubiquitous language, the growing complexity of the language revealed the need to redesign **much earlier** |
| 5 | **Marketing hub** | Business said core, so **ES-DM + CQRS + microservices around aggregates** | Chatty services, a **distributed monolith**. The logic was actually simple (active records would have done): the edge was *business relationships*, not algorithms | The software aspect was **supporting**; over-engineering is accidental complexity; aggregates make poor service boundaries |

**Subdomain transitions observed**: supporting → core (event crunchers, bonuses); supporting → generic (the creative catalog replaced by OSS); core → generic (lead scoring replaced by a cloud ML managed service); core → supporting (the marketing hub software).

**The evolution of their understanding of DDD**: (1) tactical patterns only → (2) + ubiquitous language and bounded contexts, but a "proper domain model everywhere" → (3) the classic view: language + bounded contexts + subdomain types, each designed according to its needs.

## Anti-patterns
- **Every noun becomes an aggregate**.
- **Offloading part of an aggregate's logic to another team or technology** (stored procedures).
- **Skipping the ubiquitous language for "simple" subdomains**.
- **Trusting the business label "core" without checking actual logic complexity**.
- **Microservice-per-aggregate**.
- **Ignoring implementation pain**.

## Key Takeaways
1. The ubiquitous language is not optional for any subdomain type, and it was the best predictor of project success.
2. Fixing a language that is already spoken is far harder than fixing code (conflicting CRM terms lingered for years).
3. Identify subdomains at the granularity relevant to *your software*. The business's "core" may live outside the software.
4. Use the reverse mapping (pattern → type → business vision) to start useful conversations with the business.
5. Start wide, decompose with knowledge, and never split an aggregate.
6. DDD helped a chaotic "start-up mode" company keep delivering. It became profitable and was acquired by its biggest client.

## Connects To
- **Ch 1, 11**: subdomain types and their evolution (every transition appears here).
- **Ch 2–3**: language and bounded contexts (Marketing/CRM split, the Lead disaster).
- **Ch 5–7**: TS/AR → ES-DM rewrites.
- **Ch 10**: the decision tree and the reverse mapping.
- **Ch 14**: aggregate-sized microservices become a distributed monolith.

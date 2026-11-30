# Cheatsheet — Khononov's DDD Decision Rules

## 1. Classify the subdomain (Ch 1)
| Ask | Yes → | No → |
|---|---|---|
| Would someone pay for it on its own? Is it hard for competitors to copy? | **Core** | ↓ |
| Is integrating a ready-made solution cheaper than hacking our own? | **Generic** | **Supporting** |
- Core → in-house, top engineers, advanced patterns, never outsource. Generic → buy or OSS. Supporting → RAD/CRUD, juniors, outsourcing OK.
- **Smell**: the worst ball of mud that the business won't let you rewrite is probably core.

## 2. Tactical decision tree (Ch 10)
1. Money, audit log, or deep analytics? → **ES domain model + CQRS + test pyramid**
2. Complex rules or invariants? → **Domain model + ports & adapters + pyramid**
3. Complex data structures? → **Active record + layered with service layer + test diamond**
4. Else → **Transaction script + 3-layer + reversed pyramid**
- Several persistent models needed? Add **CQRS** to any of these.
- **Mismatch** (core fits TS/AR, or supporting needs a DM)? Re-examine the subdomain with the business (App A reverse mapping).

## 3. Bounded context sizing (Ch 3, 10, 14)
- Widest = where the language stays consistent. Narrowest valid service = deep microservice. Never split an aggregate.
- Uncertain or volatile core → **start wide**, include its closest collaborators, and split later as knowledge grows.
- Split when: a new team, conflicting models, independent lifecycle or scaling.
- **Safe microservice default = subdomain.** An aggregate as a service is usually shallow.
- One team per context. A team may own several.

## 4. Pick the integration pattern (Ch 4)
| Situation | Pattern |
|---|---|
| Teams collaborate well | Partnership |
| Duplication costs more than coordination; or legacy split | Shared kernel (minimal + CI tests) |
| Upstream dictates, model is fine | Conformist |
| Upstream dictates; you're core, or it's legacy or volatile | **ACL** |
| You're the supplier and want to protect consumers | **OHS** + published language |
| Politics, cheap generic, or irreconcilable models (**not core**) | Separate ways |

## 5. Aggregate design rules (Ch 6)
- Include only data that **must be strongly consistent**. Reference others **by ID**.
- **One aggregate per transaction.** A domain service is **not** a loophole.
- State changes only through commands. Store a version and update `WHERE version = expected`.
- Membership test: would eventually consistent data here cause invalid state? If yes, it goes inside.
- Past-tense domain events. Publish **via outbox** only.
- Value objects for everything describable by value, *especially money*.

## 6. Communication choices (Ch 9, 15)
- Need the last-written state, or sensitive data → **event notification + query**.
- Eventual consistency OK, local cache → **ECST**.
- Internal modeling → domain events (**private**). Publish a curated **public** set.
- Linear flow, no branching → **saga**. If-else or explicit start → **process manager**.
- Assume: slow network, crashes, duplicates, reordering. Use outbox + idempotent consumers.

## 7. Thresholds and defaults
- Snapshot only above **~10,000 events per aggregate** (typical lifetime < 100).
- EventStorming: **≤10 people in person, ≤5 remote**, 2–4 hours, no chairs.
- CQRS: **always sync (catch-up) projections**, async optional.
- Refactor path: **TS → AR → DM → ES-DM**. Never jump from AR straight to ES (fix aggregate boundaries in a state-based model first).

## 8. Tells and smells
| You see… | It means… |
|---|---|
| Prefixed names (`CRMLead`, `MarketingLead`) | Missing bounded context |
| Synonyms (user/account/visitor) | Distinct concepts hiding |
| Changes always span several contexts | Wrong boundaries (or too narrow) |
| Chatty services that can't finish alone | Distributed monolith; widen or redesign |
| Supporting logic growing complex | Becoming core (if profitable) or accidental business complexity |
| Painful features in TS/AR code | Time to evolve the pattern |
| Consumers projecting the same model from your events | Functional + implementation coupling; publish a consumer-driven contract |
| Sleeps or delays to order processing | Temporal coupling; use a notification trigger |
| Logic in stored procedures or another team's code for one entity | Split aggregate, so data corruption is coming |

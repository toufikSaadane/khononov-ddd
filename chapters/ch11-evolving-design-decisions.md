# Chapter 11: Evolving Design Decisions

## Core Idea
Design decisions must evolve with four **vectors of change**: the business domain (subdomain types change), organizational structure, domain knowledge, and growth. Treat change as a first-class part of design: spot the signals, then refactor the strategic and tactical choices.

## Frameworks Introduced
- **Subdomain type transitions** (BuyIT examples):
  - **Core → Generic**: a vendor commoditizes your edge (DeliverIT sells better route optimization cheaply).
  - **Generic → Core**: you build in-house to gain an edge (BuyIT replaces off-the-shelf inventory with its own demand prediction; Amazon's infrastructure became AWS).
  - **Supporting → Generic**: an open-source or off-the-shelf product appears (a contracts management tool with OCR and full-text search).
  - **Supporting → Core**: optimizing it cuts costs or adds profit. **Symptom**: the business logic keeps getting more complex. If that complexity doesn't add profit, it is *accidental business complexity*.
  - **Core → Supporting**: the complexity isn't profitable, so trim it to the minimum.
  - **Generic → Supporting**: integration costs more than it's worth, so go back to a simple in-house tool.
- **Strategic consequences of a type change**:
  - Becoming core means protecting it with an ACL and OHS. **Separate ways is no longer acceptable**, so integrate, typically as customer–supplier with one owning team. Move the implementation **in-house** (close to the domain knowledge).
  - Core becoming supporting means it can be outsourced, freeing R&D for the core.
- **Tactical migration paths**:
  - **Transaction script → Active record**: when data handling gets painful, encapsulate complex structures in active records.
  - **Active record → Domain model**: when inconsistencies and duplication grow.
    1. Extract **value objects** (immutable structures plus their logic).
    2. **Make all setters private**. The compile errors show where outside code mutates state, so move that logic inside.
    3. Find hierarchies that need strongly consistent invariants. These become **aggregates**, at the smallest viable transaction boundary, referencing others by ID.
    4. Choose each **aggregate root** and make the methods of internal objects private.
  - **Domain model → Event-sourced domain model**: once aggregate boundaries are right, model the lifecycle as events. Hard part: the history of existing data.
    - **Generating past transitions**: synthesize a best-effort event stream that projects to the current state (testable by comparison). Downside: the history is fabricated and incomplete (unknown number of "contacted" events).
    - **Modeling migration events**: a single `migrated-from-legacy` event carrying the current state. It makes missing history *explicit*. Downside: legacy traces stay in the store forever, and every projection must handle them.
- **Organizational change**:
  - More teams means splitting wide bounded contexts (one team per context).
  - Distributed or relocated teams: **Partnership → Customer–Supplier**.
  - Severe communication problems: **Customer–Supplier → Separate Ways** (only acceptable for non-core functionality).
- **Domain knowledge**: when knowledge is low or volatile, use wide boundaries, and narrow them (even into microservices) as it stabilizes. Knowledge can also be *lost* (stale docs, people leaving), which leads to legacy. Recover it with EventStorming (Ch 12).
- **Growth → big ball of mud** (Foote & Yoder): unregulated growth without re-evaluating design. Eliminate **accidental complexity** (from outdated decisions). Manage **essential complexity** with DDD tools.
  - **Subdomains**: re-split using coherent use cases and distill the core further.
  - **Bounded contexts**: keep them focused, not "jack of all trades". **Chatty contexts** (nothing completes without calling another context) signal wrong boundaries, so redesign for autonomy.
  - **Aggregates**: keep them small. Extract data that doesn't need strong consistency into new aggregates, which can reveal hidden models that belong in a new bounded context.

## Key Concepts
- **Pain as a signal**: when the current design makes new features painful, reassess the subdomain type and the patterns.
- **Accidental vs. essential complexity**: the first comes from outdated design, the second is inherent to the domain.
- **Deceptive initial simplicity**: domains look simple until edge cases and invariants appear, which can force a remodel.

## Mental Models
- **Design is never "done"**: re-check the decision tree (Ch 10) whenever an input changes.
- **Every DDD tool is a boundary** (subdomain, bounded context, value object immutability, aggregate consistency), and growth stretches all of them.

## Code Examples
```csharp
// Step 1: make setters private. Compilation fails exactly where logic leaks.
public class Player {
    public Guid Id { get; private set; }
    public int Points { get; private set; }
    // Step 2: move the leaked logic inside
    public void ApplyBonus(int percentage) { Points *= 1 + percentage / 100.0; }
}
// Before, in ApplyBonus.Execute: player.Points *= 1 + percentage/100.0;  (external mutation)
```
```json
{ "lead-id": 12, "event-id": 0, "event-type": "migrated-from-legacy",
  "first-name": "Shauna", "last-name": "Mercia", "phone-number": "555-4753",
  "status": "converted", "last-contacted-on": "2020-05-27T12:02:12.51Z",
  "order-placed-on": "2020-05-27T12:02:12.51Z", "converted-on": "2020-05-27T12:38:44.12Z",
  "followup-on": null }
```
- **What it demonstrates**: the private-setter refactoring technique, and an explicit migration event.

## Reference Tables

| Transition | Trigger | Design response |
|---|---|---|
| Core → Generic | A vendor offers it cheaper or better | Buy or adopt; stop investing in R&D |
| Generic → Core | A strategic bet on differentiation | Build in-house; advanced patterns |
| Supporting → Core | Growing complexity that *adds profit* | In-house; TS/AR → domain model; ACL/OHS; drop separate ways |
| Supporting → Generic | An OSS or product alternative appears | Integrate it |
| Core → Supporting | Complexity not profitable | Simplify; may outsource |
| Generic → Supporting | Integration not worth it | Simple in-house CRUD |

## Anti-patterns
- **Freezing early design decisions** while the business evolves.
- **Piling new features into existing aggregates or contexts** for convenience.
- **Fabricating event history without acknowledging the gaps**.
- **Ignoring chatty bounded contexts**.
- **Letting domain knowledge decay** until the system is "legacy".

## Key Takeaways
1. Subdomain types change in all six directions. Re-assess them regularly.
2. Implementation pain is the main tactical signal that a subdomain's type has changed.
3. Migrate patterns incrementally: TS → AR → DM (private setters, value objects, aggregates) → ES-DM (generated or migration events).
4. Org changes alter integration patterns: partnership → customer–supplier → separate ways.
5. Under growth, keep subdomains distilled, contexts focused, and aggregates small.

## Connects To
- **Ch 1**: subdomain types. **Ch 4**: integration patterns. **Ch 5–7**: the patterns being migrated.
- **Ch 10**: re-run the heuristics after a change.
- **Ch 12**: EventStorming to recover lost knowledge.
- **Ch 13**: modernizing brownfield systems.
- **Appendix A**: the cost of not evolving decisions.

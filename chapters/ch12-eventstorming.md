# Chapter 12: EventStorming

## Core Idea
**EventStorming** (Alberto Brandolini) is a low-tech, collaborative workshop that models a business process as a timeline of **domain events** on sticky notes, then enriches it step by step into commands, policies, aggregates, and bounded contexts. Its main value is **shared knowledge and a ubiquitous language**, not the resulting diagram.

## Frameworks Introduced
- **The 10-step EventStorming process**
  1. **Unstructured exploration**: everyone writes **domain events** (past tense, orange notes) and sticks them up. No ordering, duplicates allowed. Continue until the rate of new events slows.
  2. **Timelines**: order the events. **Happy path first**, then alternative and error flows (branches or arrows). Fix, de-duplicate, and fill gaps.
  3. **Pain points**: mark bottlenecks, manual steps, missing documentation or knowledge (**pink notes rotated 45° into a diamond**). Capture concerns raised at *any* point.
  4. **Pivotal events**: significant events that change context or phase ("order initialized", "order shipped", "order returned"). Mark them with a vertical bar. **They hint at bounded context boundaries.**
  5. **Commands**: what triggers events. Imperative, **light blue notes**, placed *before* the events they produce. Add an **actor** (persona; small **yellow note**) where it is obvious.
  6. **Policies**: automation rules of the form "when event X happens, execute command Y" (**purple notes** between event and command). Can include conditions ("only for VIP customers").
  7. **Read models**: the view an actor uses to decide on a command (screen, report, notification). **Green notes**, placed *before* the command.
  8. **External systems**: anything outside the explored domain that triggers commands or receives events (**pink notes**). By the end, every command is triggered by an actor, a policy, or an external system.
  9. **Aggregates**: group the commands they receive (left) and the events they produce (right) on **large yellow notes**.
  10. **Bounded contexts**: cluster aggregates that are closely related or coupled through policies. These are candidate context boundaries.

## Key Concepts
- **Participants**: anyone with domain knowledge (engineers, domain experts, POs, testers, UX, support). Diversity gives more insight. **Maximum about 10 in person, about 5 remote**.
- **Materials**: a huge modeling space (a wall of butcher paper), plenty of sticky notes in the conventional colors, markers for everyone, healthy snacks (sessions last 2–4 hours), a spacious room with no central table and **no chairs**.
- **Legend**: build a visible color-code legend at the start, as you introduce each element.
- **Variants** (the author's recipe): first a **big-picture** session (steps 1–4) across the business domain, then **process-level** sessions (all 10 steps) for each relevant business process.
- **The output can be a blueprint for an event-sourced domain model**: boundaries, aggregates, and the required domain events.

## Mental Models
- **The process is the product**: aligning mental models, surfacing conflicting models and white spots, and forming the ubiquitous language matter more than the diagram.
- **Read the board left to right as a story**: read model → actor → command → aggregate → event → policy → command…
- **"Learn as much as possible in the shortest time possible"** (Brandolini): invite only key people and respect their time.

## Reference Tables

| Element | Color / shape | Grammar | Position |
|---|---|---|---|
| Domain event | Orange | Past tense ("Order shipped") | Timeline backbone |
| Pain point | Pink, rotated (diamond) | Issue or question | On the problem spot |
| Pivotal event | Vertical bar | — | Between phases |
| Command | Light blue | Imperative ("Submit order") | Before its events |
| Actor | Small yellow | Persona ("Customer") | On the command |
| Policy | Purple | "Whenever X, then Y" (+ condition) | Between event and command |
| Read model | Green | Data view ("Shopping cart") | Before the command |
| External system | Pink | System name ("CRM") | Triggers commands or receives events |
| Aggregate | Large yellow | Noun | Commands on the left, events on the right |

**When to use**: build a ubiquitous language; model a business process (and find aggregate and context boundaries); explore new requirements and edge cases; **recover lost domain knowledge** (legacy); improve an existing process; onboard new team members.
**When not to use**: simple or obvious processes (sequential steps with no interesting logic).

## Worked Example
**Order flow fragment**: Read model "Shopping cart" → actor *Customer* → command **Submit Order** → events *Order initialized*, *Shipping cost calculated* → … → event *Shipment approved* → **policy** → command **Ship Order** → event *Order shipped* → policy notifies the external **CRM**. A pain point "how are airfare prices compared?" marks missing knowledge in a booking flow.

## Anti-patterns
- **Groups that are too large**: people stop contributing.
- **Sitting at a table**: people disengage.
- **Resuming after a break before everyone is back**: always recap the board first.
- **Treating remote sessions like in-person ones**: be more patient, keep groups smaller, run several sessions and merge the results. Go back to in-person when possible (Brandolini objects to remote sessions).
- **Using EventStorming for trivial processes**.

## Facilitation Tips
- Watch the group's energy. Ask questions or move to the next step when momentum drops.
- Make sure everyone participates. Draw quiet people in with questions about the model.
- "EventStorming is like riding a bicycle": you learn by doing it, and you don't need to be a black belt to facilitate.

## Key Takeaways
1. Start with past-tense domain events, put them on a timeline, then add commands, policies, read models, and external systems.
2. Pivotal events and aggregate clusters reveal candidate bounded contexts.
3. Pain points make inefficiencies and knowledge gaps explicit.
4. It is the fastest way to build a ubiquitous language and recover lost knowledge.
5. Big picture first, process-level detail second.

## Connects To
- **Ch 2**: ubiquitous language and tacit knowledge.
- **Ch 3–4**: bounded context discovery.
- **Ch 6–7**: aggregates and domain events; an event-sourced model blueprint.
- **Ch 9**: policies map to sagas and process managers.
- **Ch 11, 13**: recovering domain knowledge in legacy systems.

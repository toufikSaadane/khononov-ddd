# Chapter 4: Integrating Bounded Contexts

## Core Idea
Bounded contexts evolve independently but must integrate through **contracts**. Choose the integration pattern from the *nature of the collaboration between the teams*: cooperation, customer–supplier, or separate ways. Then plot the choices on a **context map**.

## Frameworks Introduced
The six integration patterns fall into three collaboration groups.

**1. Cooperation** (well-established communication: the same team, or teams with interdependent goals)
- **Partnership**: ad hoc, two-way coordination. One team announces an API change and the other adapts. No one dictates the language.
  - Needs: strong commitment, frequent syncs, continuous integration.
  - Poor fit: geographically distributed teams.
- **Shared Kernel**: a limited overlapping model (code) that belongs to several bounded contexts and is kept consistent across all of them.
  - How: shared source files in a monorepo, or a shared library. **Every change triggers integration tests for every affected context.**
  - Scope: as small as possible, ideally only integration contracts and the data structures that cross the boundaries.
  - **When**: only when *cost of duplication > cost of coordination*. That cost grows with volatility, so the pattern naturally shows up around **core** subdomains.
  - Valid cases: partnership impossible (geography, politics); a temporary step while gradually decomposing a legacy system; making contracts explicit between contexts owned by the *same* team (so partnership doesn't wash out the boundaries).
  - Note: it bends the one-team-per-context rule, so it must be justified.

**2. Customer–Supplier** (upstream supplier, downstream customer; both teams can succeed independently, so power is imbalanced)
- **Conformist**: upstream dictates "take it or leave it". Downstream accepts the upstream model. This is justified when the upstream model is an industry standard or simply good enough.
- **Anticorruption Layer (ACL)**: upstream still dictates, but downstream *translates* the upstream model into its own. Use it when:
  - the downstream context holds a **core subdomain**;
  - the upstream model is inefficient or messy (legacy: "conform to a mess and you become a mess");
  - the upstream contract changes often (only the translator changes).
- **Open-Host Service (OHS)**: power favors consumers. The supplier decouples its implementation model from its public interface and exposes a **published language** (integration-oriented, convenient for consumers). It can expose several versions at once so consumers can migrate gradually. It is the mirror image of an ACL: the supplier does the translation.

**3. Separate Ways**: no integration. Duplicate the functionality instead. Reasons:
- communication or political difficulties;
- a **generic** subdomain that is easy to integrate locally (for example a logging framework);
- models so different that conformist is impossible and an ACL would cost more than duplication.
- **Never use separate ways for core subdomains**, because duplicating them defeats the strategy.

## Key Concepts
- **Contract**: a touchpoint between bounded contexts. It affects several parties, so it must be defined and coordinated, and someone must choose *whose language* it uses.
- **Upstream / downstream**: the supplier is upstream, the consumer is downstream.
- **Published language**: the public, integration-oriented protocol of an OHS.
- **Context map**: a visual plot of bounded contexts and the integration patterns between them.

## Mental Models
- **Read the context map as an organizational X-ray**: if every consumer of one team builds an ACL, or every separate-ways relationship clusters around one team, there is an organizational problem.
- **Duplication vs. coordination cost**: a recurring trade-off that decides shared kernel vs. separate ways vs. partnership.
- **Power determines the pattern**: who can dictate the contract? Upstream: conformist or ACL. Consumers: OHS. Nobody (equal partners): partnership or shared kernel.

## Reference Tables

| Pattern | Group | Who translates / owns the contract | Typical trigger |
|---|---|---|---|
| Partnership | Cooperation | Both, ad hoc | Same team, or tightly collaborating teams |
| Shared kernel | Cooperation | Shared code | Duplication costs more than coordination; legacy decomposition |
| Conformist | Customer–supplier | Upstream; downstream accepts | Standard or good-enough upstream model |
| Anticorruption layer | Customer–supplier | Downstream translates | Core downstream, messy legacy, or volatile upstream |
| Open-host service | Customer–supplier | Upstream translates (published language) | Supplier wants to protect consumers |
| Separate ways | None | Nobody (duplicate) | Politics, cheap generic solution, irreconcilable models |

## Worked Example
**Shared kernel for permissions**: an enterprise system has a tailor-made authorization model (permissions granted directly or inherited from org units). Several bounded contexts can modify it, and every change must affect them all. Sharing a minimal kernel (the integration contracts and data structures) with CI integration tests on every change keeps them consistent without merging the contexts.

**Context map maintenance**: introduce the map from day one. Each team updates *its own* integrations, so maintenance is shared. It can be kept as code (Context Mapper). Limitation: a context containing several subdomains may use several patterns at once (for example partnership *and* ACL between the same two contexts).

## Anti-patterns
- **Unjustified shared kernel**: couples lifecycles, and changes cascade.
- **Stale shared kernel**: contexts that rely on old versions corrupt data and fail at runtime.
- **Conforming to a legacy mess**: your model becomes a mess too.
- **Separate ways for the core**: duplicates your most valuable, most volatile logic.

## Key Takeaways
1. Integration patterns follow team dynamics, not just technology.
2. Protect core subdomains with an ACL on the consuming side, or offer an OHS when you are the supplier.
3. Keep a shared kernel minimal and continuously integration-tested.
4. Separate ways is legitimate for generic or politically blocked functionality, but never for the core.
5. Maintain a living context map. It doubles as a diagnostic of organizational health.

## Connects To
- **Ch 3**: bounded contexts and ownership boundaries.
- **Ch 9**: implementing ACL and OHS (stateless or stateful translation).
- **Ch 11**: relationships evolve (partnership to customer–supplier to separate ways).
- **Ch 14**: OHS and ACL compress microservices' public interfaces.
- **Ch 15**: published language through events (event-carried state transfer and similar).

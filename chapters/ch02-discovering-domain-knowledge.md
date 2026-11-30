# Chapter 2: Discovering Domain Knowledge

## Core Idea
Software must mirror the domain experts' mental models. The way to get there is a **ubiquitous language**: one precise, consistent language of the *business*, used by every stakeholder in conversations, documents, tests, and code.

## Frameworks Introduced
- **Ubiquitous Language**: the cornerstone practice of DDD. Instead of translating domain knowledge again and again, all parties speak the same language.
  - When to use: always, and it matters more the more complex the domain is.
  - How: speak business terms only (no technical jargon), give each term exactly one meaning, use it everywhere (requirements, tests, docs, code), and evolve it continuously.
- **The Telephone-game problem (model transformations)**: traditional knowledge flow is domain knowledge → analysis model → requirements → system design → source code. Every translation loses information, so you get the wrong solution, or the right solution to the wrong problem.
- **Model (Wirfs-Brock definition)**: "a simplified representation of a thing or phenomenon that intentionally emphasizes certain aspects while ignoring others. Abstraction with a specific use in mind."
  - **Effective modeling**: include only the details the model's purpose needs (the map metaphor: a subway map can't measure distances, and a world map doesn't show subway stops).

## Key Concepts
- **Business problem**: in the broad sense, meaning optimizing workflows, minimizing manual labor, managing resources, supporting decisions, managing data. It exists at both domain and subdomain level.
- **Software development is a learning process; working code is a side effect** (Brandolini).
- **Ambiguous term**: one word with several meanings ("policy" = regulatory rule *or* insurance contract). Split it into explicit terms.
- **Synonymous terms**: several words used interchangeably (user / visitor / account / administrator). These usually hide *different* concepts with different behavior, so model each one explicitly.
- **Tacit knowledge**: undocumented knowledge that exists only in experts' heads. You get it only by asking questions.
- **Co-creating the model**: in core subdomains you often uncover gaps and edge cases the experts hadn't considered, so learning goes both ways.
- **Dijkstra on abstraction**: the purpose of abstraction is "not to be vague but to create a new semantic level in which one can be absolutely precise."

## Mental Models
- **Business-language test**: "A campaign can be published only if at least one of its placements is active" is ubiquitous language. "…at least one record in the active-placements table" is not.
- **"All models are wrong, but some are useful"** (George Box): judge a model by its purpose, not by how closely it matches reality.
- **Nouns vs. behavior**: glossaries capture nouns well, but behavior (rules, assumptions, invariants) needs use cases or Gherkin scenarios.
- **Usage over tools**: tools support the language, but only day-to-day usage creates it ("individuals and interactions over processes and tools").

## Code Examples
```gherkin
Scenario: Notify the agent about a new support case
  Given Vincent Jules submits a new support case saying:
    """
    I need help configuring AWS Infinidash
    """
  When the ticket is assigned to Mr. Wolf
  Then the agent receives a notification about the new ticket
```
- **What it demonstrates**: an executable test written in the ubiquitous language that domain experts can read and verify. Don't expect domain experts to *write* Gherkin, though.

## Worked Example
**Advertising campaign management system: turning technical statements into the ubiquitous language**

| Technical (avoid) | Ubiquitous language (use) |
|---|---|
| The advertisement iframe displays an HTML file | An advertising campaign can display different creative materials |
| Publish only if ≥1 record in active-placements table | A campaign can be published only if at least one of its placements is active |
| Commissions based on correlated rows in transactions and approved-sales tables | Sales commissions are accounted for after transactions are approved |

Engineers who only know the left column can't understand *why* the logic works the way it does, so they model it poorly.

**Tooling stack for maintaining the language:**
1. Wiki glossary. Keep maintenance *shared*: everyone updates it, not just leads or architects.
2. Gherkin tests or use cases for behavior.
3. Static analysis (for example NDepend) to check that code uses the terms.

## Anti-patterns
- **Mediated knowledge flow** (analysts, POs, and PMs as "translators" between experts and engineers): loses domain knowledge along the way.
- **Technical jargon in the ubiquitous language**: experts can't validate it.
- **Allowing synonyms or ambiguous terms**: leads to muddled models and code.
- **Treating the language as a one-off deliverable**: it has to evolve with every insight.
- **Relying on documentation instead of conversation**: documents go stale.

## Key Takeaways
1. Engineers needn't *become* domain experts, but must understand them and use their terms.
2. One term means exactly one thing. Synonyms usually signal distinct concepts.
3. The language is the domain model in words: entities, behavior, cause and effect, invariants.
4. In brownfield projects, be patient. Enforce the correct language where you control it: code and docs.
5. In non-English organizations, at least use English nouns for domain entities so code and conversation match.

## Connects To
- **Ch 1**: domain experts are the source of the language.
- **Ch 3**: a ubiquitous language is consistent only within a bounded context.
- **Ch 6**: the domain model pattern implements the ubiquitous language in code.
- **Ch 12**: EventStorming is a workshop for building the language quickly.
- **Ch 13**: cultivating the language in brownfield projects.

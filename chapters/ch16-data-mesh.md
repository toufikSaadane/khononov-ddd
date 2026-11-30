# Chapter 16: Data Mesh

## Core Idea
Analytical (OLAP) data needs its own models, distinct from operational (OLTP) ones. Data warehouses and data lakes repeat DDD's classic mistakes (an enterprise-wide model, coupling to implementation details). **Data mesh is "DDD for analytical data"**: decompose it by bounded context, serve it as a product through published output ports, enable autonomy with a platform, and govern through federation.

## Frameworks Introduced
- **OLTP vs. OLAP models**
  - OLTP: built around business entities and their lifecycles, optimized for real-time transactions, with predictable queries and precise data.
  - OLAP: built around **business activities**, using **facts** and **dimensions**, with unpredictable flexible queries, often aggregated granularity, and slower response times acceptable.
- **Fact table**: business activities that already happened (like domain events, but past-tense naming isn't required). **Append-only**: newer state is a new record. Granularity is chosen by the analysts (for example a case-status snapshot every 30 minutes).
- **Dimension table**: describes a fact (if a fact is a verb, a dimension is an adjective). Referenced by foreign key and highly normalized to support flexible slicing.
- **Star schema**: facts with many-to-one links to dimensions. **Snowflake schema**: multi-level normalized dimensions, which means less storage and easier maintenance but more joins and compute.
- **Data warehouse (DWH)**: ETL from all operational sources (DBs, streams, logs), with an optional staging area, into an enterprise analytical model queried in SQL.
  - Problems: an **enterprise-wide model** (impractical, Ch 3); **data marts** help, but either still need the enterprise model or make cross-mart queries painful; ETL reads **internal operational schemas**, not public interfaces, so schema changes break the ETL and the teams clash.
- **Data lake**: ingest **raw** operational data first, then transform it into task-specific models later (reporting, ML), and add new models over time.
  - Problems: several ETL versions per source schema version; schema-less with no quality control, so it becomes a **data swamp**.
- **Shared failures of DWH and lake**: thousands of unmaintainable ad hoc ETL scripts; trespassing on operational boundaries; data teams without domain knowledge; especially harmful in DDD projects where models keep evolving.
- **Data mesh: four principles**
  1. **Decompose data around domains**: align analytical models with **bounded contexts**. The team owning a context owns *both* its OLTP and OLAP models.
  2. **Data as a product**: serve analytical data through well-defined **output ports**, like any public API: discoverable, with a defined schema, trustworthy with monitored **SLAs**, versioned, consumer-focused, and **polyglot** (SQL, object storage, and so on). Requires data specialists *inside* product teams.
  3. **Enable autonomy**: a **data infrastructure platform team** provides blueprints, unified access, access control, polyglot storage, and monitoring, so product teams can build and consume interoperable data products.
  4. **Build an ecosystem**: **federated governance** (context data and product owners plus platform representatives) sets interoperability rules for all data products.

## Key Concepts
- **Data mart**: a database for a well-defined analytical need (for example one department).
- **Output port**: a data product's published analytical endpoint.
- **Data mesh "domain"**: in DDD terms, a **bounded context**.

## Mental Models
- **DDD ↔ data mesh mapping**:
  - Ubiquitous language and domain knowledge, which make good analytical models.
  - **OHS**: the analytical model is *another published language* of the bounded context.
  - **CQRS**: project the operational model into analytical models, regenerate them from scratch, and **serve several schema versions at once**.
  - **Context integration patterns apply to analytical data too**: partnership, ACL against a poor analytical model, separate ways (duplicating analytical models).
- **The enterprise-wide model fails in OLAP too**, for the same reasons it fails in OLTP.

## Reference Tables

| | Data warehouse | Data lake | Data mesh |
|---|---|---|---|
| Model | Enterprise-wide analytical | Raw, then many task models | Per bounded context, as products |
| Ingestion | ETL from internal DBs | Raw dump, transform later | Published output ports (OHS) |
| Ownership | Central data team | Central data and BI engineers | Product (bounded context) teams |
| Typical failure | Brittle ETL, a monolithic model | Data swamp, ETL versions | Requires platform and governance investment |
| Domain knowledge | Low | Low | High (owned by domain teams) |

| | Star | Snowflake |
|---|---|---|
| Dimensions | One level | Multi-level normalized |
| Storage / maintenance | More / harder | Less / easier |
| Query cost | Fewer joins | More joins, more compute |

## Worked Example
**Support desk analytics**: `Fact_SolvedCases` (one row per solved case) references dimensions such as agent, department, product, priority, and date. `Fact_CaseStatus` records the status every 30 minutes over a case's lifecycle (append-only, with no verb in its name, but still capturing the case-handling process). In a data mesh, the **Support bounded context team** projects these from its operational model through **CQRS**, publishes them through output ports (for example a SQL endpoint and object storage files) with schemas, SLAs, and versions, and can serve v1 and v2 in parallel during a migration.

## Anti-patterns
- **ETL reading another team's internal operational database**.
- **One enterprise analytical model**.
- **Schema-less raw dumps without quality ownership** (the swamp).
- **Analytical teams detached from domain knowledge**.
- **Every team building its own data-serving infrastructure** (no platform).

## Key Takeaways
1. Model analytical data separately (facts and dimensions), but own it in the same bounded context as the operational data.
2. Treat analytical data as a product with an API contract: schema, SLA, versioning, discoverability.
3. Implement it with DDD tools: OHS (an analytical published language) plus CQRS (projections and parallel versions).
4. Support it with a platform team and federated governance for interoperability.
5. Data mesh is DDD's boundary thinking applied to OLAP.

## Connects To
- **Ch 2–3**: ubiquitous language; the enterprise-model failure.
- **Ch 4**: OHS, ACL, partnership, and separate ways, applied to analytical models.
- **Ch 7**: event sourcing gives rich data for projections.
- **Ch 8**: CQRS projections and regeneration.
- **Ch 15**: published events as data product feeds.

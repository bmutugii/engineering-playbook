# Temporal Decoupling & Local Materialization of External Data

- **Category:** System Architecture (Data Integration & Distributed Systems)
- **Tags:** `temporal-decoupling`, `local-materialization`, `reliability`, `etl`

## Problem / Context
An application needs data owned by an external third-party service (such as a public map dataset, currency table, or postal code directory) to answer user requests or run complex queries. Calling the external API live during a user request couples your app's uptime, latency, and rate limits to that third party.

## Core Principle
Remove the external API from the live request path by **proactively ingesting** snapshots of the external reference data into your own local, indexed database on a schedule.

- **Temporal Decoupling:** User requests never wait on or fail because of the external API.
- **Local Materialization (Reference Data Mirroring):** Storing a local copy lets your database engine run joins, filters, and specialized indexes directly.

## When to Use / When to Avoid
- **Use when:**
  - You need complex local queries (e.g., spatial joins, full-text search, aggregations) over external data.
  - External APIs have strict rate limits or unpredictable latency.
  - You need reproducible, versioned snapshots of data for reporting or audits.
- **Avoid when:**
  - Data changes every second and staleness of even a few minutes is unacceptable.
  - The external dataset is huge and you only ever inspect a tiny, unpredictable fraction of it.

## Examples

### When to Use
1. **Ride-hailing or delivery zone routing:** A delivery platform needs city boundaries, road networks, and transit stops to calculate routes and zones. A nightly batch job loads the regional map snapshot into a local spatial database so route queries stay fast, indexable, and immune to external API rate limits.
2. **E-commerce tax and postal code lookup:** An online store needs official VAT/sales-tax rates and valid postal codes by region during checkout. Ingesting the government tax table weekly guarantees checkout never fails if the external tax portal goes down.

### When Not to Use
1. **Live stock trading or airline seat inventory:** Displaying real-time share prices or remaining seats during checkout requires live, synchronous reads from the authoritative source—a periodic snapshot would show stale prices or oversell seats.
2. **Global web search or dictionary lookup:** A browser extension that looks up definitions or metadata for arbitrary user-entered URLs or words cannot pre-ingest the whole web; fetching on demand (optionally with caching) is far more practical.

# Temporal Decoupling & Local Materialization of External Data

- **Category:** System Architecture (Data Integration & Distributed Systems)
- **Tags:** `temporal-decoupling`, `local-materialization`, `reliability`, `etl`

## Problem / Context
Your application needs data owned by an external third-party service (such as OpenStreetMap, a government registry, or a partner catalog) to answer user requests or run complex queries. Calling the external API live during a user request couples your app's uptime, latency, and rate limits to that third party.

## Core Principle
Remove the external API from the live request path by **proactively ingesting** snapshots of the external reference data into your own local, indexed database on a schedule.

- **Temporal Decoupling:** User requests never wait on or fail because of the external API.
- **Local Materialization (Reference Data Mirroring):** Storing a local copy lets your database engine (e.g., PostgreSQL/PostGIS) run joins, filters, and spatial indexes directly.

## When to Use / When to Avoid
- **Use when:**
  - You need complex local queries (e.g., PostGIS spatial joins, aggregations) over external data.
  - External APIs have strict rate limits or unpredictable latency.
  - You need reproducible, versioned snapshots of data (e.g., for paid reports or audits).
- **Avoid when:**
  - Data changes every second and staleness of even a few minutes is unacceptable (e.g., live stock prices or real-time payment authorization).
  - The external dataset is huge and you only ever inspect a tiny, unpredictable fraction of it.

## Real-World Example
In **BizWapi**, viability reports need OpenStreetMap (OSM) roads, neighborhood boundaries, and seed POIs. Instead of calling the live Overpass API per user request, a scheduled batch job ingests a bounded Kisumu/Nyalenda OSM extract into dedicated PostGIS tables. User queries stay fast, reproducible, and isolated from Overpass downtime.

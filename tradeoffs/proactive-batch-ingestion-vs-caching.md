# Proactive Batch Ingestion (ETL) vs. On-Demand Caching

- **Category:** Trade-off
- **Tags:** `caching`, `etl`, `batch-ingestion`, `data-architecture`

## Context
Both caching and batch ingestion avoid hitting an external API on every user request, but they behave very differently under the hood.

## Comparison

| Dimension | On-Demand Caching | Proactive Batch Ingestion (ETL) |
|---|---|---|
| **When data is fetched** | Lazily, on a cache miss during a user request | Ahead of time, on a schedule or trigger |
| **Live dependency** | External API must be up on a cache miss | Zero external API calls on the user request path |
| **Query capability** | Usually key-value lookup (by ID/params) | Full SQL / PostGIS spatial joins and indexing |
| **Freshness** | Controlled by TTL (eviction/expiration) | Controlled by sync schedule (e.g., daily/weekly) |
| **Reproducibility** | Hard—depends on what was cached at the time | High—tied to an explicit ingested snapshot/version |

## Rule of Thumb
- Choose **On-Demand Caching** for simple, point-lookup responses where an occasional slow miss is acceptable (e.g., fetching a user profile or currency rate by key).
- Choose **Proactive Batch Ingestion** when you need complex queries (like PostGIS spatial analysis), strict isolation from external rate limits, or reproducible snapshots for reporting.

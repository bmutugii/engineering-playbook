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
| **Query capability** | Usually key-value lookup (by ID/params) | Full SQL, joins, filtering, and indexing |
| **Freshness** | Controlled by TTL (eviction/expiration) | Controlled by sync schedule (e.g., daily/weekly) |
| **Reproducibility** | Hard—depends on what was cached at the time | High—tied to an explicit ingested snapshot/version |

## Examples

### When to Use Proactive Batch Ingestion (Instead of Caching)
1. **Accounting and exchange-rate reporting:** A finance service joins local customer invoices against daily official exchange-rate tables and filters by date ranges. Loading the rates via a scheduled daily batch job lets SQL join and audit against an exact, reproducible snapshot—even if the central bank's API goes offline later.
2. **Healthcare drug-interaction directory:** A clinic app runs multi-field searches and allergy cross-checks across an official medication catalog. Pre-loading the catalog into indexed database tables ensures doctors get instant, reliable lookups without depending on a remote API.

### When Not to Use Proactive Batch Ingestion (Use Caching Instead)
1. **Weather widget or URL link previews:** A chat app fetches webpage metadata or local weather for whatever URL or city a user posts. Since you cannot predict or pre-load every possible URL or location in advance, fetching on demand and caching for 15 minutes is simpler and cheaper.
2. **Social profile / OAuth user info lookup:** An app occasionally fetches a user's avatar or display name from an external identity provider by user ID. A short-lived key-value cache avoids syncing millions of unused profiles.

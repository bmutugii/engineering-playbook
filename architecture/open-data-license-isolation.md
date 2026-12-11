# Open-Data License Isolation (Collective vs. Derivative Datasets)

- **Category:** System Architecture (Data Governance & Integration)
- **Tags:** `licensing`, `odbl`, `data-isolation`, `architecture`, `boundaries`

## Problem / Context
Many applications use public or community-maintained datasets—such as OpenStreetMap (ODbL 1.0) or share-alike open data—alongside proprietary business data. Share-alike licenses require that if you **merge, enrich, or adapt** open data with your own records into a single combined dataset (a *Derivative Database*), you may be legally obligated to publish the entire combined dataset under the same open license.

## Core Principle
Isolate open-licensed reference data in a **separate, read-only schema or dataset** so the combined system forms a **Collective Database** (two independent datasets queried together) rather than a **Derivative Database**.

- **Separate storage:** Keep open data in its own dedicated schema/tables (e.g., `osm.*` or `public_ref.*`), never in the same tables as proprietary records.
- **Read-only boundary:** Application workflows never edit open-data rows or copy open-data attributes (coordinates, names, metadata) into proprietary tables.
- **Query-time composition:** Spatial joins, boundary lookups, and attribution happen at query or report-generation time (*Produced Works*), keeping both datasets legally and technically independent.

## When to Use / When to Avoid
- **Use when:**
  - Consuming share-alike / copyleft datasets (e.g., ODbL 1.0 maps) alongside proprietary commercial data.
  - Generating paid reports, visualizations, or analytics that combine public geographic/reference context with private domain records.
- **Avoid when:**
  - The external dataset is in the public domain (e.g., CC0) or uses a permissive license with no share-alike obligations.
  - Your product itself is open data and you intentionally want to contribute enriched records back under the same share-alike license.

## Examples

### When to Use
1. **Delivery routing & private store network:** A logistics platform uses OpenStreetMap roads and city boundaries (ODbL) to calculate delivery times for its own proprietary list of partner warehouses and customer drop-off points. Keeping OSM in a separate read-only `osm` schema lets the routing engine join both datasets at query time without exposing proprietary warehouse/customer data under ODbL.
2. **Real estate & neighborhood analytics:** A property analytics service overlays public census boundaries and transit stops onto its own proprietary, field-verified property valuations and foot-traffic counts. Separating the public reference tables from proprietary valuation tables keeps the commercial dataset protected while displaying required public-data attribution on generated reports.

### When Not to Use
1. **Public-domain government datasets (CC0 / US federal data):** A weather or flight-tracking app ingesting NOAA weather observations or public-domain airport codes has no share-alike contamination risk, so strict license-driven schema isolation is unnecessary overhead (though an Anti-Corruption Layer for schema cleanliness may still be useful).
2. **Open-source community mapping projects:** A civic non-profit building an open directory of public water fountains that intentionally merges municipal open data with volunteer edits to publish the whole combined dataset back to OpenStreetMap should use a unified open schema rather than isolating it.

# Anti-Corruption Layer (ACL)

- **Category:** Software Design (Domain-Driven Design)
- **Tags:** `ddd`, `anti-corruption-layer`, `integration`, `boundaries`

## Problem / Context
External systems (third-party APIs, legacy databases, or public datasets like OpenStreetMap) have their own data models, naming conventions, and licensing or schema quirks. Letting those external models leak directly into your core domain creates tight coupling and makes changes painful.

## Core Principle
Place a translation layer—an **Anti-Corruption Layer**—at the boundary of your system (e.g., inside an ingestion adapter). It converts external concepts into your own clean internal domain types and enforces your invariants before data enters your core modules.

## When to Use / When to Avoid
- **Use when:**
  - Integrating with external APIs or datasets whose schemas you do not control.
  - External data has legal, quality, or semantic differences from your core domain.
- **Avoid when:**
  - Both systems are small, owned by the same team, and share a trivial 1:1 model where a translation layer would be pure boilerplate.

## Real-World Example
In **BizWapi**, OpenStreetMap uses raw `node`/`way`/`relation` tags and is licensed under ODbL 1.0 (share-alike). An ingestion adapter translates only the needed geographic context and seed POIs into a read-only `osm` schema/adapter, keeping OSM's schema and ODbL obligations strictly isolated from BizWapi's proprietary contributor-verified business records.

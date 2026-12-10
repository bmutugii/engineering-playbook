# Engineering Playbook

A personal knowledge base for capturing software architecture, system design, data engineering, and trade-off principles learned while building real systems.

## Directory Structure

```text
engineering-playbook/
├── README.md
├── architecture/        # System-level patterns (decoupling, boundaries, reliability)
├── design-patterns/     # Code and module-level patterns (ACL, adapters, idempotency)
├── data-engineering/    # Storage, indexing, ETL/ELT, and query patterns
└── tradeoffs/           # "X vs. Y" decision comparisons and when to pick each
```

## Naming Convention

All files and folders follow **lowercase `kebab-case`** (the global standard for portable, URL-safe, cross-platform documentation):

- **Format:** `<short-descriptive-topic>.md`
- **Rules:**
  - Use lowercase letters, numbers, and hyphens (`-`) only.
  - No spaces, underscores, or special characters.
  - Start `tradeoffs/` notes with `<option-a>-vs-<option-b>.md`.
  - Keep names concise (3–6 words) and timeless (avoid dates unless tracking a point-in-time incident).

### Valid vs. Invalid Names
- Valid: `temporal-decoupling-external-data.md`, `proactive-batch-ingestion-vs-caching.md`
- Invalid: `Temporal Decoupling.md`, `Batch_vs_Cache.md`, `note1.md`

## Content Rules

- **Universal Examples Rule:** Every entry **must** include **at least two simple, universal examples for when the concept should be used** and **at least two simple, universal examples for when it should not be used** (none linked to or referencing any currently active project).
- Keep examples technology-neutral or widely recognizable (e.g., e-commerce, banking, weather apps, calendars) so any note remains easy to understand years later without project context.

## How to Add a New Note

1. **Pick the right folder** (`architecture/`, `design-patterns/`, `data-engineering/`, or `tradeoffs/`).
2. **Name the file** using lowercase `kebab-case`.
3. **Use the standard note structure** below so every note is scannable months later:

```markdown
# <Title>

- **Category:** <Architecture | Design Pattern | Data Engineering | Trade-off>
- **Tags:** `<tag-1>`, `<tag-2>`

## Problem / Context
What situation or pain point triggers this principle?

## Core Principle
Short, clear explanation of the pattern or rule.

## When to Use / When to Avoid
- **Use when:** ...
- **Avoid when:** ...

## Examples
### When to Use
1. **<Scenario 1>:** ...
2. **<Scenario 2>:** ...

### When Not to Use
1. **<Scenario 1>:** ...
2. **<Scenario 2>:** ...
```

## Contribution Examples

### Example 1: Adding an Architecture Note
Suppose you want to record why an application uses a **Transactional Outbox** to publish events reliably.

- **File path:** `architecture/transactional-outbox.md`
- **Content sketch:**
  - **Problem:** Updating a database and publishing a message to a broker in two separate steps can leave them out of sync if the broker is temporarily unreachable.
  - **Core Principle:** Write the event to an `outbox` table in the same ACID database transaction as the business state change, then relay it asynchronously.
  - **When to Use:**
    1. **E-commerce checkout:** Saving a paid order and queuing an `OrderConfirmed` email/shipping event so neither is lost if the message broker restarts.
    2. **Banking transfer:** Recording a ledger debit and emitting a fraud-check/notification event atomically so balances and alerts never diverge.
  - **When Not to Use:**
    1. **Best-effort page-view analytics:** High-volume clickstream metrics where occasional dropped events are acceptable and extra database writes add unnecessary load.
    2. **Synchronous request/response RPC:** A login check where the caller needs an immediate pass/fail answer rather than eventual delivery.

### Example 2: Adding a Trade-off Note
Suppose you compare **UUIDv7 vs. Auto-Incrementing BigInt** for database primary keys.

- **File path:** `tradeoffs/uuidv7-vs-autoincrement-ids.md`
- **Content sketch:**
  - **Context:** Choosing primary keys for public-facing APIs vs. internal relational tables.
  - **Comparison:** Time-ordered uniqueness and client-side generation (`UUIDv7`) vs. compact 8-byte sequential storage (`BIGINT`).
  - **When to Use UUIDv7:**
    1. **Multi-region order API:** Clients or regional shards generate IDs offline without a central sequence bottleneck.
    2. **Public resource URLs:** Invoice or ticket links (`/invoices/<id>`) where you do not want users guessing total volume or enumerating neighbors (`1001`, `1002`).
  - **When Not to Use UUIDv7:**
    1. **Billion-row internal join tables:** Tables like `user_roles` or time-series sensor readings where saving 8 bytes per row/index directly improves memory cache hit rates.
    2. **Human-spoken reference codes:** Customer-support phone scripts where staff need to read short numeric IDs aloud.

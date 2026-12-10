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

## Real-World Example
Concrete example from a project you worked on.
```

## Examples

### Example 1: Adding an Architecture Note
Suppose you want to record why an application uses a **Transactional Outbox** to publish events reliably.

- **File path:** `architecture/transactional-outbox.md`
- **Content sketch:**
  - **Problem:** Updating the database and publishing to RabbitMQ in two separate steps can leave them out of sync if the broker is down.
  - **Core Principle:** Write the event to an `outbox` table in the same ACID database transaction as the business state change, then relay it asynchronously.
  - **Real-World Example:** BizWapi recording a contributor submission and queuing a verification event atomically.

### Example 2: Adding a Trade-off Note
Suppose you compare **UUIDv7 vs. Auto-Incrementing BigInt** for database primary keys.

- **File path:** `tradeoffs/uuidv7-vs-autoincrement-ids.md`
- **Content sketch:**
  - **Context:** Choosing primary keys for distributed/external-facing APIs vs. internal tables.
  - **Comparison:** Time-ordered uniqueness and client-side generation (`UUIDv7`) vs. compact 8-byte sequential storage (`BIGINT`).
  - **Rule of Thumb:** Use `UUIDv7` for public/cross-module entity IDs; `BIGINT` is fine for internal join/log tables.

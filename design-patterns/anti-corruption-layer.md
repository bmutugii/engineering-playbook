# Anti-Corruption Layer (ACL)

- **Category:** Software Design (Domain-Driven Design)
- **Tags:** `ddd`, `anti-corruption-layer`, `integration`, `boundaries`

## Problem / Context
External systems (third-party APIs, legacy databases, or public datasets) have their own data models, naming conventions, and schema or licensing quirks. Letting those external models leak directly into your core domain creates tight coupling and makes future changes painful.

## Core Principle
Place a translation layer—an **Anti-Corruption Layer**—at the boundary of your system (e.g., inside an integration adapter). It converts external concepts into your own clean internal domain types and enforces your invariants before data enters your core modules.

## When to Use / When to Avoid
- **Use when:**
  - Integrating with external APIs or datasets whose schemas you do not control.
  - External data has quality, semantic, or legal/licensing differences from your core domain.
- **Avoid when:**
  - Both systems are small, owned by the same team, and share a simple 1:1 model where a translation layer would be pure boilerplate.

## Examples

### When to Use
1. **Legacy shipping carrier integration:** An e-commerce platform connects to a carrier API that represents addresses as fixed-width strings (`ADDR_LN_1`, `ADDR_LN_2`) and returns numeric status codes (`99`, `04`). An ACL translates those into clean internal `ShippingAddress` and `ShipmentStatus` types so checkout and order-tracking code never depend on the carrier's legacy format.
2. **Multi-provider payment gateway:** A subscription app integrates two payment providers (one using amounts in cents as integers, another using decimal strings and different webhook event names). An ACL normalizes both into a single internal `PaymentEvent` model so billing logic stays uniform.

### When Not to Use
1. **Small same-team internal modules:** A `UserProfile` module and a `NotificationPreferences` module built by the same team for an internal admin tool already share the same canonical `UserId` and `EmailAddress` contract—adding an ACL would only add boilerplate with no isolation benefit.
2. **Simple pass-through proxy or webhook forwarder:** A lightweight gateway whose only job is to authenticate a request and forward the raw JSON payload straight to a downstream queue or storage bucket without interpreting the domain fields.

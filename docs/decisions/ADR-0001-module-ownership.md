# ADR-0001: Capability ownership within the existing module scaffold

- Status: Proposed — Pending Approval
- Date: 2026-12-07
- Decision type: OPEN ARCHITECTURAL DECISION
- Approval evidence: None for the disputed capability allocation. This is not a historical ADR.

## Context and problem
The root README and imported scaffold establish 11 module names. The earlier System Architecture draft suggested separate accounts, inventory, shipping, returns and core apps. No available accepted record establishes the mapping. The 14 historical architecture packages were not available for review. Renaming directories or treating every capability as a Django app would silently choose an architecture.

## Alternatives
1. Keep 11 names; place inventory within Catalog, shipping/returns within Fulfillment and business audit within Operations. Identity covers the former Accounts label. Shared remains technical utilities only.
2. Keep 11 names but place inventory within Fulfillment and return entitlement within Orders. This groups logistics differently but requires another explicit ownership mapping and dependency review.
3. Adopt independent Inventory, Shipping, Returns and Core apps and rename Identity. This changes the existing scaffold and requires demonstrated capability/operational reasons plus approval.

## Recommendation (not accepted)
Recommend alternative 1 as the smallest reconciliation. Catalog controls sellable variants and their stock invariants; Fulfillment handles physical delivery and reverse logistics; Payments retains all monetary refund execution; Operations owns cross-domain administrative/security audit records. This recommendation does not establish historical approval.

The complete single-owner register, interfaces and dependencies are in [System Architecture](../architecture/SYSTEM_ARCHITECTURE.md). [Database Schema](../architecture/DATABASE_SCHEMA.md) uses the same proposed mapping. The earlier Accounts/Inventory/Shipping/Returns/Core labels describe capabilities and do not authorize extra apps or duplicate entities.

## Consequences and constraints
- No directories are renamed, added, merged or split in this documentation phase.
- Inventory balance/reservation/release/movement/adjustment/concurrency has one proposed owner: Catalog.
- Return eligibility, approval, inspection and restock decisions have one proposed owner: Fulfillment; Catalog performs stock movements and Payments executes refunds.
- Orders owns checkout orchestration and order state; Fulfillment owns shipment state. Admin screens delegate to owners; Operations does not absorb their writes.
- Domain histories/financial ledgers stay with their owner; Operations audit is separate from ordinary technical logs.
- Cross-module service calls can participate in one database transaction. Ownership does not require microservices, extra persistence or an event-bus framework.
- Do not implement disputed ownership until approval. Unaffected foundation work can proceed; exact app registration and migration layout are reviewed at that stage.

## Approval requested
Confirm alternative 1, supply evidence of the previously approved mapping, or select an alternative explicitly. Record approval evidence before changing this status to Accepted.

# Arman Shop — Implementation Roadmap
Version: 1.0-reconciled-draft | Date: 2026-12-07

This roadmap sequences implementation, not calendar duration. Repository setup Phase 1 (scaffold import) and Phase 2 (documentation reconciliation) are separate from the implementation phases numbered below. Documentation and empty directories are not working functionality.

Dependencies use the proposed ownership in [ADR-0001](../decisions/ADR-0001-module-ownership.md), Pending Approval. Resolve disputed ownership before implementing affected models/migrations. [ADR-0002](../decisions/ADR-0002-checkout-pricing.md) gates discount-enabled checkout; it does not block unrelated foundation. No new architecture or provider is approved by this roadmap.

## Phase 0 — Project foundation
- Dependencies: imported scaffold (complete); source-of-truth review and approval gates for affected work.
- Scope: retain the existing monorepo; establish frontend/backend configuration, Docker Compose, environment templates and CI. No repository recreation.
- Deliverables: repeatable development setup, formatting/lint/type/test/build commands, OpenAPI generation, Persian font/RTL/design-token primitives and safe environment separation. Establish technical logging and a minimal durable audit interface before sensitive admin writes; do not wait until Phase 7 to make those writes auditable.
- Acceptance: clean setup succeeds without secrets; CI runs; configuration separation is checked; baseline ownership is documented without claiming unresolved ADRs accepted. Application implementation is not complete merely because setup exists.

## Phase 1 — Identity and catalog
- Dependencies: Phase 0; Identity custom User configured before dependent initial migrations.
- Scope: sessions, verification, RBAC, staff invitations/session controls and required privileged-staff MFA; Catalog products, variants, categories, brands, attributes and media metadata.
- Deliverables: owner interfaces, authorized admin catalog CRUD/publishing, PostgreSQL search/filter baseline, audit recording for sensitive changes.
- Acceptance: one customer/staff User model; ownership/permission tests; unique SKU/category invariants; no client-authoritative prices or privileges. Media metadata is distinct from Phase 2 storage integration.

## Phase 2 — Inventory and storefront
- Dependencies: Phases 0–1; ADR-0001 approval for inventory allocation.
- Scope: Catalog-owned inventory under the proposal: balances, movements, reservations, consume/release and controlled expiry; public SSR storefront routes and media storage integration.
- Deliverables: transaction-safe inventory contracts, stock-adjustment audit, home/category/product pages, search/filter, variant selection, object-storage/image integration and SEO metadata.
- Acceptance: concurrent reservations cannot oversell; consume/release is idempotent; Unknown payment cannot trigger unsafe expiry; public HTML is indexable with canonical metadata and hydration/session boundaries tested. No live payment is implied.

## Phase 3 — Cart and basic checkout
- Dependencies: Identity, Catalog/inventory contracts from Phases 1–2. Fulfillment shipping coverage/method/rate configuration and quote contract are implemented here before checkout depends on them; shipment execution remains Phase 5.
- Scope: guest/account Cart, merge/expiry, addresses and snapshots; Orders basic checkout using base prices plus server-calculated shipping, idempotent order creation and stock reservations.
- Deliverables: cart/checkout quote-confirm flow, authoritative order totals/snapshots, stock transaction rollback, and a sandbox payment handoff contract for Phase 4.
- Acceptance: basic checkout rejects unsupported coupon/points intent explicitly; it neither silently ignores nor advertises those features. Changed totals require reconfirmation. Retries create one order; reservation failure rolls everything back. Basic checkout is a development increment, not complete V1 checkout or permission for live payments.

## Phase 4 — Payments
- Dependencies: Orders/basic checkout, inventory reservation contracts and Identity authorization.
- Scope: Payments provider-neutral attempt/verification/query/reconciliation and refund workflow, initially sandbox/mock.
- Deliverables: persisted attempt before redirect, immutable provider events, Unknown state, idempotent verified-result integration with Orders and inventory, controlled expiry/recovery and refund execution contract.
- Acceptance: browser redirect cannot establish success; duplicate/late callbacks do not double-consume stock; Unknown prevents premature release; refund uncertainty is reconciled and total refunds cannot exceed paid amounts. Real provider integration requires procurement/contract validation; launch remains gated by Phase 8.

## Phase 5 — Fulfillment and returns
- Dependencies: Phase 3 shipping quotes, Phase 4 paid-order/refund contracts, Catalog stock adjustments; ADR-0001 approval for return allocation.
- Scope: shipments, manual tracking, delivery confirmation, cancellation coordination, return eligibility/approval and inspection.
- Deliverables: Fulfillment-owned shipment/return histories under the proposal; refund entitlement requests to Payments, restock commands to Catalog, delivery outcomes for Orders and later Loyalty integration.
- Acceptance: order/shipment/payment/refund states stay separate; approval is not refund success; only inspected resalable units restock; duplicate delivery/inspection events do not duplicate transitions or stock.

## Phase 6 — Promotions, loyalty and complete checkout integration
- Dependencies: Phases 1–5 contracts and lifecycle outcomes; ADR-0002 approval for pricing/caps/rounding; identity/customer-linking rules.
- Scope: Promotions activation/date windows, product targeting, fixed/percentage automatic discounts, coupon limits/reservations; Loyalty ledger, earning, redemption, expiry and reversals.
- Deliverables: first promotion-enabled checkout with approved exclusive coupon/automatic branches; then loyalty-enabled non-coupon checkout; finally complete checkout with atomic stock/coupon/points reservations, snapshots and payment finalization. Keep this work in one phase rather than adding separate development phases.
- Acceptance: basic checkout still works; no prohibited stacking; chosen totals are deterministic; concurrent coupon/points limits hold; all reservations roll back together on failure and respect Unknown; delivery awards once; partial returns/refunds reverse/restore proportionally using paid allocations; guest linking cannot evade coupon limits.

## Phase 7 — Notifications and admin completion
- Dependencies: committed Identity/commerce lifecycle contracts; minimal audit recording already exists from earlier phases.
- Scope: Notifications SMS/email adapters/templates/retry and in-app center; admin dashboards, reports, store settings and CSV exports.
- Deliverables: reliable outbox or equivalent committed-event handoff, delivery status/retry visibility, Operations audit browsing/report coordination and domain-owned authorized admin commands.
- Acceptance: notification-provider failure cannot roll back or lose committed commerce facts; OTP/secrets are not logged; no unguarded admin action; audit records remain separate from diagnostic logs and domain ledgers. Use minimal reliable notification intents earlier where identity verification requires delivery; this phase completes adapters and operational visibility.

## Phase 8 — Hardening and launch readiness
- Dependencies: all V1 features including complete checkout; approved open decisions; validated provider integrations.
- Scope: end-to-end/security/accessibility/performance/SEO tests, concurrency/load checks, staging rehearsal, backup restore and production readiness.
- Deliverables: deployment/rollback runbook, health/readiness checks, monitoring/alerts, off-host encrypted backup/restore evidence, sitemap/canonical/SSR verification, Iranian legal/tax/consumer/provider onboarding validation.
- Acceptance: no payment without server verification; no overselling or duplicate order/payment/refund finalization; no coupon/points overuse; no unauthorized admin action or lost committed notification; restore drill passes; production smoke test and monitored launch are authorized only after these gates.

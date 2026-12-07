# Arman Shop — Implementation Roadmap
Version: 1.0-draft | Date: 2026-12-07

This roadmap sequences delivery to reduce rework. It is not a promise of calendar duration.

## Phase 0 — Project foundation
- Confirm final architecture documents and resolve explicitly marked open decisions.
- Create monorepo only after user authorization.
- Establish frontend/backend project structure, Docker Compose, environment templates and CI.
- Configure formatting, linting, type checks, tests and OpenAPI generation.
- Establish design tokens, Persian font, RTL and shared UI primitives.

## Phase 1 — Accounts and catalog
- Custom User, sessions, verification and RBAC.
- Product, ProductVariant, category, brand, attributes and media.
- Admin catalog CRUD and product publishing.
- PostgreSQL search/filter baseline.

## Phase 2 — Inventory and storefront
- Inventory balances, movements and reservations.
- Public SSR home/category/product routes and SEO metadata.
- Search, filters, product detail and variant selection.
- Object storage integration and image optimization.

## Phase 3 — Cart and checkout
- Guest and account carts, merge behavior and expiry.
- Address management and guest address snapshots.
- Shipping methods/rates and server-side price calculation.
- Idempotent order creation and transactional reservations.

## Phase 4 — Payments
- Gateway adapter contract and sandbox/mock implementation.
- Payment attempts, server-side verification, Unknown state and reconciliation.
- Refund workflow and immutable transaction history.
- Real provider integration only after procurement and contract validation.

## Phase 5 — Shipping and returns
- Shipment creation, status history and manual tracking.
- Cancellation rules.
- Return requests, inspection, restock movements and refund integration.

## Phase 6 — Promotions and loyalty
- Automatic promotions and coupon rules/usage reservations.
- Loyalty wallet, ledger, earning, redemption, expiry and reversals.
- Concurrency and edge-case tests for all limits and calculations.

## Phase 7 — Notifications and admin completion
- SMS/email adapters, templates, delivery status and retry.
- In-app notification center.
- Admin dashboard, reports, audit log and store settings.
- CSV exports.

## Phase 8 — Hardening and launch readiness
- End-to-end and security testing.
- Load/concurrency tests for checkout and inventory.
- Backup restore drill and deployment rehearsal.
- SEO/SSR validation, accessibility and performance review.
- Iranian legal, tax, consumer and provider onboarding checks.
- Production smoke test and monitored launch.

## Critical acceptance gates
- No real payment without successful server-side verification.
- No overselling under concurrent checkout.
- No duplicate order/payment/refund finalization on retries.
- No coupon/points overuse under concurrency.
- No unauthorized admin action.
- No lost committed notification event (use reliable outbox/event handoff).
- Backup restore proven before launch.
- SSR public routes, canonical metadata and sitemap verified.

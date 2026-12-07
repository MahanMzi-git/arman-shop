# Arman Shop — Project Handoff
Version: 1.0-reconciled-draft | Date: 2026-12-07 | Status: Scaffold imported; documentation reconciled with explicitly open decisions

## 1. Product summary
Arman Shop is a Persian, RTL, mobile-first online store for children's clothing, targeting the Iranian market. The V1 goal is a commercially usable, maintainable storefront and administration system without premature distributed-system complexity.

## 2. V1 goals
- Public storefront: home, category, product detail, search/filter, cart, checkout, customer account.
- Product and variant catalog with SKU-level inventory.
- Promotions, public coupon codes, and a simple points-based loyalty wallet.
- Orders, payment attempts, shipping, returns and refunds.
- Admin operations for catalog, inventory, orders, customers, staff permissions, content and reporting.
- Transactional SMS, optional email and in-app notifications.
- Persian RTL UX, SEO-capable public pages, accessible responsive UI.

## 3. Explicitly out of V1
- Microservices, Kubernetes, multi-region active-active deployment.
- Native mobile apps.
- Elasticsearch or a separate search cluster.
- Complex campaign/page builders, customer segmentation and private coupons.
- Collaborative workflows, approval-engine designer, BI warehouse.
- Fleet management, multi-warehouse logistics and carrier API integrations.
- Push notifications, WhatsApp/Telegram marketing, advanced loyalty gamification.

## 4. Approved technology baseline
- Monorepo.
- Frontend: React + Vite + TypeScript + Tailwind CSS.
- Public storefront: React/Vite SSR for indexable routes; admin can be client-rendered.
- Backend: Django + Django REST Framework.
- Database: PostgreSQL + Django ORM.
- Infrastructure: Docker/Compose, Redis, Celery, object storage.
- Architecture: modular monolith; independently deployable processes where operationally needed, not microservices.

## 5. Business and platform principles
- Backend is authoritative for prices, discounts, permissions, stock, order state and payment verification.
- PostgreSQL is the source of truth for durable commerce data.
- Redis is cache/message-broker infrastructure, not the primary database.
- Payment success is established by server-side gateway verification, not browser redirect alone.
- Inventory, coupon capacity and loyalty redemption must be reserved and finalized safely and idempotently.
- Historical order and financial snapshots must not change when catalog data changes.
- Sensitive actions are permission-checked server-side and audited.
- Secrets and customer production data must not enter Git or development environments.

## 6. Important launch gates
Provider selection (payment, SMS, hosting, object storage), current Iranian legal/tax/consumer-protection obligations, return-policy wording, and merchant onboarding are pending validation. Do not treat these as already completed.

## 7. Repository and implementation status
| State | Facts and boundaries |
|---|---|
| Completed | GitHub repository `MahanMzi-git/arman-shop` exists, branch `main`. Scaffold import added 35 files in commit `a292fe5046584c99e908bec483bbff8740b24358` (`chore: import Arman Shop project scaffold`). Existing root README and prior history were preserved; no nested wrapper was imported. |
| Approved baseline | The root README and available architecture documents establish the technology baseline, modular-monolith approach and 11 module names. This reconciliation does not revoke baseline decisions or invent approval for new proposals. |
| Completed documentation work in this revision | Reconciled ownership terminology, schema references, checkout branches/dependencies and current handoff status. Proposed ADRs explicitly retain unresolved decisions. Documentation completion is not application completion. |
| In progress | Project foundation/repository initialization remains the current development stage, as described by the root README. No application implementation is claimed. |
| Pending approval | ADR-0001 capability allocation and ADR-0002 coupon/caps/minimum/rounding policies; see the decision register below. |
| Not implemented | Django applications/models/migrations, frontend runtime/SSR, APIs, provider adapters, checkout, tests/CI, Docker/proxy deployment and operational backup/restore. Directories, documents and `.gitkeep` placeholders do not implement these features. |

The root README is preserved. Its phrase "Repository initialization in progress" describes the broader foundation stage, not a missing GitHub repository. This handoff supplies the precise completed scaffold state. The 14 historical architecture packages were not available in this checkout and were not reviewed; do not reconstruct their approvals from this draft.

## 8. Ownership and open decisions
The existing modules remain `identity`, `catalog`, `cart`, `orders`, `payments`, `fulfillment`, `promotions`, `loyalty`, `notifications`, `content` and `operations`. The complete responsibility/data/interface/dependency register is in [System Architecture](SYSTEM_ARCHITECTURE.md); [Database Schema](DATABASE_SCHEMA.md) uses the same mapping with approval status preserved.

| ID | Status | Recommendation requiring approval |
|---|---|---|
| [ADR-0001](../decisions/ADR-0001-module-ownership.md) | Proposed — OPEN ARCHITECTURAL DECISION | Inventory in Catalog; shipping/returns in Fulfillment; audit in Operations; no renamed/split apps. Payments retains refund execution; Orders retains checkout/order lifecycle. |
| [ADR-0002](../decisions/ADR-0002-checkout-pricing.md) | Proposed — OPEN ARCHITECTURAL DECISION | Explicit regular-price coupon branch, bounded discounts/minimum basis and deterministic integer-Rial rounding/allocation. Existing no-stacking rules remain unchanged. |

Neither recommendation is Accepted. Exact Loyalty reservation persistence remains an implementation/schema review item; no extra entity has been approved. Exact SSR/router approach, provider selection, legal/retention/return-policy validation and launch readiness remain pending as described in [Security and Deployment](SECURITY_AND_DEPLOYMENT.md), not completed or approved vendor decisions.

## 9. Next implementation work
Follow [Implementation Roadmap](IMPLEMENTATION_ROADMAP.md): foundation -> Identity/Catalog -> inventory/SSR -> basic checkout with early shipping quotes -> sandbox Payments -> shipments/returns -> promotion-enabled and loyalty-enabled complete checkout -> admin/notifications completion -> hardening. Resolve an ADR before implementing the affected policy/ownership; unrelated foundation work need not wait. Sensitive admin audit recording and identity notification needs must be delivered with their feature, not postponed until the final admin phase.

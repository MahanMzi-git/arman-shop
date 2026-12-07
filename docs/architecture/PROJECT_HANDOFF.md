# Arman Shop — Project Handoff
Version: 1.0-draft | Date: 2026-12-07 | Status: Architecture approved in principle; final document review pending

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

## 7. Repository status
No repository has been created. Repository creation is intentionally deferred until the consolidated architecture documents are reviewed and the user explicitly authorizes repository creation.

# Arman Shop — System Architecture
Version: 1.0-draft | Date: 2026-12-07

## 1. Architecture overview
Use a modular monolith: one Django codebase with bounded Django apps and explicit module ownership. React is a separate frontend application in the same monorepo. Processes may be deployed separately (SSR server, Django app, Celery worker) without turning the business domain into microservices.

## 2. High-level topology
Browser → Reverse proxy / TLS → React SSR storefront
                         ↘ Django REST API
Django → PostgreSQL
       → Redis (cache / Celery broker)
Celery workers → SMS / email providers, payment reconciliation, reservation expiry, loyalty expiry
Media → Object Storage

The frontend and backend have separate dependency sets, build pipelines and runtime processes. Do not make the browser trust client-submitted prices, discounts, roles or stock.

## 3. Frontend
- React + Vite + TypeScript + Tailwind CSS.
- Mobile-first, Persian RTL, localized display and accessible components.
- Public/indexable routes use SSR: home, category, product detail and editorial pages.
- Admin routes use a separate admin layout and may be client-rendered.
- SSR must use a supported router/server-rendering approach compatible with the selected React/Vite versions. Verify session forwarding, CSRF handling, caching boundaries and hydration before launch.
- Use an API client generated or checked against OpenAPI where practical; avoid duplicating business rules in the browser.

## 4. Backend
Django + DRF + PostgreSQL. Suggested Django apps:
- accounts
- catalog
- inventory
- cart
- orders
- payments
- shipping
- returns
- promotions
- loyalty
- notifications
- content
- core (shared infrastructure only)

Module boundaries:
- Catalog owns product, variant, category, brand and attribute definitions.
- Inventory owns stock balances, reservations and inventory movements.
- Cart owns carts and cart items.
- Orders owns orders, order items, order history and order lifecycle.
- Payments owns payment attempts, gateway transactions and refunds.
- Shipping owns shipments, shipping methods/rates and shipment history.
- Returns owns return requests, return items, inspections and return history.
- Promotions owns automatic promotions, coupons and coupon usage.
- Loyalty owns points accounts and immutable points ledger.
- Notifications owns notification templates, delivery attempts and channel adapters.
- Accounts owns users, addresses, roles and permissions.
- Content owns pages, banners and editorial content.
- Core must not become a dumping ground for domain logic.

Cross-module access should occur through documented service functions/contracts and stable domain events, not direct mutation of another app's private tables. Avoid circular imports. Keep a single database initially; enforce ownership in code and tests.

## 5. Authentication and authorization
- One custom Django User model for customers and staff.
- V1 browser authentication: server-side Django sessions, secure HttpOnly cookies and CSRF.
- Customer login/registration through verified email or mobile plus password; OTP for verification, recovery and sensitive actions as appropriate.
- Dynamic RBAC with controlled code-defined permissions assignable to base/custom roles.
- Authorization enforced on the server. Frontend visibility is only a usability aid.
- Super Admin protected; only Super Admin invites staff.
- Staff invitations are one-time, expiring and revocable.
- MFA required for Super Admin and high-privilege staff.
- Session viewing/revocation supported; no device-count cap in V1.

JWT is deferred until an independent client/API consumer requires it.

## 6. Data and infrastructure
- PostgreSQL: authoritative durable data and transactional constraints.
- Redis: cache and Celery broker; loss of Redis must not corrupt orders or financial state.
- Celery: retries, expiry jobs, notification delivery and reconciliation. Tasks must be idempotent.
- Object storage: product media and generated assets; database stores metadata and object keys.
- Docker Compose for initial deployment; no Kubernetes in V1.
- Reverse proxy handles TLS and routing. Separate dev, staging and production configuration/secrets.

## 7. API conventions
- Version public API paths under `/api/v1/`.
- Use consistent success and error envelopes, stable machine-readable error codes, field validation details, pagination and filtering conventions.
- Publish OpenAPI schema (e.g. drf-spectacular); validate schema changes in CI.
- Use idempotency keys for order creation and other retry-sensitive operations.
- Never expose internal exception traces or secrets to clients.

## 8. Operational resilience
- Health/readiness checks for app, database, queue and worker.
- Structured logs with PII masking.
- Monitor payment reconciliation exceptions, notification failures, queue depth, disk and backup status.
- Daily encrypted database backups, initial 30-day retention, off-host copy, object storage versioning/backup and periodic restore drills.
- WAL/PITR only if hosting and operational maturity justify it.

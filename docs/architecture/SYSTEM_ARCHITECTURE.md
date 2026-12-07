# Arman Shop — System Architecture
Version: 1.0-reconciled-draft | Date: 2026-12-07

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

## 4. Backend ownership and boundaries
Django + DRF + PostgreSQL. The existing module directories are `identity`, `catalog`, `cart`, `orders`, `payments`, `fulfillment`, `promotions`, `loyalty`, `notifications`, `content`, and `operations`. Keep these names; do not add or rename Django apps to match the former draft list.

A business module owns a cohesive capability. A Django application is a registration/migration boundary, not a requirement for every capability or table. Database entities are persistence concepts inside their owner's boundary. `config/` is technical configuration; `shared/` contains generic utilities, not business capabilities. Redis, Celery and object storage are infrastructure, not business modules. The scaffold contains directories only; no Django apps or models are implemented yet.

### 4.1 Ownership register
**OPEN ARCHITECTURAL DECISION — ADR-0001 (Proposed).** Existing names are established by the root README and scaffold. The capability allocation below is the recommended reconciliation, not evidence of historical approval. In particular, inventory-to-catalog, returns-to-fulfillment and audit-to-operations require approval. Until resolved, use this as one consistent documentation proposal; do not implement the disputed allocation. See [ADR-0001](../decisions/ADR-0001-module-ownership.md).

| Module | Responsibility and owned data | Business logic | Public interfaces | Dependencies through contracts |
|---|---|---|---|---|
| `identity` | Customer/staff User, Address, Role, Permission, StaffInvitation and session/security records | Authentication, verification, RBAC, invitations, session revocation and MFA policy | Identity/ownership queries, permission checks, account/address commands | No required business-module dependency; emits notification intents and security audit events |
| `catalog` | Product, ProductVariant/SKU, Category, ProductCategory, Brand, attributes, ProductImage; proposed InventoryBalance, StockReservation and InventoryMovement | Publishing, variants, category invariants; proposed stock availability, reserve/release, sale conversion and adjustments | Catalog/price queries; stock reserve/release/consume/adjust commands | Identity authorization; order references for stock reservations; no calls back into Orders during a stock transaction |
| `cart` | Cart and CartItem | Guest/account ownership, quantity validation, merge and expiry; no stock reservation | Cart queries and item/merge commands | Identity and Catalog; price display is a quote, not an order snapshot |
| `orders` | Order, OrderItem, OrderHistory, address and price/discount/shipping snapshots | Checkout orchestration, authoritative payable assembly, order idempotency and lifecycle | Checkout quote/confirm, order creation/cancellation and lifecycle commands | Identity, Cart, Catalog, Fulfillment; Promotions/Loyalty only when enabled; Payments for attempt/refund requests |
| `payments` | Payment attempts, PaymentTransaction/GatewayEvent and Refund lifecycle | Provider initiation, verification, reconciliation, refund execution and idempotent payment/refund results | Payment/refund commands and verified outcome contracts | Order/reference queries and authorized commands; provider adapters; never owns return eligibility or physical stock |
| `fulfillment` | ShippingMethod, ShippingCoverage, ShippingRate, Shipment, ShipmentHistory; proposed ReturnRequest, ReturnItem, ReturnHistory and inspection results | Fee calculation, shipment/tracking/delivery; proposed return eligibility/approval, inspection, restock decisions and refund entitlement requests | Shipping quotes; shipment/delivery and return/inspection commands | Orders and Catalog contracts; requests refund execution from Payments and stock adjustment from Catalog |
| `promotions` | Promotion, Coupon, CouponUsage and CouponReservation | Activation, eligibility, product targeting, automatic-discount calculation, coupon limits/reservation/finalization | Discount quotes and coupon reserve/consume/release commands | Catalog product facts, Identity/customer references; Orders supplies immutable calculation inputs |
| `loyalty` | LoyaltyAccount and immutable LoyaltyTransaction ledger; owns any redemption reservation representation | Earn after delivery, redeem, expiry, balance checks and proportional reversal | Points quote/reserve/consume/release, earn/reverse commands | Identity and order/payment/delivery outcome contracts; no direct mutation of other modules |
| `content` | Page, Banner/HomepageSection and optional Article | Editorial publication and content scheduling | Published-content queries and authorized edit commands | Identity authorization; references Catalog only where content requires product links |
| `notifications` | Notification, NotificationTemplate and NotificationDelivery | Channel rendering, delivery attempts, retry/backoff and provider adapters | Accept notification intents and report delivery state | Committed event payloads/minimal recipient data; never changes commerce state |
| `operations` | Proposed AuditLog; operational settings/reports have no additional tables specified yet | Audit recording/querying, authorized operational coordination and reports | Append audit events, query audit/report views, delegate admin commands to their domain owner | Identity permission checks and domain query/command contracts; never becomes a second owner of domain data |

Dependencies describe use cases, not permission to import private models/services. Checkout coordination can call several owners in one PostgreSQL transaction; module boundaries do not require separate transactions. Query/reference relationships can be bidirectional without circular Python imports: pass identifiers/data and use composition at the application boundary. Payment outcomes use stable contracts/events; no module may call back into an active reservation command to create a recursive workflow.

### 4.2 Inventory, fulfillment, returns and audit
Under proposed ADR-0001, Catalog is the single owner of balances, reservation release/expiry, physical movements, adjustment validation and row locks. Available = on_hand - reserved. Adding to Cart never reserves stock. Orders coordinates reservation at order creation; verified payment finalization consumes it once. Unknown payment blocks premature release, including expiry jobs. A sale changes physical stock once; reservation itself is not a physical movement.

Fulfillment owns coverage, methods, fees, shipments, manual tracking and delivery confirmation. Orders owns order state; Fulfillment owns shipment state. Delivery evidence triggers an idempotent Orders transition, not a duplicate state machine copied into shipment records.

Under proposed ADR-0001, Fulfillment owns return requests, eligibility/approval, inspection and the restock decision. It asks Catalog to record an immutable restock movement only after a resalable inspection result, and asks Payments to execute an authorized refund entitlement. Payments owns refund execution, limits against actual paid totals, provider uncertainty and reconciliation. Orders coordinates pre-shipment cancellation; cancellation or return approval is not evidence that money was refunded.

Under proposed ADR-0001, Operations owns durable business/security audit records. Each domain retains its own histories and ledgers and emits audit facts after authorization with appropriate transaction/reliable-handoff semantics. Ordinary diagnostic application logs are technical infrastructure with PII masking, not the AuditLog or a financial ledger. Generic logging helpers may be shared; business audit storage/rules must not be placed in `shared/`. Admin UI routes invoke the responsible domain's commands with server-side permission checks; Operations does not own all admin writes.

### 4.3 Integration and approval status
Cross-module writes use documented public service functions/contracts, never direct mutation of another module's private tables. Prefer explicit calls and stable event contracts without adding a distributed service architecture. Keep one database; enforce ownership and dependency boundaries in tests. Exact Python interface filenames and Django app registration are implementation details to review during foundation, not extra scaffold directories to create now.

Existing browser sessions/CSRF, SSR, single PostgreSQL and module names remain baseline decisions. The 14 historical architecture packages are not available in this checkout and were not reviewed. Open decisions are indexed in [the ADR register](../decisions/README.md); neither a recommendation here nor a draft schema heading establishes approval.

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

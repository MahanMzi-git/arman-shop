# Arman Shop — Database Schema Blueprint
Version: 1.0-draft | Date: 2026-12-07

This is a logical schema blueprint, not a final migration specification. Exact fields, indexes and constraints are finalized during implementation and reviewed through migrations.

## 1. Core conventions
- PostgreSQL is the source of truth.
- Use explicit foreign keys, unique constraints, check constraints and indexes for business invariants.
- Use UTC timestamps in storage; localize for display.
- Use integer-safe money. Canonical stored currency/unit: IRR (Rial) as integer amounts. Display Toman by explicit conversion at presentation boundaries. Gateway adapters convert to provider-required units. Never use floating point for money.
- Store currency code with financial records where multi-currency extensibility is needed; V1 checkout currency is IRR.
- Historical snapshots are immutable except through controlled correction records.
- Soft archive where history/dependencies matter; do not cascade-delete financial records.

## 2. Main entities by module

### Accounts
- User (custom Django user)
- Address
- Role
- Permission (code-defined permission catalogue with role assignments)
- StaffInvitation
- Session/security records as needed by Django session infrastructure

### Catalog
- Product
- ProductVariant (sellable combination; unique SKU)
- Category (hierarchical; cycle prevention)
- ProductCategory (many-to-many assignment plus primary-category invariant)
- Brand
- AttributeDefinition / AttributeValue (controlled typed descriptive attributes)
- ProductImage (ordering, primary image, optional variant association)

A Product has one shared regular price across its variants in V1. Only actual sellable variant combinations are created. Product URLs remain stable across category changes.

### Inventory
- InventoryBalance (variant, on_hand, reserved)
- StockReservation (variant, quantity, order reference, expiry, state)
- InventoryMovement (immutable physical stock change, reason, actor, reference, timestamp)

Available stock = on_hand - reserved. Reservation events are not physical stock movements. Successful payment converts reservation to sale exactly once; do not decrement stock twice.

### Cart
- Cart (account or secure guest identifier, expiry/state)
- CartItem (variant, quantity)

Guest cart uses a secure, unguessable server-managed cookie. Do not put sensitive cart ownership data in local storage.

### Orders
- Order
- OrderItem (product/variant/SKU/name/selected attributes/price/quantity/discount/line total snapshots)
- OrderHistory (important lifecycle events)
- OrderAddressSnapshot
- OrderPrice/discount/shipping snapshots as needed to make the final calculation auditable

Order statuses and payment statuses are separate. Proposed order states: Pending, Confirmed, Processing, Shipped, Delivered, Cancelled. Payment states include Unpaid, Pending, Paid, Failed, Refunded, with Unknown represented explicitly for uncertain gateway outcomes. Partial refund state may require derived totals rather than a single simplistic status.

### Payments
- Payment (one order may have multiple attempts)
- PaymentTransaction / GatewayEvent (initiation, callback, verification, query, errors)
- Refund (full or partial; immutable lifecycle/history)

Never store PAN, CVV2, PIN or bank credentials. Keep gateway references and only necessary metadata.

### Shipping
- ShippingMethod
- ShippingCoverage (country/province/city)
- ShippingRate (area/method pricing and free-shipping thresholds)
- Shipment (one normal V1 shipment per order; schema allows multiple)
- ShipmentHistory

### Returns
- ReturnRequest
- ReturnItem
- ReturnHistory
- Inspection result and restock decision

### Promotions
- Promotion (fixed or percentage; active window; product targeting)
- Coupon (public/general code; active window; minimum order, global and per-customer limits)
- CouponUsage / CouponReservation

### Loyalty
- LoyaltyAccount
- LoyaltyTransaction (immutable earn/redeem/reversal/expiry/admin-adjustment ledger)
- Points are not cash and cannot be transferred or cashed out.

### Notifications
- Notification
- NotificationTemplate
- NotificationDelivery (channel, provider reference, attempts, delivery state)

### Content
- Page
- Banner / HomepageSection
- Article (optional if business requires blog in V1)

### Core
- AuditLog for security and administrative changes. Keep this separate from domain histories and immutable ledgers.

## 3. Key constraints and invariants
- SKU unique globally per ProductVariant.
- Barcode optional and unique when present; support validated formats.
- One primary category among categories assigned to a product.
- Category tree cannot contain cycles.
- No duplicate variant membership in a Cart; enforce quantity limits.
- InventoryBalance and reservations updated transactionally with row-level locking.
- Order creation is idempotent; prevent duplicate orders on client retries.
- Payment gateway references unique within the appropriate provider scope.
- Total refunds cannot exceed captured/paid amount.
- Coupon global/per-customer limits cannot be exceeded under concurrency.
- Loyalty balance cannot be overspent under concurrency; ledger is authoritative.
- Order item and address snapshots preserve historical purchase facts.
- Financial and order history must survive account deletion where retention is legally required.

## 4. Money and discount calculation
Canonical storage is integer Rial. Display Toman. Gateway conversion occurs only in the adapter.

Recommended deterministic V1 order:
1. Calculate regular product line amounts.
2. Apply the eligible automatic promotion (when several qualify, choose greatest customer benefit; stable Promotion ID breaks ties).
3. Apply either one Coupon OR Loyalty redemption, never both.
4. Calculate shipping separately; coupon does not discount shipping.
5. Calculate final payable amount.
6. Persist line, discount, shipping and payable snapshots.

Loyalty may combine with automatic product promotions. The default maximum points redemption is 20% of eligible merchandise amount after automatic product discounts. One point represents one Toman of store credit for display/redemption; convert consistently to Rial for stored financial values. Define rounding once in a shared money/pricing service and test it.

Coupon-versus-automatic-promotion interaction requires a clear implementation rule: V1 coupons do not stack with automatic promotions. Recommended interpretation is that when a coupon is applied, the order's coupon-eligible merchandise basis is regular price (without automatic promotion), while the alternative automatic-promotion path uses the discounted price. Show the selected calculation clearly before confirmation. This rule must be confirmed in the final business rules before coding.

## 5. Reservations and concurrency
Order creation must coordinate stock, coupon capacity and points redemption using database transactions, row locks and idempotency. Each module owns its own reservation record. If any reservation fails, the order transaction must roll back all newly created reservations.

Do not hold a database transaction open while the customer is on the gateway page. Persist reservations with expiry and process asynchronous finalization/release.

Unknown payment state blocks premature release of stock, coupon capacity and points. Reconciliation checks the gateway. If provider uncertainty outlasts the normal reservation window, apply a controlled hold/extension policy and raise an admin exception rather than silently releasing resources.

## 6. Deletion and retention
- Archive products rather than ordinary hard-delete.
- Never cascade-delete order/payment/refund/ledger history.
- Account deletion/anonymization must preserve legally required financial records while removing or minimizing unnecessary personal data.
- Retention periods and lawful basis require Iranian legal/accounting review before launch.
